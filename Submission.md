Submission
Security Report
What I sent

I opened the application at http://127.0.0.1:8000/ and submitted the following query string (via the form or address bar):

?name=<script>alert(1)</script>


The full request was:

http://127.0.0.1:8000/vulnerable_echo?name=<script>alert(1)</script>

What happened in the browser

When the response loaded, the injected script executed and an alert dialog displaying 1 appeared.

Why the server was vulnerable

The server inserted user-supplied input directly into the HTML response without escaping or encoding it. For example:

<h1>Hello, <script>alert(1)</script>!</h1>


Because the raw <script> tag was included in the document, the browser parsed and executed it.

Additional contributing factors:

No Content-Security-Policy header was present to block inline script execution, allowing injected JavaScript to run.

This is a reflected XSS vulnerability: attacker-controlled data is reflected in the response and executed in the victim’s browser.

Impact

An attacker could execute arbitrary JavaScript in the context of this site for any visitor. Potential consequences include theft of session cookies, unauthorized actions performed on behalf of users, or displaying phishing UI to harvest credentials.

Remediation / Mitigation

Escape output
Properly escape or encode user input before inserting it into HTML. Use a templating engine that auto-escapes output (for example, markupsafe.escape(name) in Python) or otherwise sanitize output on the server.

Enforce a strict Content Security Policy (CSP)
Add a CSP header that disallows inline scripts and restricts script sources. Example:

Content-Security-Policy: default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none';


This prevents execution of inline or unauthorized external scripts.

Additional defenses

Validate and canonicalize user input where appropriate.

Use HTTP-only and secure flags on cookies to reduce the impact of stolen cookies.

Apply output encoding appropriate to the context (HTML, attribute, JavaScript, URL, etc.).

Implement automated testing (e.g., security scanners) and include XSS test cases in your QA process.
- Content-Security-Policy: default-src 'self'; script-src 'self'

## Pytest
![pytest](https://github.com/anwitabandaru-gif/anything/actions/workflows/pytest.yml/badge.svg)

![Console Output](pytest.png)
