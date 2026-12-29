# Lab: User ID controlled by request parameter

## Vulnerability
IDOR (Insecure Direct Object Reference)

## Root Cause
The server used the `id` parameter from the URL to decide which
account's data to show, without checking whether the logged-in
user was actually authorized to view that account.

## Testing Approach
1. Logged in as wiener and noted the URL: my-account?id=wiener
2. Changed id=wiener to id=carlos in the URL.
3. Carlos's account page loaded, including his API key.

## Evidence
Carlos's API key was visible without his password.
Lab status changed to "Solved".

## Impact
Any logged-in user could view other users' private data (API keys)
just by changing the id value.

## Remediation
On every request, the server should check that the id in the
request matches the logged-in user's own session, not trust the
value sent by the client.
