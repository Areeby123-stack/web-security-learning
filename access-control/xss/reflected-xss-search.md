# Lab: Reflected XSS into HTML context with nothing encoded

## Vulnerability
Reflected Cross-Site Scripting (XSS)

## Root Cause
The search term was inserted directly into the HTML page without
encoding or sanitizing it, so the browser treated injected HTML/
JavaScript as real code.

## Testing Approach
1. Entered <script>alert(1)</script> into the search box.
2. Submitted the search.
3. The browser executed the script and displayed an alert box.

## Evidence
An alert box showing "1" appeared on the page.
Lab status changed to "Solved".

## Impact
An attacker could craft a malicious link containing a script that
steals a victim's session cookie or performs actions on their
behalf, simply by getting them to click it.

## Remediation
Encode user input before displaying it in HTML (e.g. convert < and
> to &lt; and &gt;), so injected code is shown as text, not executed.
