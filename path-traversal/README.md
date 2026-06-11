# Path Traversal Lab

## Overview

This lab demonstrates multiple Path Traversal (Directory Traversal) attack techniques using WebGoat and Burp Suite. The objective was to understand how attackers can manipulate file paths and HTTP requests to access files and directories outside of an application's intended scope.

Path Traversal vulnerabilities occur when applications construct file paths using user-supplied input without properly validating or restricting access to authorized directories.

## Environment

* Application: WebGoat
* Proxy Tool: Burp Suite
* Browser: Firefox
* Attack Type: Path Traversal
* CWE References:

  * CWE-22: Path Traversal
  * CWE-23: Relative Path Traversal
  * CWE-36: Absolute Path Traversal

### Tools Used

* Burp Suite Proxy
* Burp Suite Repeater
* Firefox Browser
* HTTP Request Analysis
* URL Encoding Techniques

---

## Scenario 1: Intercepting File Upload Requests

The first exercise focused on intercepting a file upload request between the client and server.

Burp Suite was configured as an HTTP proxy, allowing browser traffic to be inspected and modified before reaching the application.

After enabling interception, an image upload request was captured using Burp Suite Proxy. The request contained several parameters associated with the file upload process.

### Objective

Identify user-controlled input that could influence server-side file path construction.

### Skills Demonstrated

* Proxy configuration
* HTTP request interception
* Traffic inspection
* Parameter identification

---

## Scenario 2: Manipulating File Paths

After identifying the relevant request parameters, the request was forwarded to Burp Suite Repeater for manual testing.

A directory traversal sequence was inserted into the username parameter:

```text id="4jb2lt"
../
```

This sequence attempts to navigate one directory level above the application's intended location.

When processed by the server, the manipulated path allowed access beyond the restricted directory structure.

### Security Impact

* Unauthorized file access
* Exposure of application resources
* Directory enumeration

---

## Scenario 3: Bypassing Basic Input Filtering

The next exercise introduced server-side filtering designed to block standard traversal payloads.

Direct usage of:

```text id="u0abpq"
../
```

was rejected by the application.

To bypass the filter, an alternative traversal pattern was used:

```text id="c0ts6o"
....//
```

Because the application's validation logic only searched for common traversal signatures, the modified payload successfully bypassed the restriction and achieved the same directory traversal effect.

### Security Impact

* Filter evasion
* Access control bypass
* Increased attack surface

---

## Scenario 4: Targeting File Names Instead of User Input

In the next exercise, protections were strengthened around the username field.

Instead of manipulating the username parameter, the traversal payload was inserted into the uploaded file name.

Example concept:

```text id="fwg7sq"
../filename
```

Because the application trusted the uploaded file name when constructing file paths, the traversal sequence allowed access outside the intended directory.

### Security Impact

* Arbitrary file access
* Insecure file handling
* Improper path validation

---

## Scenario 5: Exploiting Resource Retrieval Requests

The final exercise focused on manipulating a GET request used to retrieve images from the server.

The application normally returned a requested image based on a URL parameter.

A traversal payload was inserted into the request path in an attempt to retrieve files outside the intended image directory.

Example concept:

```text id="95r9ur"
?id=../
```

The application initially blocked the request, requiring further manipulation.

### Skills Demonstrated

* URL parameter analysis
* Request tampering
* Application behavior testing

---

## Scenario 6: URL Encoding and Advanced Filter Bypass

To evade filtering mechanisms, the traversal sequence was URL encoded before being submitted to the application.

After observing the server response, additional traversal sequences were introduced by increasing the number of directory navigation patterns.

Through iterative testing and request modification, the application ultimately returned files located outside the authorized directory structure.

Successful retrieval confirmed that path validation controls could be bypassed through a combination of encoding and traversal obfuscation techniques.

### Security Impact

* Unauthorized access to server files
* Exposure of sensitive information
* Potential credential disclosure
* Reconnaissance for further attacks

---

## Key Findings

This lab demonstrated how insufficient path validation can allow attackers to escape restricted directories and access resources stored elsewhere on the server.

Several important observations emerged:

* User-controlled input should never be trusted when constructing file paths.
* Simple blacklist-based filtering is often ineffective.
* Encoded payloads can bypass weak validation logic.
* Multiple application parameters may serve as traversal entry points.

The exercises showed that attackers frequently adapt payloads to bypass defensive controls rather than relying on a single traversal sequence.

---

## Mitigation Strategies

Organizations can reduce Path Traversal risk through:

* Allowlisting approved file names and directories
* Canonical path validation
* Input normalization before validation
* Restricting file system permissions
* Sandboxing file operations
* Using indirect object references
* Implementing secure file storage architectures

Example:

```text id="8gg0tm"
Requested File → Validate → Approved Directory Only
```

rather than constructing paths directly from user input.

---

## Lessons Learned

This lab demonstrated how attackers can leverage seemingly harmless file upload and retrieval functionality to access resources outside an application's intended boundaries.

The exercises reinforced the importance of secure file handling, robust path validation, and defense-in-depth controls when developing web applications.

Additionally, the use of Burp Suite highlighted the value of HTTP request analysis and manual testing techniques when assessing application security.