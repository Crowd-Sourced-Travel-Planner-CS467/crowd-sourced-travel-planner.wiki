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
