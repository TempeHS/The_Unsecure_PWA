# Cross-Site Request Forgery (CSRF)

Cross-Site Request Forgery (CSRF) is an attack that forces an end user to execute unwanted actions on a web application in which they’re currently authenticated. With a little help of social engineering (such as sending a link via email or chat), an attacker may trick the users of a web application into executing actions of the attacker’s choosing. If the victim is a normal user, a successful CSRF attack can force the user to perform state-changing requests like transferring funds, changing their email address, and so forth. If the victim is an administrative account, CSRF can compromise the entire web application. To build the attack, a threat actor needs to know which URL and form fields the application uses. For a public website, they can find these by viewing the page source.

## How to penetrate test for this vulnerability

1. Create a simple webpage with a duplicate form that declares the `value` attribute for each form input. See [index.html](index.html), which is set up as an example whale or spear phishing attack that a threat actor would use to exploit the vulnerability through a targeted victim who is known to have administration-level authorisation.
2. Submit the form. In the example, this is done by clicking the 'click to claim' link.
3. If you are doing white-box testing, look in the log and users table of the database to see if the user was added. If you are doing black-box testing, try the credentials and see if they are successful in logging in.

## How to countermeasure this vulnerability

- Implement a synchronizer token pattern (STP) where a secret and unique value for each request, is embedded by the web application in all HTML forms and verified on the server side. [Flask WTForms](https://flask-wtf.readthedocs.io/en/1.2.x/) applies this approach.
- End-user education.
- Implement a [Content Security Policy (CSP)](../content_security_policy/README.md) to reduce XSS, because a script running on your own site can read the token.
- Understand how the attack can be executed in the specific context of the application and user, then [code review](../security_testing_approaches/README.md#code-review) with specific scenarios in mind.
- Ask users to enter their password or a [2FA](../two_factor_authentication/README.md) code again before administrative operations.
- Set the session cookie to `SameSite=Lax` or `SameSite=Strict`, so it is not sent with forms submitted by other websites.

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: Forms without a token

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/signup.html](../../templates/signup.html), the sign up form

```html
<form action="/signup.html" method="POST" class="box">
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/signup.html](../../templates/signup.html)

```html
<form action="/signup.html" method="POST" class="box">
    <input type="hidden" name="csrf_token" value="{{ csrf_token() }}">
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

A form on any website can post to `/signup.html`, and the unsecure app cannot tell it apart from its own form. The secure form carries a secret token that is different for each user's session. A threat actor can copy the form, but cannot guess or read the token. Add the token to the forms in `index.html` and `success.html` as well.

</td>
</tr>
</table>

### Pattern 2: Server never checks where a request came from

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), app setup

```python
app = Flask(__name__)
# Enable CORS to allow cross-origin requests (needed for CSRF demo in Codespaces)
CORS(app)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
import os
from flask_wtf.csrf import CSRFProtect

app = Flask(__name__)
app.secret_key = os.environ["SECRET_KEY"]
csrf = CSRFProtect(app)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

A token only helps if the server checks it. `CSRFProtect` checks every POST, PUT, PATCH and DELETE request and replies `400 Bad Request` if the token is missing or wrong, so no route can be forgotten. `CORS(app)` has also been removed, because it lets scripts on any website read this app's responses. The secret key comes from an environment variable so that it is never saved in the code repository.

</td>
</tr>
</table>
