# Broken Authentication and Session Management

Many websites require users to log in to access their data or engage with the website services, etc. More often than not, this is done using a username and password. With this information, a site will assign and send each logged-in visitor a unique session ID that serves as a key to the user’s identity on the server.

When these bedrock systems are "broken," threat actors can easily exploit them. This vulnerability is extremely broad in nature, with multiple attack vectors, including dictionary attacks, XSS/XFS, side-channel attacks, SQL injections, and most types of phishing.

## Common examples of broken authentication and session management

1. Weak or [Common passwords](https://github.com/danielmiessler/SecLists/tree/master/Passwords) are allowed allowing dictionary brute force attacks
2. Weak or ineffective credential recovery/forgot-password processes, which can be easily brute-forced.
3. Exposed session IDs or session IDs that can be calculated or brute-forced
4. Persistent session IDs are not properly invalidated during logout or a period of inactivity.
5. When re-authentication is not required for administrative or destructive processes
6. Inappropriate caching of session IDs
7. Predictable authentication tokens

## How to penetrate test for this vulnerability

1. Try to create a new user with simple or [Common passwords](https://github.com/danielmiessler/SecLists/tree/master/Passwords).
2. Write a script or a pen-testing application to brute force [Common passwords](https://github.com/danielmiessler/SecLists/tree/master/Passwords) and [common usernames](https://github.com/danielmiessler/SecLists/tree/master/Usernames).
3. Log out, and then try navigating to URLs that require authentication.
4. If the application uses cookies to manage sessions, try copying the cookies to a different computer and see if the session persists.
5. Analyse cookies for patterns that could be reverse-engineered or brute-forced.

## How to countermeasure this vulnerability

1. Enforce strong passwords
2. [Log](../defensive_data_handling/README.md#logging) all failed login attempts and implement a failed login policy. For example, when multiple failed login attempts are detected from the same IP address or same username.
3. Implement a secure, server-side session management system that creates a new, random session ID with high complexity each time someone logs in. Ensure the session ID is not visible in the web page's URL, is kept safe, and is properly discarded following a user's logout, periods of inactivity, or after session timeouts. For example, install and configure [Flask Session](https://flask-session.readthedocs.io/en/latest/)
4. Implement [two-factor authentication](../two_factor_authentication/README.md).
5. Conduct regular [security audits and testing](../security_testing_approaches/README.md).
6. Implement strong rate limiting for a login page. For example, install and configure [Flask Limiter](https://flask-limiter.readthedocs.io/en/stable/)

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it. A `# ...` comment marks lines that have been left out.

### Pattern 1: Password not matched to the user

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[user_management.py](../../user_management.py), `retrieveUsers()`

```python
cur.execute(f"SELECT * FROM users WHERE username = '{username}'")
if cur.fetchone() == None:
    con.close()
    return False
else:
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
con.close()
if row is None:
    return False
return bcrypt.checkpw(password.encode(), row[0].encode())
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure code asks two separate questions: "does this username exist?" and "does *anyone* have this password?" A threat actor can sign up with their own password, then log in as `admin` with it. The secure code gets the stored hash for that one user and checks the password against it. It relies on passwords being [hashed when they are saved](../encrypting_passwords/README.md). The [side channel example](../file_attacks_and_side_channel_attacks/side_channel_example/README.md) improves this code further.

</td>
</tr>
</table>

### Pattern 2: Login is not remembered

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `home()`

```python
if isLoggedIn:
    dbHandler.listFeedback()
    return render_template("/success.html", value=username, state=isLoggedIn)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
if isLoggedIn:
    session.clear()
    session["username"] = username
    return redirect("/success.html")
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure app shows the success page but keeps no record of who logged in, so later requests cannot be checked. The secure version stores the username in a session cookie that Flask signs, so a user cannot change it without being detected. Clearing the old session first means nothing left over from before the login is trusted.

</td>
</tr>
</table>

### Pattern 3: Private page open to everyone

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `addFeedback()`

```python
@app.route("/success.html", methods=["POST", "GET", "PUT", "PATCH", "DELETE"])
def addFeedback():
    # ...
    else:
        dbHandler.listFeedback()
        return render_template("/success.html", state=True, value="Back")
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
@app.route("/success.html", methods=["POST", "GET"])
def addFeedback():
    if "username" not in session:
        return redirect("/")
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

In the unsecure app, anyone can skip the login by typing `/success.html` into the address bar. The secure version checks the session on the server before doing anything else, for both viewing and posting feedback. Hiding a link in the menu is not access control.

</td>
</tr>
</table>

### Pattern 4: Session cookie left unprotected

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), app setup

```python
app = Flask(__name__)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
import os
from datetime import timedelta

app = Flask(__name__)
app.config.update(
    SECRET_KEY=os.environ["SECRET_KEY"],
    SESSION_COOKIE_SECURE=True,
    SESSION_COOKIE_HTTPONLY=True,
    SESSION_COOKIE_SAMESITE="Lax",
    PERMANENT_SESSION_LIFETIME=timedelta(minutes=15),
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The app sets no session options. Once sessions are added, these settings protect the cookie: `SECURE` sends it only over HTTPS, `HTTPONLY` hides it from JavaScript so XSS cannot read it, and `SAMESITE` stops other websites' forms from sending it. The 15-minute limit applies if you also set `session.permanent = True` at login. It makes a stolen cookie useful for a much shorter time.

</td>
</tr>
</table>

### Pattern 5: Logout that does not log out

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/layout.html](../../templates/layout.html), navigation menu

```html
<li><a href="?url=/">Logout</a></li>
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/layout.html](../../templates/layout.html)

```html
<li>
  <form action="/logout" method="POST">
    <input type="hidden" name="csrf_token" value="{{ csrf_token() }}">
    <button type="submit">Logout</button>
  </form>
</li>
```

[main.py](../../main.py)

```python
@app.route("/logout", methods=["POST"])
def logout():
    session.clear()
    return redirect("/")
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure link only returns to the home page. With sessions added, the next person to use the computer would still be logged in. The secure version deletes the session. It uses POST with a [CSRF token](../CSRF/README.md) so another website cannot log users out. Flask's built-in session lives in the cookie, so a copy stolen earlier works until it expires. A server-side session, such as Flask Session, can be cancelled immediately.

</td>
</tr>
</table>

### Pattern 6: Unlimited password guesses

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `home()`

```python
@app.route("/index.html", methods=["POST", "GET", "PUT", "PATCH", "DELETE"])
@app.route("/", methods=["POST", "GET"])
def home():
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    get_remote_address, app=app, storage_uri="memory://"
)


@app.route("/index.html", methods=["POST", "GET"])
@app.route("/", methods=["POST", "GET"])
@limiter.limit("5 per minute", methods=["POST"])
def home():
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure login accepts guesses as fast as a script can send them, which makes a dictionary attack practical. The secure version allows five login attempts per minute from each IP address, then replies `429 Too Many Requests`. Normal users rarely notice, but a list of 10,000 passwords now takes more than a day from one address.

</td>
</tr>
</table>
