# Cross-Site Scripting (XSS) Lab

## Overview

This lab demonstrates several Cross-Site Scripting (XSS) attack techniques using WebGoat, an intentionally vulnerable web application designed for security training. The objective was to identify improperly sanitized user input fields and exploit them to inject and execute client-side JavaScript within a victim's browser session.

Cross-Site Scripting occurs when an application accepts user-controlled input and renders it back to users without proper validation, encoding, or sanitization.

## Environment

* Application: WebGoat
* Attack Type: Cross-Site Scripting (XSS)
* CWE Reference: CWE-79
* Tools Used:

  * Web Browser Developer Tools
  * WebGoat Training Environment
  * Browser Console

---

## Scenario 1: Identifying a Vulnerable Input Field

The first exercise involved testing multiple user input fields to determine which field failed to properly sanitize user input.

A simple JavaScript payload was submitted into each field:

```html
<script>alert('XSS')</script>
```

or

```html
<script>console.log('XSS')</script>
```

Most fields correctly neutralized the input and prevented script execution. However, one field reflected the input directly into the page without proper output encoding.

When the payload was rendered by the browser, the script executed successfully, confirming the presence of a Cross-Site Scripting vulnerability.

### Security Impact

* Arbitrary JavaScript execution
* Session hijacking opportunities
* Cookie theft
* User impersonation
* Browser-side malware delivery

---

## Scenario 2: Discovering Hidden Application Functionality

The next exercise focused on identifying application routes and functionality that were unintentionally exposed through client-side code.

Using browser developer tools, the application source code and route handlers were examined to identify references to test functionality that should not have been publicly accessible.

The investigation revealed a hidden route associated with testing features left within the application.

### Security Impact

* Exposure of internal application functionality
* Increased attack surface
* Information disclosure
* Discovery of unintended entry points

---

## Scenario 3: Route Manipulation and Script Execution

After identifying the hidden route, a specially crafted payload was constructed to target the vulnerable functionality.

The payload included encoded characters to bypass filtering mechanisms and ensure successful execution after server-side decoding.

Example concept:

```html
<script>alert('XSS')</script>
```

with portions of the payload encoded to evade input restrictions.

When submitted to the vulnerable route, the application processed the payload and rendered it back to the browser, resulting in successful script execution and completion of the exercise.

### Security Impact

* Execution of attacker-controlled JavaScript
* Bypass of weak filtering mechanisms
* Exploitation of hidden application functionality
* Potential compromise of user sessions

---

## Key Findings

This lab demonstrated how seemingly harmless input fields can become attack vectors when applications fail to properly sanitize user input before rendering it in the browser.

The exercises highlighted several common weaknesses:

* Improper input validation
* Missing output encoding
* Exposed development functionality
* Weak filtering controls
* Insecure handling of user-supplied content

Because browsers inherently trust content delivered from legitimate websites, successful XSS attacks can execute with the same privileges as the vulnerable application.

## Mitigation Strategies

Organizations can significantly reduce XSS risk through:

* Context-aware output encoding
* Input validation and sanitization
* Content Security Policy (CSP)
* HttpOnly and Secure cookie attributes
* Removal of test and debug functionality from production environments
* Security-focused code reviews
* Regular penetration testing

## Lessons Learned

This lab reinforced the importance of treating all user input as untrusted data. Even a single improperly sanitized field can allow attackers to execute arbitrary JavaScript in a victim's browser.

The exercise also demonstrated how exposed development artifacts and hidden routes can create additional attack opportunities beyond the primary vulnerability itself.

Effective defense against XSS requires both secure coding practices and layered security controls throughout the application lifecycle.