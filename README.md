# OWASP Juice Shop Penetration Test

A manual, black-box penetration test of OWASP Juice Shop, an intentionally vulnerable web application running locally on localhost:3000. I found and exploited 10 vulnerabilities without any automated scanners, using Burp Suite Community Edition, Firefox and Chromium, and some basic OSINT.

## Findings

The common theme is that the app trusts the client too much and checks too little on the server. Highlights include SQL injection on the login form that gives admin access without credentials, a password reset flow that relies only on security questions I could answer through OSINT, mass assignment on registration that lets a fresh account make itself admin, exposed backup files, internal docs and full server access logs, XSS in the search bar that can steal a victim's cookies, and IDOR issues that let one user delete or post feedback as another.

## Note

All testing was done against a local, intentionally vulnerable application.

## Full report

[Read the full report](reports/OWASP-Juice-Shop-Penetration-Testing-Report.pdf)

## What I learned

I learned that you don't need an automated scanner to find serious bugs. Most of the 10 findings came from reading how the app behaves and testing what it trusts from the client, like the login form, the password reset questions and the registration request. It also taught me to write each finding in terms of what an attacker can actually do, since that's what makes it understandable to someone who isn't a tester.
