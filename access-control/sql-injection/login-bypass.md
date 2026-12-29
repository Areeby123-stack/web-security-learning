# Lab: SQL injection vulnerability allowing login bypass

## Vulnerability
SQL Injection (Authentication Bypass)

## Root Cause
The login form inserted the username directly into a SQL query
without sanitizing it, allowing a crafted input to change the
query's logic.

## Testing Approach
1. Entered `administrator'--` as the username.
2. Entered any value as the password.
3. The `'` broke out of the query's string, and `--` commented
   out the rest of the query, including the password check.
4. Logged in as administrator without knowing the real password.

## Evidence
Logged into the admin account; URL showed `id=administrator`.
Lab status changed to "Solved".

## Impact
Any attacker could log in as any user, including the admin,
without knowing their password.

## Remediation
Use parameterized queries (prepared statements) instead of
building SQL queries with string concatenation. Never trust
user input directly in a database query.
