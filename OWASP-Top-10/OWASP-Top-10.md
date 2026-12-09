
# OWASP Top 10:2025 --- Detailed Web Application Security Write-up

> **Purpose:** A practical study guide for understanding the ten most
> critical web application security risk categories in the OWASP Top
> 10:2025.
>
> **Scope:** This write-up is based primarily on the supplied OWASP Top
> 10:2025 source text. Explanations and examples are organized for
> learners, developers, and beginner-to-intermediate security testers.
> Test only systems for which you have explicit authorization.

------------------------------------------------------------------------

## Table of Contents

1.  [Introduction to OWASP](#1-introduction-to-owasp)
2.  [Understanding Application Security
    Risks](#2-understanding-application-security-risks)
3.  [What Changed in the 2025
    Edition](#3-what-changed-in-the-2025-edition)
4.  [A01:2025 --- Broken Access
    Control](#4-a012025--broken-access-control)
5.  [A02:2025 --- Security
    Misconfiguration](#5-a022025--security-misconfiguration)
6.  [A03:2025 --- Software Supply Chain
    Failures](#6-a032025--software-supply-chain-failures)
7.  [A04:2025 --- Cryptographic
    Failures](#7-a042025--cryptographic-failures)
8.  [A05:2025 --- Injection](#8-a052025--injection)
9.  [A06:2025 --- Insecure Design](#9-a062025--insecure-design)
10. [A07:2025 --- Authentication
    Failures](#10-a072025--authentication-failures)
11. [A08:2025 --- Software or Data Integrity
    Failures](#11-a082025--software-or-data-integrity-failures)
12. [A09:2025 --- Security Logging and Alerting
    Failures](#12-a092025--security-logging-and-alerting-failures)
13. [A10:2025 --- Mishandling of Exceptional
    Conditions](#13-a102025--mishandling-of-exceptional-conditions)
14. [Practical Security Testing
    Workflow](#14-practical-security-testing-workflow)
15. [Developer Security Checklist](#15-developer-security-checklist)
16. [Conclusion](#16-conclusion)
17. [References](#17-references)

------------------------------------------------------------------------

## 1. Introduction to OWASP

The **Open Worldwide Application Security Project (OWASP)** is an open
community that helps organizations develop, purchase, and maintain
trustworthy applications and APIs. It publishes freely available
security guidance, standards, tools, research, and training material.

The **OWASP Top 10** is an awareness document that highlights major web
application security risk categories. It helps developers, security
engineers, testers, and organizations understand common weaknesses and
prioritize security improvements.

The 2025 edition is the eighth installment. It groups many individual
weaknesses into ten broader categories. These categories are not a
complete list of every possible vulnerability, and their order should
not be treated as a risk rating for every individual application. Actual
risk depends on the application, its data, exposure, users, threat
actors, and business impact.

### Why the OWASP Top 10 matters

-   It gives development teams a common security vocabulary.
-   It helps testers structure application security assessments.
-   It encourages security to be considered throughout the software
    development lifecycle.
-   It highlights recurring design, implementation, configuration, and
    operational weaknesses.
-   It provides a starting point for further study using OWASP testing
    guides and cheat sheets.

------------------------------------------------------------------------

## 2. Understanding Application Security Risks

An application can be attacked through different entry points: web
pages, APIs, authentication flows, uploaded files, third-party
libraries, deployment pipelines, and infrastructure configuration.

A useful risk assessment considers:

-   **Threat agents:** Who might attack the application, and what are
    their capabilities and goals?
-   **Attack vectors:** Which interfaces or paths could be used to reach
    the application?
-   **Exploitability:** How difficult is it to take advantage of a
    weakness?
-   **Missing controls:** What security controls are absent, incomplete,
    or incorrectly implemented?
-   **Technical impact:** Could confidentiality, integrity, or
    availability be affected?
-   **Business impact:** Could the issue cause financial loss, legal
    consequences, service disruption, or reputational damage?

The same technical weakness can have very different consequences in
different environments. For example, unauthorized access to a public
information website may have a different impact from unauthorized access
to a system containing private health or financial records.

### CWE and CVE

-   **CWE (Common Weakness Enumeration):** A classification of software
    and hardware weakness types. A category in the OWASP Top 10 can map
    to multiple CWEs.
-   **CVE (Common Vulnerabilities and Exposures):** An identifier
    assigned to a publicly known vulnerability in a specific product or
    component.

The 2025 edition maps 248 CWEs across its ten categories. The OWASP
methodology combines contributed application-testing data with community
survey input. The data is informative, but the ranking is not based only
on raw frequency: exploitability, impact, testing coverage, and
practitioner insight also matter.

------------------------------------------------------------------------

## 3. What Changed in the 2025 Edition

The 2025 edition introduces two new categories and consolidates one
broader area:

-   **A01: Broken Access Control** remains at number one. Server-Side
    Request Forgery (SSRF) is now included in this category.
-   **A02: Security Misconfiguration** moves from number five in 2021 to
    number two in 2025.
-   **A03: Software Supply Chain Failures** expands the earlier
    vulnerable and outdated components category to cover broader
    compromises across dependencies, build systems, and distribution
    infrastructure.
-   **A04: Cryptographic Failures** moves from number two to number
    four.
-   **A05: Injection** moves from number three to number five.
-   **A06: Insecure Design** moves from number four to number six.
-   **A07: Authentication Failures** remains at number seven, with a
    shorter category name.
-   **A08: Software or Data Integrity Failures** remains at number
    eight.
-   **A09: Security Logging & Alerting Failures** remains at number
    nine, emphasizing that logs need useful alerting and response.
-   **A10: Mishandling of Exceptional Conditions** is a new category for
    2025.

------------------------------------------------------------------------

## 4. A01:2025 --- Broken Access Control

### 4.1 What is Broken Access Control?

Access control determines which users can access particular resources
and which actions they are allowed to perform. It enforces authorization
rules such as:

-   A normal user can view their own profile.
-   A user cannot view another user's private records.
-   Only an administrator can access administrative functions.
-   A user with read-only permissions cannot modify or delete records.

Broken Access Control occurs when these rules are missing, inconsistent,
or can be bypassed. It may allow unauthorized information disclosure,
modification or deletion of data, or execution of actions outside a
user's privileges.

This category remains number one in the 2025 list. SSRF is also included
in this category in the 2025 edition.

### 4.2 Common examples

**Insecure Direct Object Reference (IDOR):** An application uses an
object identifier supplied by the client but does not verify that the
authenticated user owns or is allowed to access that object.

Example URL:

``` text
https://example.test/account?account_id=1001
```

If changing the identifier to another value exposes another customer's
account, the server is not enforcing ownership correctly.

**Forced browsing:** A user guesses or directly requests a restricted
URL, such as an administrative endpoint, instead of navigating through
the user interface.

**Missing API authorization:** An API checks authorization for `GET`
requests but forgets to apply equivalent checks to `POST`, `PUT`, or
`DELETE` requests.

**Privilege escalation:** A user can perform administrator-only actions
or modify role information to gain privileges.

**Token or metadata tampering:** The application trusts
client-controlled cookies, hidden fields, or token claims without
verifying them correctly.

**Cross-Site Request Forgery (CSRF):** A browser can be induced to send
an unwanted authenticated request when the application does not
adequately protect state-changing actions.

**Server-Side Request Forgery (SSRF):** The application makes
server-side requests based on untrusted input without suitable
restrictions, potentially reaching resources that should not be
accessible.

### 4.3 Impact

-   Exposure of other users' personal or financial information.
-   Unauthorized modification or deletion of records.
-   Access to administrative functions.
-   Privilege escalation.
-   Abuse of application functionality.
-   Access to internal services in SSRF scenarios.

### 4.4 How to prevent it

1.  **Deny by default:** Grant access only when a specific permission
    allows it.
2.  **Enforce authorization on the server:** Never rely only on
    JavaScript, hidden buttons, or front-end checks.
3.  **Verify record ownership:** Check that the current user is
    permitted to access the requested object.
4.  **Centralize access-control logic:** Reuse consistent authorization
    middleware or framework controls.
5.  **Protect every API method:** Apply authorization to read, create,
    update, and delete operations.
6.  **Use least privilege:** Give users and services only the
    permissions they need.
7.  **Protect sessions and tokens:** Invalidate stateful sessions on
    logout; use appropriately short-lived tokens and a secure revocation
    strategy.
8.  **Log access-control failures:** Alert on repeated or unusual
    failures.
9.  **Apply rate limits:** Reduce automated enumeration and abuse.
10. **Test authorization:** Include role, ownership, and privilege
    checks in unit and integration tests.

### 4.5 Safe testing approach

In an authorized test environment:

-   Create two ordinary test accounts and one administrator account.
-   Identify requests that access user-specific records.
-   Check whether changing an object identifier allows access to another
    test account's data.
-   Request administrative endpoints using a normal account.
-   Check authorization consistently across different HTTP methods.
-   Record the request, response, affected role, and expected versus
    actual behavior.

Do not access real users' data or modify production records during
testing.

### 4.6 Example scenario

A banking application retrieves an account using an account number
supplied by the browser. The server checks whether the account number
exists but does not check whether the logged-in user owns it. A user who
changes the account identifier may be able to view another customer's
information.

**Key lesson:** Authentication identifies the user; authorization
decides what that user is allowed to do. Both are necessary.

------------------------------------------------------------------------

## 5. A02:2025 --- Security Misconfiguration

### 5.1 What is Security Misconfiguration?

Security Misconfiguration occurs when an application, server, framework,
database, cloud service, or other component is configured insecurely.

A system can use secure software and still be vulnerable because of
unsafe settings. Misconfiguration can occur during installation,
development, deployment, upgrades, or cloud infrastructure changes.

### 5.2 Common examples

-   Default accounts or passwords remain enabled.
-   Debug mode is enabled in production.
-   Directory listing exposes files.
-   Unnecessary services, ports, pages, or sample applications are
    available.
-   Detailed error messages reveal stack traces or internal paths.
-   Security headers are missing or incorrectly configured.
-   Cloud storage is publicly accessible when it should be private.
-   Frameworks, databases, or application servers use insecure defaults.
-   Development and production environments use inconsistent settings.

### 5.3 Impact

-   Exposure of source code, configuration files, or sensitive data.
-   Unauthorized access through default credentials.
-   Disclosure of software versions and internal architecture.
-   Increased attack surface.
-   Cloud data exposure.
-   Further exploitation of known component weaknesses.

### 5.4 How to prevent it

1.  Establish a repeatable secure-hardening process.
2.  Use minimal installations and remove unused components.
3.  Change or disable default accounts and credentials.
4.  Disable debug mode and verbose errors in production.
5.  Configure secure headers and cookie attributes.
6.  Disable directory listing and remove backup files from public web
    roots.
7.  Review cloud storage, identity, and access permissions.
8.  Keep development, QA, and production configurations controlled and
    documented.
9.  Automate configuration checks where possible.
10. Revisit settings when software is upgraded or security advisories
    are released.

### 5.5 Safe testing approach

-   Review HTTP response headers.
-   Check whether directory indexes or sample pages are exposed.
-   Observe whether error responses disclose stack traces or internal
    details.
-   Review TLS and cookie settings.
-   Inspect cloud permissions only where the assessment is authorized.
-   Compare deployed settings against an approved hardening baseline.

### 5.6 Example scenario

A production server still contains a sample administrative application
installed by default. Its default credentials were never changed. An
attacker discovers the application and gains access using those
credentials.

**Key lesson:** Secure configuration must be repeatable, reviewed, and
maintained throughout the application's lifetime.

------------------------------------------------------------------------

## 6. A03:2025 --- Software Supply Chain Failures

### 6.1 What are Software Supply Chain Failures?

Modern applications depend on external libraries, frameworks, packages,
build tools, plugins, container images, code repositories, and
deployment services.

A Software Supply Chain Failure occurs when a weakness or compromise
affects the process of creating, building, distributing, or updating
software. The risk is broader than simply using an old library with a
known vulnerability.

### 6.2 Common examples

-   Direct or transitive dependencies are outdated or vulnerable.
-   A project uses an unmaintained third-party component.
-   A package is downloaded from an untrusted source.
-   A package repository or vendor account is compromised.
-   CI/CD credentials are exposed.
-   Build systems permit unauthorized changes.
-   Developer tools or IDE extensions are compromised.
-   Dependencies are not inventoried.
-   Updates are installed without review or compatibility testing.
-   No separation of duties exists between writing code and promoting it
    to production.

### 6.3 Impact

-   Malicious code can enter a trusted application.
-   A compromised dependency may inherit the application's privileges.
-   Build or deployment credentials may be stolen.
-   Multiple products or customers may be affected by one upstream
    compromise.
-   Vulnerable components can expose systems to data theft or remote
    compromise.

### 6.4 How to prevent it

1.  **Maintain a Software Bill of Materials (SBOM):** Record the
    components and versions used by the application.
2.  **Track transitive dependencies:** A library may depend on other
    libraries that also need monitoring.
3.  **Scan continuously:** Use software composition analysis tools and
    monitor vulnerability advisories.
4.  **Use trusted sources:** Obtain packages from official repositories
    over secure connections.
5.  **Verify package integrity:** Prefer signed packages and validate
    provenance where available.
6.  **Remove unused dependencies:** Reduce the attack surface.
7.  **Patch based on risk:** Prioritize exposed and high-impact
    vulnerabilities.
8.  **Secure CI/CD:** Apply MFA, least privilege, protected branches,
    scoped secrets, and audit logs.
9.  **Separate duties:** Require review or approval before production
    promotion.
10. **Use staged rollouts:** Limit the impact of a compromised or faulty
    update.
11. **Monitor unsupported components:** Replace libraries that no longer
    receive security fixes.

Useful tools mentioned in the source include OWASP Dependency-Track,
OWASP Dependency-Check, Retire.js, and SBOM tooling such as CycloneDX.

### 6.5 Safe testing approach

-   Inventory application dependencies and versions.
-   Check dependencies against trusted vulnerability databases.
-   Inspect whether CI/CD secrets are properly scoped and protected.
-   Review package sources and lockfiles.
-   Check whether build artifacts are traceable to reviewed source code.
-   Confirm that updates and releases follow an approval process.

### 6.6 Example scenario

A trusted software vendor is compromised and distributes a malicious
update. Organizations that install the update may unknowingly introduce
malicious code into their own environments. The supplied OWASP material
references the SolarWinds compromise as a well-known supply-chain
example.

**Key lesson:** An application's security depends not only on its own
code, but also on the components and processes used to build and deliver
it.

------------------------------------------------------------------------

## 7. A04:2025 --- Cryptographic Failures

### 7.1 What are Cryptographic Failures?

Cryptographic Failures occur when sensitive information is not protected
adequately through encryption, hashing, key management, or secure
communication.

The category includes missing encryption, weak algorithms, predictable
randomness, exposed keys, poor password storage, and incorrect
cryptographic implementation.

### 7.2 Common examples

-   Sensitive information is transmitted over unencrypted HTTP.
-   Weak or obsolete algorithms are used.
-   Passwords are stored as plaintext or with fast, unsalted hashes.
-   Cryptographic keys are committed to source-code repositories.
-   Keys are reused or never rotated.
-   Random tokens are generated using predictable random-number
    functions.
-   TLS certificates are not validated correctly.
-   Initialization vectors or nonces are reused incorrectly.
-   Sensitive data is cached in shared locations.
-   Encryption is used without suitable integrity/authentication
    protection.

### 7.3 Sensitive data that may require protection

-   Passwords and authentication secrets.
-   Payment-card information.
-   Personal information.
-   Health records.
-   Session tokens.
-   Business-confidential information.

### 7.4 Impact

-   Confidential information may be read by unauthorized parties.
-   Stolen password hashes may be cracked.
-   Sessions may be hijacked.
-   Data may be modified while in transit.
-   Exposed keys may allow attackers to decrypt or forge protected data.

### 7.5 How to prevent it

1.  Classify data and identify what must be protected.
2.  Avoid collecting or retaining sensitive data unnecessarily.
3.  Encrypt sensitive data at rest.
4.  Protect data in transit using modern TLS configurations.
5.  Use trusted cryptographic libraries and standard algorithms.
6.  Store passwords using adaptive, salted password-hashing algorithms
    such as Argon2id, scrypt, or PBKDF2 with appropriate parameters.
7.  Generate keys and security-sensitive random values with a
    cryptographically secure random number generator.
8.  Store high-value keys in a suitable key-management system or
    hardware security module.
9.  Restrict access to keys and rotate them when required.
10. Avoid deprecated algorithms such as MD5 and SHA-1 for
    security-sensitive purposes.
11. Use authenticated encryption where appropriate.
12. Disable caching of sensitive responses.
13. Enforce HTTPS and use HSTS where appropriate.

### 7.6 Safe testing approach

-   Check whether login and sensitive pages use HTTPS.
-   Review TLS configuration with approved tools.
-   Inspect cookie security attributes.
-   Review how passwords and secrets are stored, using authorized code
    or configuration review.
-   Search repositories for accidentally committed secrets in an
    approved assessment.
-   Confirm that certificate validation and key-management processes are
    implemented correctly.

### 7.7 Example scenario

A website does not enforce HTTPS consistently. A user connects through
an untrusted network, and an attacker is able to interfere with insecure
traffic and obtain a session cookie. The attacker may then attempt to
reuse the cookie to access the user's session.

**Key lesson:** Encryption must be correctly selected, configured,
implemented, and maintained. Merely saying that an application uses
encryption is not enough.

------------------------------------------------------------------------

## 8. A05:2025 --- Injection

### 8.1 What is Injection?

Injection occurs when untrusted input is interpreted as part of a
command or query. Instead of treating user input as data, an application
accidentally allows it to change the meaning of instructions sent to an
interpreter.

Common forms include:

-   SQL Injection
-   NoSQL Injection
-   OS Command Injection
-   LDAP Injection
-   ORM Injection
-   Expression Language or template injection
-   Cross-Site Scripting (XSS)

The 2025 category includes a broad range of injection weaknesses. XSS is
included in this category.

### 8.2 Why injection happens

-   User input is not validated appropriately.
-   Queries are built by concatenating untrusted strings.
-   Parameterized interfaces are not used.
-   Data is inserted into commands without context-aware handling.
-   Developers assume that framework or ORM usage automatically makes
    every query safe.
-   Output is placed into a browser context without correct encoding.

### 8.3 Example: SQL Injection concept

A vulnerable application may construct a query by joining a SQL
statement with a user-supplied value:

``` java
String query =
    "SELECT * FROM accounts WHERE custID='" +
    request.getParameter("id") + "'";
```

The problem is that the input becomes part of the SQL command itself.
Specially crafted input may change the query's logic.

A safer approach is to use a parameterized query:

``` java
String query = "SELECT * FROM accounts WHERE custID = ?";
PreparedStatement statement = connection.prepareStatement(query);
statement.setString(1, request.getParameter("id"));
```

The parameterized interface keeps the supplied value separate from the
SQL structure.

### 8.4 Example: OS command injection concept

Passing user-controlled data directly into an operating-system command
can allow that data to be interpreted as command syntax. Avoid
constructing shell commands from untrusted strings. Prefer safe library
APIs that do not invoke a shell, validate inputs against an allowlist,
and restrict the process's privileges.

### 8.5 Impact

-   Unauthorized database access.
-   Disclosure, modification, or deletion of records.
-   Execution of unintended operating-system commands.
-   Account compromise.
-   Browser-side script execution in XSS cases.
-   Potential compromise of the application or its environment.

### 8.6 How to prevent it

1.  Keep data separate from commands and queries.
2.  Prefer parameterized queries and safe APIs.
3.  Use ORM features safely; do not concatenate untrusted input into
    query strings.
4.  Apply server-side allowlist validation where suitable.
5.  Encode output for the correct context, especially HTML, JavaScript,
    URL, and attribute contexts.
6.  Avoid shell invocation when a direct library or API is available.
7.  Use least privilege for database and application service accounts.
8.  Review stored procedures and dynamic query construction.
9.  Test parameters, headers, cookies, JSON, XML, and other input
    channels.
10. Use code review and appropriate SAST, DAST, and IAST testing.

### 8.7 Safe testing approach

-   Use a deliberately vulnerable lab or an authorized test instance.
-   Identify input fields, URL parameters, headers, and API properties.
-   Use harmless test strings to determine whether input is being
    interpreted unexpectedly.
-   Review server-side query construction where source code is
    available.
-   Confirm findings without extracting real data or causing destructive
    changes.

### 8.8 Example scenario

An application builds an account lookup query by concatenating a
browser-supplied account ID. Because the value is not treated as a
parameter, crafted input can change the query's logic and potentially
expose records beyond the intended account.

**Key lesson:** Validate input, but do not rely on validation alone. The
strongest general defense is to keep untrusted data separate from
executable commands.

------------------------------------------------------------------------

## 9. A06:2025 --- Insecure Design

### 9.1 What is Insecure Design?

Insecure Design refers to missing or ineffective security controls in
the architecture, requirements, or business logic of an application.

It is important to distinguish **insecure design** from **insecure
implementation**:

-   A design flaw exists because the necessary security control was
    never planned or specified.
-   An implementation flaw occurs when a required control exists in the
    design but is coded incorrectly.

A perfect implementation cannot compensate for a security control that
was never designed.

### 9.2 Common examples

-   No threat modeling is performed.
-   Business rules do not define limits for sensitive actions.
-   Password reset workflows do not adequately verify identity.
-   File upload requirements do not consider dangerous file types or
    storage location.
-   Multi-step transactions do not define safe state transitions.
-   Rate limits and abuse controls are not included in the design.
-   Tenant separation is not considered in a multi-tenant application.
-   Security requirements are missing from project planning.

### 9.3 Impact

-   Attackers may abuse legitimate business functionality.
-   Fraudulent transactions may be possible.
-   Users may bypass intended workflow restrictions.
-   Sensitive operations may lack adequate verification.
-   Security weaknesses may be expensive to fix after deployment.

### 9.4 How to prevent it

1.  Define security and privacy requirements before implementation.
2.  Identify important assets, trust boundaries, users, and threat
    actors.
3.  Perform threat modeling during design.
4.  Define expected and forbidden business states.
5.  Use secure design patterns and reference architectures.
6.  Define limits for sensitive actions and high-risk workflows.
7.  Plan tenant isolation and authorization boundaries.
8.  Include security testing in the development lifecycle.
9.  Review designs when requirements or architecture change.
10. Ensure the project has sufficient resources for security design,
    testing, and maintenance.

### 9.5 Safe testing approach

-   Review application workflows and business rules.
-   Check whether high-risk actions have appropriate verification.
-   Test documented limits using test accounts and test data.
-   Examine whether multi-step operations can enter invalid states.
-   Review threat models and security requirements where available.

### 9.6 Example scenario

An online payment system allows a user to change the payment amount
between the confirmation and processing stages. The design never
required the server to bind the confirmed amount to the final
transaction. A user may exploit this missing business rule.

**Key lesson:** Security must be designed into the application before
code is written, not added only after vulnerabilities are discovered.

------------------------------------------------------------------------

## 10. A07:2025 --- Authentication Failures

### 10.1 What are Authentication Failures?

Authentication verifies that a user, service, or system is who it claims
to be. Authentication Failures occur when identity verification or
session management is weak or incorrectly implemented.

This category was previously named Identification and Authentication
Failures in the 2021 edition.

### 10.2 Common examples

-   Weak or commonly used passwords are accepted.
-   Brute-force or credential-stuffing attempts are not limited.
-   Multi-factor authentication is missing for sensitive accounts.
-   Password reset flows can be abused.
-   Session identifiers are predictable or exposed.
-   Session IDs are not rotated after login or privilege changes.
-   Logout does not invalidate the server-side session.
-   Authentication tokens are stored or handled insecurely.
-   Account recovery does not verify the user's identity adequately.

### 10.3 Impact

-   Account takeover.
-   Unauthorized access to sensitive data.
-   Impersonation of legitimate users.
-   Abuse of privileged accounts.
-   Fraudulent activity performed through compromised accounts.

### 10.4 How to prevent it

1.  Use established authentication frameworks and libraries.
2.  Require strong, unique passwords and block known compromised
    passwords where feasible.
3.  Implement multi-factor authentication, especially for privileged and
    high-risk accounts.
4.  Apply rate limits and suitable protections against automated login
    attempts.
5.  Use secure password-reset and account-recovery workflows.
6.  Protect session cookies with `Secure`, `HttpOnly`, and appropriate
    `SameSite` settings.
7.  Rotate session identifiers after authentication and privilege
    changes.
8.  Invalidate sessions on logout and other relevant security events.
9.  Use short-lived access tokens and a secure refresh/revocation
    strategy.
10. Monitor suspicious authentication activity.

### 10.5 Safe testing approach

-   Review login, logout, password reset, and account recovery
    workflows.
-   Check session rotation and invalidation using test accounts.
-   Verify cookie attributes.
-   Confirm rate limiting in a controlled test environment.
-   Check whether MFA is enforced for roles and actions that require it.

### 10.6 Example scenario

A web application allows unlimited login attempts and does not detect
repeated failures. An attacker can automate password guesses or try
credentials exposed in another breach. If a user's password is reused,
the account may be compromised.

**Key lesson:** Authentication is not just a login form. It includes
recovery, session handling, MFA, monitoring, and protection against
automated abuse.

------------------------------------------------------------------------

## 11. A08:2025 --- Software or Data Integrity Failures

### 11.1 What are Software or Data Integrity Failures?

This category concerns failures to verify that software, code, updates,
and important data are trustworthy and have not been altered.

It focuses on integrity at the application and artifact level. The
broader A03 category covers supply-chain compromises across the wider
ecosystem.

### 11.2 Common examples

-   Software updates are installed without signature verification.
-   An application downloads plugins or libraries from untrusted
    sources.
-   CI/CD pipelines accept unverified artifacts.
-   Serialized data from an untrusted client is deserialized without
    adequate safeguards.
-   Important client-controlled data is trusted without integrity
    checks.
-   Code or configuration changes are not reviewed.

### 11.3 Impact

-   Malicious code may be executed.
-   Application behavior may be altered.
-   Attackers may manipulate trusted data.
-   Unauthorized changes may reach production.
-   Insecure deserialization may lead to serious application compromise.

### 11.4 How to prevent it

1.  Verify software and update signatures.
2.  Obtain dependencies from trusted repositories.
3.  Maintain review and approval processes for code and configuration
    changes.
4.  Protect CI/CD pipelines with access controls and separation of
    duties.
5.  Verify artifact provenance and integrity before deployment.
6.  Do not deserialize untrusted data without appropriate safeguards.
7.  Use integrity checks to detect tampering and replay where
    applicable.
8.  Keep build and deployment processes auditable.

### 11.5 Safe testing approach

-   Review update mechanisms and signature validation.
-   Check whether build artifacts can be traced to approved source
    changes.
-   Inspect CI/CD access permissions.
-   Review data serialization and deserialization paths.
-   Verify that external packages and plugins come from trusted sources.

### 11.6 Example scenario

A device downloads firmware updates but does not verify a digital
signature. If an attacker can replace the update package, the device may
install software that was not produced by the legitimate vendor.

**Key lesson:** Never trust an update, artifact, package, or serialized
object merely because it arrived through an expected workflow. Verify
its source and integrity.

------------------------------------------------------------------------

## 12. A09:2025 --- Security Logging and Alerting Failures

### 12.1 What are Security Logging and Alerting Failures?

Security logging records important events. Monitoring analyzes those
events, while alerting notifies responsible teams when suspicious or
dangerous activity occurs.

A system may have logs but still fail to detect attacks if nobody
monitors them or if alerts are not generated and acted upon. The 2025
category name emphasizes alerting as well as logging.

### 12.2 Common examples

-   Failed logins are not recorded.
-   Access-control failures are not logged.
-   Logs do not contain enough context to investigate incidents.
-   Logs can be modified or deleted by an attacker.
-   Logs are stored only on the affected server.
-   Sensitive personal information or secrets are written into logs.
-   Log data is not encoded safely, creating log-injection risks.
-   Alerts are missing, ignored, or generated too late.
-   Excessive false positives overwhelm the security team.
-   Incident-response playbooks are missing or outdated.

### 12.3 Impact

-   Attacks may continue without detection.
-   Incident response may be delayed.
-   Investigators may be unable to reconstruct events.
-   Attackers may hide activity by modifying logs.
-   Organizations may not meet audit or regulatory requirements.

### 12.4 How to prevent it

1.  Log authentication successes and failures.
2.  Log authorization failures and important security events.
3.  Include sufficient context, such as timestamp, account, source, and
    action, without exposing secrets.
4.  Protect logs against unauthorized modification and deletion.
5.  Centralize logs and back them up.
6.  Encode log data correctly to prevent log injection.
7.  Create meaningful alerting rules and thresholds.
8.  Reduce false positives through tuning and prioritization.
9.  Maintain incident-response playbooks.
10. Test whether important security events actually generate alerts.
11. Consider honeytokens for detecting access to resources that should
    never be used.

Tools and approaches mentioned in the source include the OWASP
ModSecurity Core Rule Set and centralized log-analysis stacks such as
Elasticsearch, Logstash, and Kibana (ELK).

### 12.5 Safe testing approach

-   Generate controlled failed-login events using a test account.
-   Confirm that access-control failures are recorded.
-   Check whether alerts reach the responsible monitoring system.
-   Verify log retention and access restrictions.
-   Confirm that passwords, tokens, and unnecessary sensitive data are
    not recorded.

### 12.6 Example scenario

An attacker accesses and modifies sensitive records over an extended
period. The organization does not detect the activity because the
application has insufficient logging and monitoring. The incident is
discovered only after an external party reports it.

**Key lesson:** Logging without monitoring and alerting provides limited
protection. Security events must lead to timely investigation and
response.

------------------------------------------------------------------------

## 13. A10:2025 --- Mishandling of Exceptional Conditions

### 13.1 What is Mishandling of Exceptional Conditions?

This is a new category in the 2025 edition. It covers failures to
prevent, detect, or safely handle unusual conditions such as missing
input, unexpected errors, resource exhaustion, network failures, and
inconsistent application states.

A program may behave securely during normal operation but become
vulnerable when an unexpected condition occurs.

### 13.2 Common examples

-   Detailed error messages expose sensitive information.
-   Missing parameters are not handled safely.
-   Null values cause unexpected behavior.
-   Insufficient privileges are handled incorrectly.
-   An operation continues after a critical step fails.
-   Transactions are only partially completed.
-   Exceptions leave files, locks, or other resources unreleased.
-   The system fails open when it should deny access.
-   Race conditions or inconsistent states affect sensitive operations.
-   Resource limits are missing, enabling exhaustion.

### 13.3 What does "fail open" mean?

A system **fails open** when an error or unavailable security check
causes access to be allowed instead of denied.

For example, if an authorization service becomes unavailable, a
protected operation must not automatically proceed as if authorization
succeeded. For security-sensitive decisions, the safer behavior is
generally to fail closed.

### 13.4 Impact

-   Sensitive information may be exposed through error messages.
-   Transactions may be incomplete or inconsistent.
-   Resources may be exhausted, causing denial of service.
-   Security checks may be bypassed during failures.
-   Race conditions may cause duplicate or fraudulent operations.
-   Application data may become corrupted.

### 13.5 How to prevent it

1.  Plan for abnormal conditions during design.
2.  Handle errors close to where they occur.
3.  Use a consistent global exception-handling strategy as a safety net.
4.  Return understandable, non-sensitive error messages to users.
5.  Log errors with appropriate context.
6.  Alert on repeated or suspicious failures.
7.  Fail closed for security-sensitive operations.
8.  Roll back the entire transaction if a critical step fails.
9.  Release resources reliably.
10. Apply rate limits, quotas, throttling, and timeouts.
11. Validate input and handle missing or unexpected values.
12. Perform code review, static analysis, stress testing, and
    penetration testing.

### 13.6 Safe testing approach

-   Test missing, malformed, and unexpected input in a controlled
    environment.
-   Trigger recoverable errors and confirm that the application returns
    safe responses.
-   Check whether failed transactions are rolled back completely.
-   Verify that temporary files, locks, and resources are released.
-   Review whether authorization failures remain denied when dependent
    services fail.
-   Check whether repeated errors generate useful logs and alerts.

### 13.7 Example scenario

A money transfer contains three steps: debit the sender, credit the
recipient, and record the transaction. If the application fails after
debiting the sender but before crediting the recipient, it must roll
back the entire operation. If it leaves the transaction partially
complete, account balances may become inconsistent.

**Key lesson:** Applications must be designed to fail safely. Error
handling is a security control, not merely a usability feature.

------------------------------------------------------------------------

## 14. Practical Security Testing Workflow

The following workflow can help structure an authorized web application
assessment.

### Step 1 --- Define scope and permission

-   Identify the application, domains, APIs, and environments included
    in the assessment.
-   Obtain written authorization.
-   Agree on testing windows and prohibited actions.
-   Use test accounts and test data wherever possible.

### Step 2 --- Map the application

-   Identify pages, forms, API endpoints, and user roles.
-   Understand authentication and session behavior.
-   Identify sensitive data and important business functions.
-   Map third-party components and external integrations.

### Step 3 --- Review access control

-   Compare permissions across user roles.
-   Check record ownership enforcement.
-   Test direct requests to restricted functions.
-   Verify authorization across all API methods.

### Step 4 --- Review configuration

-   Inspect security headers and cookie attributes.
-   Check error handling and debug exposure.
-   Review TLS configuration.
-   Identify unnecessary exposed services or files within the approved
    scope.

### Step 5 --- Review dependencies and integrity

-   Inventory software components.
-   Check for known vulnerable or unsupported dependencies.
-   Review package sources and update verification.
-   Inspect CI/CD permissions and artifact integrity controls.

### Step 6 --- Test input handling

-   Identify user-controlled input points.
-   Review query construction and command execution paths.
-   Test safely for injection using non-destructive inputs.
-   Check output encoding and validation.

### Step 7 --- Review design and authentication

-   Assess sensitive business workflows.
-   Review account recovery and session management.
-   Check MFA and automated-login protections.
-   Look for missing business limits and unsafe state transitions.

### Step 8 --- Review monitoring and exceptional conditions

-   Confirm important events are logged.
-   Confirm relevant alerts are generated and handled.
-   Test safe error behavior and transaction rollback.
-   Check rate limits and resource controls.

### Step 9 --- Document and report findings

For each finding, record:

-   Title and OWASP category.
-   Affected endpoint or component.
-   Preconditions and affected user role.
-   Clear reproduction steps using test data.
-   Expected and actual behavior.
-   Evidence such as sanitized requests and responses.
-   Business and technical impact.
-   Severity and remediation recommendation.
-   Retest status.

### Step 10 --- Retest fixes

After remediation, repeat the relevant test cases and verify that the
fix works without breaking legitimate application behavior.

------------------------------------------------------------------------

## 15. Developer Security Checklist

### Access control

-   [ ] Authorization is enforced server-side.
-   [ ] Access is denied by default.
-   [ ] Object ownership is verified.
-   [ ] All API methods enforce permissions.
-   [ ] Sessions and tokens are invalidated appropriately.

### Configuration

-   [ ] Default credentials are removed or changed.
-   [ ] Debug mode is disabled in production.
-   [ ] Directory listing is disabled.
-   [ ] Unnecessary services and components are removed.
-   [ ] Security headers and cookie settings are reviewed.
-   [ ] Cloud permissions follow least privilege.

### Supply chain

-   [ ] Dependencies are inventoried.
-   [ ] Transitive dependencies are tracked.
-   [ ] Vulnerability scanning is performed.
-   [ ] Packages come from trusted sources.
-   [ ] CI/CD secrets and permissions are protected.
-   [ ] Releases and artifacts are traceable.

### Cryptography

-   [ ] Sensitive data is classified.
-   [ ] Data in transit is protected.
-   [ ] Sensitive data at rest is encrypted where required.
-   [ ] Passwords use adaptive salted hashing.
-   [ ] Keys and secrets are not committed to source control.
-   [ ] Secure random generation and key management are used.

### Injection

-   [ ] Database queries are parameterized.
-   [ ] Untrusted data is not concatenated into shell commands.
-   [ ] Input is validated server-side.
-   [ ] Output is encoded for its context.
-   [ ] Code review and security testing cover input paths.

### Design and authentication

-   [ ] Security requirements are defined before implementation.
-   [ ] Threat modeling is performed for important systems.
-   [ ] Sensitive workflows have appropriate business controls.
-   [ ] MFA is enabled where appropriate.
-   [ ] Login and recovery flows resist automated abuse.
-   [ ] Session handling is secure.

### Integrity, logging, and errors

-   [ ] Updates and artifacts are integrity-checked.
-   [ ] Untrusted serialized data is handled safely.
-   [ ] Security events are logged.
-   [ ] Logs are protected and monitored.
-   [ ] Alerts have clear response playbooks.
-   [ ] Errors do not expose sensitive implementation details.
-   [ ] Failed transactions roll back safely.
-   [ ] Resource limits and timeouts are configured.

------------------------------------------------------------------------

## 16. Conclusion

The OWASP Top 10:2025 provides a useful overview of major risks
affecting modern web applications. It highlights that application
security is not limited to finding coding mistakes. Security also
depends on authorization, configuration, software dependencies,
cryptography, application design, authentication, integrity
verification, monitoring, and safe error handling.

A strong security program combines secure design, secure development
practices, repeatable configuration management, continuous testing,
monitoring, and incident response. Developers and security testers
should use the Top 10 as a starting point and consult the detailed OWASP
standards and testing guidance for each technology and application.

**Important:** The OWASP Top 10 is an awareness document, not a
substitute for a complete threat model, secure development standard, or
application-specific risk assessment.

------------------------------------------------------------------------

## 17. References

### OWASP Top 10:2025

-   [OWASP Top 10:2025 --- Official project](https://owasp.org/Top10/)
-   [A01:2025 --- Broken Access
    Control](https://top10.owasp.org/2025/A01_2025-Broken_Access_Control/)
-   [A02:2025 --- Security
    Misconfiguration](https://top10.owasp.org/2025/A02_2025-Security_Misconfiguration/)
-   [A03:2025 --- Software Supply Chain
    Failures](https://top10.owasp.org/2025/A03_2025-Software_Supply_Chain_Failures/)
-   [A04:2025 --- Cryptographic
    Failures](https://top10.owasp.org/2025/A04_2025-Cryptographic_Failures/)
-   [A05:2025 ---
    Injection](https://top10.owasp.org/2025/A05_2025-Injection/)
-   [A06:2025 --- Insecure
    Design](https://top10.owasp.org/2025/A06_2025-Insecure_Design/)
-   [A07:2025 --- Authentication
    Failures](https://top10.owasp.org/2025/A07_2025-Authentication_Failures/)
-   [A08:2025 --- Software or Data Integrity
    Failures](https://top10.owasp.org/2025/A08_2025-Software_or_Data_Integrity_Failures/)
-   [A09:2025 --- Security Logging & Alerting
    Failures](https://top10.owasp.org/2025/A09_2025-Security_Logging_and_Alerting_Failures/)
-   [A10:2025 --- Mishandling of Exceptional
    Conditions](https://top10.owasp.org/2025/A10_2025-Mishandling_of_Exceptional_Conditions/)

### Additional OWASP resources

-   [OWASP Web Security Testing
    Guide](https://owasp.org/www-project-web-security-testing-guide/)
-   [OWASP Application Security Verification
    Standard](https://owasp.org/www-project-application-security-verification-standard/)
-   [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
-   [OWASP
    Dependency-Track](https://owasp.org/www-project-dependency-track/)
-   [OWASP
    Dependency-Check](https://owasp.org/www-project-dependency-check/)
-   [OWASP CycloneDX](https://owasp.org/www-project-cyclonedx/)

### Related references

-   [MITRE CWE](https://cwe.mitre.org/)
-   [CVE --- Common Vulnerabilities and Exposures](https://www.cve.org/)
-   [National Vulnerability Database](https://nvd.nist.gov/)
-   [Open Source Vulnerabilities (OSV)](https://osv.dev/)

------------------------------------------------------------------------


