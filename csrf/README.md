# Cross-Site Request Forgery (CSRF) Lab

## Overview

This lab demonstrates multiple Cross-Site Request Forgery (CSRF) attack scenarios using WebGoat, an intentionally vulnerable web application designed for security training. The objective was to understand how attackers can abuse authenticated user sessions to perform unauthorized actions without the victim's knowledge.

Unlike Cross-Site Scripting (XSS), CSRF does not require malicious code to execute in the victim's browser. Instead, it relies on the browser automatically including valid authentication credentials when making requests to a trusted application.

## Environment

* Application: WebGoat
* Attack Type: Cross-Site Request Forgery (CSRF)
* CWE Reference: CWE-352
* Tools Used:

  * Web Browser Developer Tools
  * Visual Studio Code
  * HTML Forms
  * WebGoat Training Environment

---

## Scenario 1: Cloning a Legitimate Action

The first exercise focused on replicating a legitimate application action.

A target page contained a submit button that triggered a request to the application. By examining the page structure and network behavior, the request parameters, form fields, and response values were identified.

Using browser inspection tools, the necessary request components were extracted and analyzed.

### Objective

Determine whether a trusted application request could be reproduced outside the original application context.

---

## Scenario 2: Creating a Forged Request

After identifying the required request parameters, a malicious HTML page was created in a local development environment.

The page contained a cloned form designed to imitate the behavior of the legitimate application action.

Example concept:

```html id="u5m0c2"
<form action="target_endpoint" method="POST">
    <!-- forged request parameters -->
</form>
```

The forged form was configured to submit the same request that the legitimate application expected.

### Security Impact

* Unauthorized request generation
* Abuse of authenticated sessions
* Circumvention of user intent

---

## Scenario 3: Triggering an Action Through an Authenticated User

The forged page was then accessed while the victim user remained authenticated to the vulnerable application.

When the cloned button was clicked, the browser automatically included the user's active session credentials with the request.

As a result, the application processed the request as though it had originated from the legitimate user.

Successful completion was confirmed when application response values changed from their default state and indicated that the action had been executed.

### Security Impact

* Execution of unauthorized actions
* Abuse of trust relationships
* Compromise of application integrity

---

## Scenario 4: Unauthorized Content Submission

The second CSRF exercise simulated a real-world scenario in which an attacker causes a victim to unknowingly submit content on their behalf.

A review submission page was selected as the target functionality.

The form structure and submission parameters were inspected using browser developer tools and reproduced within a malicious HTML page.

The attacker-controlled form contained predefined content that would be submitted automatically once the victim interacted with the page.

### Objective

Demonstrate how a legitimate user can unknowingly perform actions chosen by an attacker.

---

## Scenario 5: Performing the Forged Submission

When the victim interacted with the cloned submission page while logged into the application, the browser transmitted the forged request using the victim's active session.

The application accepted the request because it appeared to originate from a legitimate authenticated user.

As a result, the attacker-defined review was successfully posted under the victim's account.

### Security Impact

* Unauthorized content creation
* Reputation damage
* Fraudulent transactions
* Abuse of user privileges

---

## Real-World Implications

The same attack methodology can be applied to far more critical actions, including:

* Changing account settings
* Resetting passwords
* Modifying user permissions
* Transferring funds
* Approving transactions
* Creating privileged accounts
* Updating email addresses

If administrative users are targeted, the impact can extend to full application compromise.

---

## Key Findings

This lab demonstrated that applications cannot rely solely on session authentication to validate user actions.

Even though requests originated from authenticated users, the users themselves never intended to perform those actions.

The exercises highlighted several common weaknesses:

* Lack of CSRF protection mechanisms
* Absence of anti-CSRF tokens
* Insufficient request validation
* Overreliance on browser session trust

---

## Mitigation Strategies

Organizations can reduce CSRF risk through:

* Anti-CSRF tokens
* SameSite cookie attributes
* Origin and Referer header validation
* Re-authentication for sensitive actions
* Multi-factor authentication
* User interaction confirmations for critical transactions

Example:

```text id="v1q0tz"
SameSite=Strict
```

helps prevent browsers from automatically including session cookies in many cross-site requests.

---

## Lessons Learned

This lab demonstrated that authentication alone does not guarantee that a request was intentionally initiated by a user.

By exploiting trusted browser behavior and authenticated sessions, attackers can perform actions on behalf of victims without requiring direct access to their credentials.

Effective CSRF defenses require applications to verify both the authenticity of the user and the legitimacy of the request itself.