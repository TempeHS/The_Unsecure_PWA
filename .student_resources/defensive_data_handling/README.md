# Defensive Data Handling

## Input validation

Input validation is a security control where input is checked to be valid data. It is best practice to validate data on entry to the application before it is stored or processed. If data is not valid it should be discarded and UI feedback provided to the user.

- [form field attributes](../secure_form_attributes/README.md) demonstrates best practices in front-end data validation.
- [Python regular expressions, REGEXR and binary selection](data_handler.py) demonstrates different approaches to prevent a code injection in the back-end.

## Data sanitisation

Data sanitisation is where data is 'sanitised' or cleaned so that it is safe to use. For a web page, this means replacing any potentially malicious characters with codes, so the text will display as expected but no processing will occur. For example, the malicious string `<script>alert(1)</script>` is sent to the browser as `&lt;script&gt;alert(1)&lt;/script&gt;`. The user sees the original text, but the script does not run.

### Data sanitisation methods

- The best practice is to store validated data as it was entered, and make it web-safe at the moment it is displayed. If data is made web-safe before it is stored and again when it is displayed, users will see codes such as `&lt;` in their text.
- [Jinja2](https://jinja.palletsprojects.com/en/3.1.x/) (built into Flask) automatically converts all strings into web-safe strings when it renders a `.html` template, unless `|safe` is used.
- If you build HTML without a template, use a library like [Python html](https://docs.python.org/3/library/html.html) to make each string web-safe.
- Making text web-safe does not prevent SQL injection. Use [query parameters](../SQL_Injection/README.md) for that.
- Content loaded from a JSON file or an API is not automatically safe. If JavaScript adds it to the page with `innerHTML`, malicious code in it can run. Use `textContent` instead, which always displays the content as plain text.

## Exception Handling

Exception handling is essential in defensive data handling as a malicious user may attempt to exploit the application by providing it with invalid input to attempt to trigger a vulnerability. While simple boolean analysis is the minimum. Students should be familiar with [Python exception handling](https://docs.python.org/3/tutorial/errors.html), specifically the [try](https://docs.python.org/3/reference/compound_stmts.html#try) statement. The Backend data validation with [regular expressions, REGEXR and binary selection](data_handler.py) provides a detailed example of this applied to defensive data handing.

## Logging

Developing and implementing logging as part of defensive data handling improves a developer's chances of detecting malicious behaviour. A log entry should be made with every error, exception or unexpected behaviour, and it should include sufficient details of the event to allow for improvement of data handling practices. A developer and their organisation should include cyclical log reviews as part of the software development lifecycle.

> [!Note]
> [logging is recommended as best practice by the Australian Signals Directorate's Australian Cyber Security Centre](https://www.cyber.gov.au/resources-business-and-government/maintaining-devices-and-systems/system-hardening-and-administration/system-monitoring/best-practices-event-logging-threat-detection).

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: Feedback accepted without checks

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `addFeedback()`

```python
feedback = request.form["feedback"]
dbHandler.insertFeedback(feedback)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
from flask import abort

feedback = request.form.get("feedback", "").strip()
if not 1 <= len(feedback) <= 500:
    abort(400)
dbHandler.insertFeedback(feedback)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure app stores whatever arrives, including blank entries or megabytes of text. The secure version decides what valid feedback looks like and rejects everything else before it reaches the database. The check is on the server because a threat actor can bypass the HTML form completely. Validation works alongside [parameterised queries](../SQL_Injection/README.md) and [output escaping](../XSS/README.md), and does not replace them.

</td>
</tr>
</table>

### Pattern 2: Sign up details accepted without checks

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `signup()`

```python
username = request.form["username"]
password = request.form["password"]
DoB = request.form["dob"]
dbHandler.insertUser(username, password, DoB)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
import re
from datetime import date
import data_handler  # copy data_handler.py next to main.py

username = request.form.get("username", "")
password = request.form.get("password", "")
DoB = request.form.get("dob", "")
try:
    if not re.fullmatch(r"[A-Za-z0-9_]{3,20}", username):
        raise ValueError("invalid username")
    data_handler.check_password(password)
    if date.fromisoformat(DoB) >= date.today():
        raise ValueError("date of birth is not in the past")
except ValueError as error:
    app.logger.warning("Sign up rejected: %s", error)
    return render_template("/signup.html"), 400
dbHandler.insertUser(username, password, DoB)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure app will create a user with a blank name, the password `a` and the birthday `banana`. The secure version uses an allow-list: it describes what is valid, which is safer than trying to list every dangerous character. `try` and `except` handle every failure in one place, so bad input gives a controlled `400` response. `fromisoformat` expects the `YYYY-MM-DD` format sent by a [date input](../secure_form_attributes/README.md).

</td>
</tr>
</table>

### Pattern 3: Errors shown to the user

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
@app.errorhandler(500)
def server_error(error):
    return "Sorry, something went wrong.", 500


if __name__ == "__main__":
    app.run(debug=False, host="127.0.0.1", port=5000)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

With `debug=True`, any error shows the user your source code and file paths. The page also includes a Python console, protected only by a PIN, that can run commands on the server. With debug off, the user sees a simple message and Flask still writes the full details to the server log, where only the developer can read them. `host="127.0.0.1"` also stops other computers on the network from connecting during development.

</td>
</tr>
</table>

### Pattern 4: Failed logins not recorded

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `home()`

```python
else:
    return render_template("/index.html")
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
else:
    app.logger.warning(
        "Failed login: user=%r ip=%s",
        username,
        request.remote_addr,
    )
    return render_template("/index.html"), 401
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

In the unsecure app, thousands of password guesses would go unnoticed. The secure version records who was targeted and from where, so an attack shows up when the logs are reviewed. `%r` shows line breaks as `\n`, so a threat actor cannot use the username to create fake log entries. Never log the password that was entered.

</td>
</tr>
</table>
