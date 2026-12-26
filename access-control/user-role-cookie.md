# Lab: User role controlled by request parameter

## Vulnerability
Broken Access Control (privilege escalation)

## Root Cause
The server trusted a client-side cookie (Admin=false) to decide
whether a user was an administrator.

## Testing Approach
1. Logged in with the lab account (wiener).
2. Opened DevTools > Application > Cookies.
3. Changed the Admin cookie from false to true.
4. Reloaded the page and opened the Admin panel.
5. Deleted the user carlos.

## Evidence
Lab status changed to "Solved".

## Impact
Any logged-in user could gain admin rights and delete other accounts.

## Remediation
Check the user's role on the server (session or database) for every
admin request. Never trust a role value sent by the client.
