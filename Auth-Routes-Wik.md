# Auth Routes – Wiki

## Overview

`routes/auth.js` handles user registration and login for the application. It exposes two endpoints under `/api/auth` and is responsible for input validation, password hashing, database interaction, and issuing JSON Web Tokens (JWTs) on successful authentication.

This file is intentionally narrow in scope: it does one thing (auth) and delegates everything else (database connection, environment config) to modules imported at the top.

## File Structure & Constants

The top of the file defines four constants that govern security-critical behaviour. Changing any of them has application-wide effect, so they live here rather than inline.

| Constant | Value | Why it matters |
| --- | --- | --- |
| `EMAIL_REGEX` | `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` | Lightweight format check before hitting the DB |
| `SALT_ROUNDS` | `12` | bcrypt work factor (higher = slower to brute-force) |
| `JWT_SECRET` | `process.env.JWT_SECRET` | Pulled from env so it's never committed to source |
| `JWT_EXPIRES_IN` | `"7d"` | Sessions last one week before the token must be re-issued |

`SALT_ROUNDS = 12` is the current industry sweet spot: slow enough to resist brute-force attacks but fast enough that a normal login doesn't feel sluggish (\~250 ms on average hardware). Bump to 13 or 14 as hardware costs drop, but re-test response times first.

The `JWT_SECRET` fallback string (`"change_this_secret_in_production"`) is intentionally obvious: if someone deploys without setting the env var, the name itself is a red flag in logs and audits.

## POST /api/auth/register

Creates a new user account. The route follows a strict ordering: validate first, check uniqueness second, hash third, insert last. This ordering avoids expensive operations (hashing, DB writes) on requests that will be rejected anyway.

**Step 1: Input validation via `validateRegistration()`**

All field checks run before any database work. The function returns an array of human-readable error strings; an empty array means all fields passed. Key edge cases it handles:

- Trims whitespace before length checks so `"  "` doesn't pass as a valid name
- Caps password at 72 characters because bcrypt silently ignores anything beyond that, so two different passwords sharing the same first 72 characters would hash identically, which is a subtle but real security hole
- Returns all errors at once (not just the first) so the user can fix everything in one round trip

**Step 2: Normalise inputs**

Email is lowercased and trimmed once here. This prevents `User@Example.com` and `user@example.com` from being treated as separate accounts at every downstream step.

**Step 3: Uniqueness check**

A `SELECT` runs before the hash to avoid doing expensive CPU work (bcrypt at SALT\_ROUNDS 12 takes \~250 ms) on a request that will be rejected with a 409 anyway.

**Step 4: Password hashing**

`bcrypt.hash()` is async and CPU-bound. The `await` here is critical; without it the event loop would block while bcrypt works, stalling all other incoming requests.

**Step 5: Insert and return**

The `RETURNING` clause on the `INSERT` avoids a second `SELECT`. The response deliberately omits `password_hash`, and there is no reason the client ever needs to see it.

**Response codes**

| Code | Meaning |
| --- | --- |
| 201 | Account created |
| 400 | Validation failed |
| 409 | Email already registered |
| 500 | Unexpected server error |

## POST /api/auth/login

Authenticates an existing user and returns a signed JWT. Login validation is lighter than registration: it only checks that fields are present, not that they meet format or length rules, since those checks already happened at sign-up.

**Step 1: Presence check**

Only checks that `email` and `password` are non-empty. No point running the full validator here.

**Step 2: Look up user by email**

Fetches `password_hash` alongside the user record so we can pass it to `bcrypt.compare`. This is the only place `password_hash` is ever read back out of the database.

**Step 3: Generic error message (intentional)**

Both "user not found" and "wrong password" return the identical message: `"Invalid email or password."` If the two cases returned different messages, an attacker could use the login form to enumerate which email addresses have accounts registered, a technique called user enumeration. The same HTTP status (401) is used for both.

**Step 4: bcrypt.compare**

`bcrypt.compare` rehashes the incoming password with the same salt that was embedded when it was stored, then checks equality. Never try to compare password hashes yourself, as timing attacks are a real concern and bcrypt handles constant-time comparison internally.

**Step 5: Sign and return the JWT**

The token payload contains only `user_id` and `email`, the minimum needed to identify the user on subsequent requests. The secret and expiry come from the constants at the top of the file. `password_hash` is again excluded from the response.

**Response codes**

| Code | Meaning |
| --- | --- |
| 200 | Login successful, token returned |
| 400 | Missing email or password field |
| 401 | Invalid credentials |
| 500 | Unexpected server error |

## Security Decisions

Several choices in this file exist specifically to prevent common attacks. They're easy to accidentally undo during refactoring, so they're worth calling out explicitly.

| Decision | Attack it prevents |
| --- | --- |
| Identical error for wrong email vs wrong password | User enumeration |
| bcrypt work factor 12 | Brute-force / credential stuffing |
| 72-character password cap | bcrypt silent truncation bug |
| Email lowercased before DB query | Duplicate account creation |
| `password_hash` never returned in responses | Credential exposure |
| JWT secret read from `process.env` | Secret committed to source control |

**What's not here (and where it should go)**

This file doesn't handle rate limiting, so repeated failed login attempts aren't throttled at the route level. That should be added as middleware (e.g. `express-rate-limit`) either on this router or globally before these routes are mounted. Similarly, there's no refresh token logic; when the 7-day JWT expires the user is simply logged out.
