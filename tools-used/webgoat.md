# WebGoat

## Overview

WebGoat is a deliberately vulnerable web application developed by the OWASP for hands-on web application security training. It provides realistic attack scenarios that allow security practitioners, developers, and students to understand how common web vulnerabilities are discovered, exploited, and mitigated.

In this project, WebGoat served as the primary laboratory environment for conducting controlled security testing exercises involving SQL Injection, Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF), and Path Traversal attacks.

---

## Purpose of Using WebGoat

The goal of using WebGoat was to gain practical experience with:

* Web application vulnerability assessment
* HTTP request and response analysis
* Input validation weaknesses
* Authentication and authorization bypass techniques
* Secure coding concepts
* Attack simulation in a safe environment

Unlike theoretical learning, WebGoat provided a realistic platform where vulnerabilities could be exploited and observed directly.

---

## How WebGoat Was Used

Throughout this project, WebGoat was deployed as a local training environment and used to complete multiple security exercises.

The workflow generally followed these steps:

1. Identify the vulnerable application component.
2. Analyze user inputs and application behavior.
3. Observe HTTP requests and responses.
4. Craft attack payloads.
5. Execute attacks in a controlled environment.
6. Verify successful exploitation.
7. Analyze security impact.
8. Document findings and mitigation strategies.

---

## Security Labs Completed

### SQL Injection

Investigated vulnerable database queries and demonstrated how improperly sanitized user input can alter SQL statements.

Key activities:

* Authentication bypass testing
* Data enumeration
* Unauthorized data access
* Record modification
* Database object deletion

Skills developed:

* SQL query analysis
* Injection payload construction
* Database security awareness
* Access control assessment

---

### Cross-Site Scripting (XSS)

Tested application input fields for improper output encoding and input sanitization.

Key activities:

* Identifying vulnerable input fields
* JavaScript payload injection
* Client-side script execution
* Route and source code inspection

Skills developed:

* Browser-side security testing
* Payload construction
* Input validation analysis
* Output encoding assessment

---

### Cross-Site Request Forgery (CSRF)

Simulated attacks that leveraged authenticated user sessions to perform unintended actions.

Key activities:

* Form cloning
* Request replication
* Session abuse testing
* Unauthorized action execution

Skills developed:

* HTTP form analysis
* Session management understanding
* Authentication workflow assessment
* Request forgery techniques

---

### Path Traversal

Explored methods of accessing resources outside of authorized directories.

Key activities:

* File upload manipulation
* Directory traversal payload testing
* URL encoding techniques
* Filter bypass testing

Skills developed:

* File system security assessment
* Request manipulation
* Input validation testing
* HTTP traffic analysis

---

## Supporting Tools

Several supporting tools were used alongside WebGoat:

| Tool                    | Purpose                                                       |
| ----------------------- | ------------------------------------------------------------- |
| Burp Suite              | HTTP interception, request modification, and traffic analysis |
| Firefox Developer Tools | Source inspection and client-side analysis                    |
| Visual Studio Code      | Construction of custom HTML proof-of-concept pages            |
| Browser Console         | JavaScript testing and debugging                              |

---

## Key Concepts Learned

The exercises reinforced several fundamental application security concepts:

* Never trust user input
* Authentication does not guarantee authorization
* Client-side validation is not a security control
* Input filtering alone is insufficient
* Security must be implemented in layers
* Least privilege reduces attack impact
* Proper output encoding prevents many injection attacks

---

## Skills Demonstrated

### Security Testing

* Vulnerability identification
* Manual penetration testing
* Attack simulation
* Security validation

### Web Technologies

* HTTP/HTTPS
* HTML Forms
* Browser Developer Tools
* URL Encoding
* Session Management

### Analysis

* Request/response inspection
* Root cause identification
* Attack surface analysis
* Security documentation

---

## Lessons Learned

WebGoat provided valuable hands-on exposure to common web application vulnerabilities and demonstrated how seemingly minor coding mistakes can lead to significant security risks.

The platform helped bridge the gap between theoretical security concepts and practical exploitation techniques, while reinforcing the importance of secure development practices, proper input validation, access controls, and defense-in-depth security architecture.

## Disclaimer

All testing was performed exclusively within the WebGoat training environment, which is intentionally designed for security education. No testing was conducted against production systems or third-party applications.