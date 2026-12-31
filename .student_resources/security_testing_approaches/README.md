# Security Testing Approaches

Software Engineers should consider security and privacy at every phase of the SDLC to ensure that security is an integral part of the development process. As an application moves through phases of the SDLC, the cost of patching a vulnerability increases.

| Phase                      | Security by Design Processes                                                                                                                        |
| -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Requirements definition    | <ul><li>Gather specific security and privacy requirements</li><li>Vulnerability assessment</li></ul>                                                |
| Determining specifications | <ul><li>Explicit security and privacy specifications</li><li>Risk assessment</li></ul>                                                              |
| Design                     | <ul><li>Threat modelling</li><li>Security design review</li><li>Security tests included in test designs</li></ul>                                   |
| Development                | <ul><li>Code reviews</li><li>Static application security testing</li></ul>                                                                          |
| Integration                | <ul><li>Risk assessment</li><li>Code reviews</li><li>Dynamic application security testing</li><li>Grey-box penetration testing</li></ul>            |
| Testing and debugging      | <ul><li>Code reviews</li><li>Static application security testing</li><li>Dynamic application security testing</li><li>Penetration testing</li></ul> |
| Installation               | <ul><li>Penetration testing</li><li>Vulnerability assessment</li></ul>                                                                              |
| Maintenance                | <ul><li>Log monitoring & reporting</li><li>Vulnerability assessment</li></ul>                                                                       |

## Code review

Code review is the process of thoroughly examining and evaluating an application's source code to identify potential security vulnerabilities at the code level. It is a manual approach to white-box testing.

| Area of focus            | Questions to ask                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Privacy                  | <ul><li>Is sensitive data stored that is not required for the application?</li><li>Is sensitive data in error logged to the log files?</li><li>Are passwords hashed before storage?</li><li>Can users download and delete their data?</li><li>Are users provided access to the privacy policy?</li><li>Are users who shouldn't have access to the log files able to access them (any or all employees)?</li></ul> |
| Authentication           | <ul><li>Are application users authenticated, or are they all treated as anonymous users?</li><li>What factors are used for authentication (such as passwords, tokens, and certificates)?</li><li>If passwords are being used, are there any policies regarding complexity or age in place?</li></ul>                                                                                                                        |
| Authorization            | <ul><li>Are there different roles that users can be given depending on the applications’ function?</li><li>Is the authorization data cached checked for each incoming request?</li><li>Are there any private, sensitive data files stored in the web root that are not authorized for the regular user?</li></ul>                                                                                                           |
| Data Validation          | <ul><li>Is the user-submitted data validated?</li><li>Is data validated as soon as it comes in from the user or when it is used by the code?</li><li>How is the data validation accomplished (whitelisting, blacklisting, min/max, etc.)?</li><li>Are you using a database? If so, are you passing arguments as query parameters?</li></ul>                                                                                                      |
| Exception/Error Handling | <ul><li>What approach(s) for error handling is being used?</li><li>What kind of details about an error are displayed to the user?</li><li>Are errors logged with enough detail for analysis?</li><li>Are database errors logged with enough detail for analysis?</li></ul>                                                                                                                                                  |
| Session Management       | <ul><li>Is there any way the application manages or stores session state, and if so, how?</li><li>How is the session id being generated?</li><li>Is the previous session deleted when a user logs into the site and creates a new session?</li><li>Are tokens used for session management? If yes, what algorithm is used?</li><li>Any timeouts for sessions?</li></ul>                                                     |
| Logging                  | <ul><li>Is any logging being used within the code?</li><li>Where are generated log messages sent?</li><li>Are you logging any input that is not validated first or data that has failed validation?</li><li>Are log messages time-stamped?</li><li>Is any sensitive data written to a log (e.g., password, API key, etc.)?</li></ul>                                                                                                 |
| Encryption               | <ul><li>Are there any encryption algorithms used within the code at all? (SSL, TLS, RSA?)</li><li>Are passwords hashed before storage with a 'salt' and a 'hash' algorithm?</li><li>Where did you get the library's implementation, and what version is it using?</li></ul>                                                                                                                                                      |

---

## Static application security testing (SAST)

