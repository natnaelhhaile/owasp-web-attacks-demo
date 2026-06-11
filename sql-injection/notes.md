# SQL Injection Lab

## Overview

This lab demonstrates several common SQL Injection (SQLi) attack techniques using WebGoat, an intentionally vulnerable web application designed for security training. The objective was to understand how improper input validation can allow attackers to manipulate backend SQL queries, bypass authorization controls, modify data, and destroy records.

## Environment

* Application: WebGoat
* Database: Simulated backend database
* Attack Type: SQL Injection (CWE-89)
* Objective: Exploit vulnerable input fields to retrieve, modify, and delete database information

---

## Scenario 1: Authentication Bypass and Data Enumeration

The first exercise demonstrated how an attacker can manipulate a SQL query by appending a logical expression that always evaluates to true.

Example payload:

```sql
' OR 1=1 --
```

Because the application failed to properly sanitize user input, the injected condition altered the logic of the original query. When executed, the database returned all available records rather than the intended subset.

### Security Impact

* Unauthorized access to database contents
* Disclosure of sensitive information
* Bypass of intended access restrictions

---

## Scenario 2: Identifying a Vulnerable Input Field

The application contained multiple user input fields, but only one was vulnerable to SQL Injection.

By systematically testing each field, the vulnerable parameter was identified. After injecting a payload such as:

```sql
1 OR 1=1
```

the application returned the complete contents of the underlying table.

### Security Impact

* Information disclosure
* Enumeration of database records
* Discovery of vulnerable application components

---

## Scenario 3: Accessing Restricted Information

In this exercise, SQL Injection was used to bypass authorization controls and access information that should not have been visible to the authenticated user.

By appending a conditional statement that always evaluated to true, the application returned data belonging to records outside the user's authorization scope.

### Security Impact

* Breach of confidentiality
* Privilege escalation
* Exposure of sensitive organizational data

---

## Scenario 4: Unauthorized Data Modification

The next exercise demonstrated how SQL Injection can be used not only to read data but also to alter it.

The following payload was injected into a vulnerable input field:

```sql
'; UPDATE employees
SET salary = 100000
WHERE auth_tan = '3SL99A';
```

Because the application executed the injected statement as part of the database transaction, an employee's salary record was modified without authorization.

### Security Impact

* Data integrity compromise
* Unauthorized modification of business records
* Potential financial and operational damage

---

## Scenario 5: Destructive SQL Injection

The final exercise demonstrated the most severe form of SQL Injection by executing a destructive database command.

Example payload:

```sql
'; DROP TABLE access_log; --
```

This injection caused the database to delete the specified table entirely.

In a real-world environment, similar attacks could destroy audit logs, erase evidence of compromise, or disrupt critical business operations.

### Security Impact

* Data loss
* Destruction of forensic evidence
* Service disruption
* Regulatory and compliance risks

---

## Key Findings

This lab highlights how unsanitized user input can allow attackers to:

* Bypass authentication and authorization mechanisms
* Retrieve sensitive information
* Modify critical business data
* Execute arbitrary SQL commands
* Delete database objects and logs

Even simple input fields can become attack vectors when applications fail to implement proper validation and parameterized queries.

## Mitigation Strategies

Organizations can reduce SQL Injection risk through:

* Parameterized queries (prepared statements)
* Input validation and sanitization
* Least-privilege database accounts
* Stored procedures where appropriate
* Web Application Firewalls (WAFs)
* Regular security testing and code reviews

## Lessons Learned

This exercise demonstrated the importance of secure database interaction practices. SQL Injection remains one of the most impactful web application vulnerabilities because a single unsanitized input field can compromise the confidentiality, integrity, and availability of an entire system.

Understanding how these attacks work provides valuable insight into secure application design and defensive security practices.