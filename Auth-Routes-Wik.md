# Auth Routes – Wiki

## Overview

`routes/auth.js` is the file that handles all the user registration and login stuff for the app. It has two endpoints under `/api/auth` and its in charge of things like making sure the inputs are valid, hashing passwords, talking to the database, and giving out JWTs when someone successfully logs in.

The file is pretty focused on doing just one thing which is auth, and everything else like the database connection and environment stuff gets handled by other modules that are imported at the top.

## File Structure & Constants

At the top of the file theres four constants that control a lot of the security related behavior. If you change any of them it effects the whole application, so its better to just keep them all in one place instead of having them scattered around inline.

| Constant | Value | Why it matters |
| --- | --- | --- |
| `EMAIL_REGEX` | `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` | Lightweight format check before hitting the DB |
| `SALT_ROUNDS` | `12` | bcrypt work factor (higher = slower to brute-force) |
| `JWT_SECRET` | `process.env.JWT_SECRET` | Pulled from env so it's never committed to source |
| `JWT_EXPIRES_IN` | `"7d"` | Sessions last one week before the token must be re-issued |

`SALT_ROUNDS = 12` is basically the number that most developers in the industry have settled on because it makes the hashing process slow enough that someone trying to brute-force a bunch of passwords would have a really hard time, but its also not so slow that like a regular user trying to log in would notice any kind of delay (usually around 250 ms or so on most hardware). If hardware keeps getting cheaper and faster over time you'd probably want to bump that number up to like 13 or 14 at some point, just make sure to actually test how long logins take before you push that change.

The `JWT_SECRET` has a fallback value (`"change_this_secret_in_production"`) that is intentionally really obvious, that way if someone accidentally deploys the app without actually setting the environment variable, the name of the fallback itself kind of acts like a warning sign when you look at the logs.

## POST /api/auth/register

This route is what creates a new user account. The order that everything runs in is pretty important: it validates the input first, then checks if the email is already taken, then hashes the password, and then finally inserts into the database. The reason its done in that specific order is so that you don't waste time doing expensive stuff like hashing if the request is just gonna get rejected anyways.

**Step 1: Input validation via `validateRegistration()`**

All the field checks happen before any database work gets done. The function basically just gives you back a list of error messages as an array and if that array is empty then everything passed. Here's some of the edge cases that it handles:

- It trims whitespace before doing the length checks so that `"  "` doesn't accidentally pass as a valid name
- It also caps the password at 72 characters, the reason for this is that bcrypt will silently ignore anything past that point which means two completely different passwords that happen to share the same first 72 characters would actually hash to the same thing, which is a pretty serious security problem
- It returns all the errors at once instead of just stopping at the first one, that way the user can see all the things they need to fix without having to submit the form multiple times

**Step 2: Normalise inputs**

The email gets lowercased and trimmed right here so that every part of the code that uses it is working with the same consistent version. This is what stops `User@Example.com` and `user@example.com` from being treated as two completely different accounts.

**Step 3: Uniqueness check**

A `SELECT` query runs before the password gets hashed so that we don't waste time doing all that CPU heavy work (bcrypt at 12 rounds takes around 250 ms) on a request that's just going to get rejected with a 409 error anyways.

**Step 4: Password hashing**

`bcrypt.hash()` is an async function and its also really CPU heavy. The `await` keyword here is really important because if you forgot it the event loop would get completely blocked while bcrypt is doing its thing, which would basically stall every other request that comes in.

**Step 5: Insert and return**

Using the `RETURNING` clause on the `INSERT` means we don't have to do a whole separate `SELECT` to get the new user's data back. We also intentionally leave out the `password_hash` from the response since the client doesn't have any reason to ever see that.

**Response codes**

| Code | Meaning |
| --- | --- |
| 201 | Account created |
| 400 | Validation failed |
| 409 | Email already registered |
| 500 | Unexpected server error |

## POST /api/auth/login

This is the route that handles logging in an existing user and gives back a signed JWT. The validation here is a lot more simpler compared to registration since at this point we're really just checking that the fields aren't empty, we don't need to re-run all the same format and length rules from when they signed up.

**Step 1: Presence check**

This just checks that `email` and `password` are actually there and not empty. There's no point in running the full validator for a login since we don't need all those extra rules here.

**Step 2: Look up user by email**

We pull the `password_hash` out of the database along with the rest of the user info so that we can pass it into `bcrypt.compare` down below. This is actually the only place in the whole codebase where `password_hash` ever gets read back from the database.

**Step 3: Generic error message (intentional)**

Both "user not found" and "wrong password" returns the exact same error message which is `"Invalid email or password."` The reason we do that is because if they were different messages, an attacker could just use the login form to figure out which email addresses actually have accounts, which is something called user enumeration. Both cases also use the same 401 status code.

**Step 4: bcrypt.compare**

`bcrypt.compare` takes the incoming password and re-hashes it using the same salt that was used when the password was originally stored, then it checks if they match. You should never try to compare password hashes on your own, as timing attacks are a real thing and bcrypt takes care of doing a constant-time comparison so you don't have to worry about it.

**Step 5: Sign and return the JWT**

The token payload only includes `user_id` and `email`, which is basically the minimum amount of information needed to actually identify who the user is on future requests. The secret and expiry are both pulled from the constants defined at the top. Same as registration, the `password_hash` doesn't get sent back in the response.

**Response codes**

| Code | Meaning |
| --- | --- |
| 200 | Login successful, token returned |
| 400 | Missing email or password field |
| 401 | Invalid credentials |
| 500 | Unexpected server error |

## Security Decisions

There's a bunch of decisions made throughout this file that are specifically there to protect against common attacks. These are pretty easy to accidentally break during refactoring if you don't know why they're there, so its worth making sure you understand each one.

| Decision | Attack it prevents |
| --- | --- |
| Identical error for wrong email vs wrong password | User enumeration |
| bcrypt work factor 12 | Brute-force / credential stuffing |
| 72-character password cap | bcrypt silent truncation bug |
| Email lowercased before DB query | Duplicate account creation |
| `password_hash` never returned in responses | Credential exposure |
| JWT secret read from `process.env` | Secret committed to source control |

**What's not here (and where it should go)**

One thing this file doesn't do is rate limiting, so right now there's nothing stopping someone from just hammering the login endpoint with a ton of repeated requests. That's something that should probably get added as middleware at some point, something like `express-rate-limit` either on this specific router or just globally before these routes are even mounted. Also there's no refresh token logic in here, so once the 7-day JWT expires the user just gets logged out and has to sign in again.