Static application security testing (SAST), or static analysis, is a testing methodology that analyses source code to find security vulnerabilities. It is usually an automated approach to white-box testing that scans an application before the code is compiled.

[List of SAST tools](https://owasp.org/www-community/Source_Code_Analysis_Tools)

GitHub integrates a range of SAST tools; read the [GitHub Security Scan documentation](https://docs.github.com/en/code-security).

| _SAST advantages_                                  | _SAST disadvantages_                                           |
| -------------------------------------------------- | -------------------------------------------------------------- |
| - Reduction in manual effort                       | - Unable to detect business logic flaws                        |
| - Time efficient                                   | - Cannot discover runtime issues                               |
| - Can be performed at the early stages of the SDLC | - Not well suited to track issues where user input is involved |
| - Offers 100% code coverage                        | - Requires access to the source code                           |
| - Provide an elaborate report                      | - Unable to provide application Specific Recommendations       |

---

## Dynamic application security testing (DAST)

Dynamic application security testing (DAST) is a testing methodology in which testers examine an application while it’s running but have no knowledge of the application’s internal interactions or designs at the system level and no access or visibility of application source code. This is an automated approach to black-box testing.

[List of DAST tools](https://owasp.org/www-community/Vulnerability_Scanning_Tools)

| _DAST advantages_                                               | _DAST disadvantages_                                              |
| --------------------------------------------------------------- | ----------------------------------------------------------------- |
| Usually produces fewer false positives                          | Requires working application to be tested                         |
| Can discover runtime issues                                     | Needs special testing infrastructure and customization            |
| Can discover issues based on user interaction with the software | Often performed towards the end of the software development cycle |
| Does not require access to the source code                      | Does not cover all code paths                                     |

## Vulnerability assessment

A vulnerability assessment is a systematic review of a system's security weaknesses. It evaluates whether the system is susceptible to any known vulnerabilities, assigns severity levels to those vulnerabilities, and recommends remediation or mitigation. The focus of a vulnerability assessment is infrastructure, processes, and practices. It is more about the organisation than the source code of a single application.

### Specific vulnerability assessments

- _Host assessment_ – The assessment of critical servers, which may be vulnerable to attacks.
- _Network assessment_ – The assessment of policies and practices to prevent unauthorized access to private or public networks and network-accessible resources.
- _Database assessment_ – The assessment of databases and data systems for vulnerabilities and misconfigurations, identifying rogue datasets/databases or insecure dev/test environments.
- _Application scans_ – The identification of security vulnerabilities in web applications and their source code using DAST & SAST approaches.

### Threat Modelling vulnerabilities

Threat modelling is the process of using hypothetical scenarios, system diagrams, and testing to help secure systems and data. By identifying vulnerabilities, helping with risk assessment, and suggesting corrective action, threat modelling helps improve cybersecurity and trust in key business systems.

<table>
<tr>
    <td><strong>Threat</strong></td>
    <td>A threat actor will intercept a username and password and then use the credentials to gain access to the system</td>
</tr>
<tr>
    <td><strong>Countermeasure</strong></td>
    <td>2FA has been implemented</td>
</tr>
</table>

## Penetration testing

> [!WARNING]
> Students MUST be extremely aware of the legal implications of performing unauthorised penetration testing. Students MUST only perform penetration tests on their applications or peers' applications with expressed permission.

Penetration testing (or pen testing) is a security exercise in which a cyber-security expert attempts to find and exploit vulnerabilities in a computer system. The purpose of this simulated attack is to identify any weak spots in a system’s defences that attackers could exploit by deploying the same strategies. Penetration testing requires the use of both automated tools and brute-force attacks.

### Types of penetration testing

- _White-box pen test_ - In a white-box pen test, the tester will perform tests with full knowledge of the application, often live watching the logs as they perform tests.
- _Grey-box pen test_ - In a grey-box pen test, the tester will perform tests with some knowledge on the application.
- _Black-box pen test_ - In a black-box pen test, the tester is given no background or insight into the source code and is only provided the front end of the application.
- Organisational level penetration testing such as _Covert pen test_, _External pen test_ and _Internal pen test_ are not in the scope of this course.

### Brute force testing tools/support

- [XSS test scripts](../XSS/README.md#how-to-penetrate-test-for-this-vulnerability) some sample scripts to apply to input boxes to test for XSS vulnerabilities.
- [SQL Injections test scripts](https://www.w3schools.com/sql/sql_injection.asp) some sample scripts to apply to login and input boxes to test for SQL injection vulnerabilities.
- [Common usernames & passwords](https://github.com/danielmiessler/SecLists/tree/master/Passwords/Common-Credentials) to input to any dictionary or brute-force test.
- [Simple HTTP Request Tool](../flask_safe_API/index.html) a simple website to test HTTP requests for a localhost website.
- [CyberChef - The Cyber Swiss Army Knife](https://gchq.github.io/CyberChef/) A simple, intuitive web app for analysing and decoding data.

### Pen testing tools/support

- [ZAPROXY](https://www.zaproxy.org/) Open source penetration testing application.
- [View DNS](https://viewdns.info/) suite of DNS and hosting scanning tools.
- [MX Toolbox](https://mxtoolbox.com/NetworkTools.aspx) All of your MX record, DNS, blacklist and SMTP diagnostics in one integrated tool.
- [SSL Tools](https://www.ssllabs.com/projects/index.html) suite of SSL scanning tools.
- [Postman](https://www.postman.com/) A tool to test API's and applications.
- [Wireshark](https://www.wireshark.org/about.html) the world's foremost network protocol analyser.
- [An extensive list of open source pen-testing tools](https://www.esecurityplanet.com/applications/open-source-penetration-testing-tools/).

> [!CAUTION]
> For the [NESA software engineering syllabus](https://curriculum.nsw.edu.au/learning-areas/tas/software-engineering-11-12-2022/overview); students only need to know that penetration testing tools exist and have basic experience with using a tool and it's reporting capabilities. Students should not spend excessive time comparing or testing different tools.

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: Found by code review: a login logic flaw

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[user_management.py](../../user_management.py), `retrieveUsers()`

```python
cur.execute(f"SELECT * FROM users WHERE password = '{password}'")
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[user_management.py](../../user_management.py)

```python
cur.execute(
    "SELECT password FROM users WHERE username = ?",
    (username,),
)
row = cur.fetchone()
return row is not None and bcrypt.checkpw(
    password.encode(), row[0].encode()
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure query never mentions the username, so any user's password will unlock any account. A SAST tool can flag the f-string, but it does not know what a login is *supposed* to do. A person asking "whose password is this?" finds the flaw quickly. The secure version checks the password against the hash that belongs to that user.

</td>
</tr>
</table>

### Pattern 2: Found by SAST: debug mode left on

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), app start up

```python
app.run(debug=True, host="0.0.0.0", port=5000)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
app.run(debug=False, host="127.0.0.1", port=5000)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

`debug=True` can give a threat actor a Python console on the server, and `0.0.0.0` opens the app to the whole network. Both are fixed patterns in the source code, so a tool such as Bandit can find them in seconds without running the app. Scanning every change stops the mistake from coming back.

</td>
</tr>
</table>

### Pattern 3: Found by DAST: input reflected in the page

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/index.html](../../templates/index.html), user message

```html
<div>{{ msg|safe }}</div>
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/index.html](../../templates/index.html)

```html
<div>{{ msg }}</div>
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

A DAST tool sends test scripts such as `/?msg=<script>alert(1)</script>` to the running app and looks for them in the reply. The unsecure page returns the script unchanged, so it is reported. The secure page returns `&lt;script&gt;`, which the browser only displays. After patching, run the same test again to prove that the fix works.

</td>
</tr>
</table>

### Pattern 4: Found by vulnerability assessment: unknown library versions

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[requirements.txt](../../requirements.txt), first four lines

```text
Flask
Flask_cors
Flask-talisman
Flask-WTF
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[requirements.txt](../../requirements.txt)

```text
Flask==3.1.3
Flask-Cors==6.0.5
Flask-talisman==1.1.0
Flask-WTF==1.3.0
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

Without version numbers, each computer may install something different, so nobody can say which known vulnerabilities apply. Exact versions mean the code you tested is the code you release, and a tool such as `pip-audit` can check them against a list of known vulnerabilities. Versions must then be reviewed and updated regularly. [old_jquery.js](old_jquery.js), a library from 2009, shows what happens when they are not.

</td>
</tr>
</table>
