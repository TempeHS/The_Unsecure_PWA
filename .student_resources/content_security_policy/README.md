# Content Security Policy

Content Security Policy (CSP) can significantly reduce the risk and impact of cross-site scripting attacks in modern browsers. A CSP has been a W3C recommendation since 2016 and is now the industry standard in securing web applications.

More information on CSP: [w3c documentation](http://www.w3.org/TR/CSP2/)

## To add a Content Security Policy header to your Flask application

### Design your policy

Students can either follow the CSP documentation to design their policy or they can use a [CSP generator](https://www.validbot.com/tools/csp-wizard.php).

### Installation

[Flask-Talisman](https://pypi.org/project/flask-talisman/) is an extension that adds security headers, including your CSP, to a Flask app. It is listed in [requirements.txt](../../requirements.txt), or you can install it using pip.

```bash
$ pip install flask-talisman
```

## Usage

Write your policy as a Python dictionary, then pass it to `Talisman(...)` once, straight after you create the app. Talisman sends the policy with every response, so you do not need to add anything to each route.

### Add the policy to every page

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), app setup

```python
from flask_cors import CORS
import user_management as dbHandler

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
from flask_talisman import Talisman
import user_management as dbHandler

app = Flask(__name__)

csp = {
    "base-uri": "'self'",
    "default-src": "'self'",
    "style-src": "'self'",
    "script-src": "'self'",
    "img-src": "*",
    "media-src": "'self'",
    "font-src": "'self'",
    "object-src": "'self'",
    "child-src": "'self'",
    "connect-src": "'self'",
    "worker-src": "'self'",
    "report-uri": "/csp_report",
    "frame-ancestors": "'none'",
    "form-action": "'self'",
    "frame-src": "'none'",
}

talisman = Talisman(
    app,
    content_security_policy=csp,
    frame_options="DENY",
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

Each line of the dictionary is one rule: the type of content, then where it may come from. For example, `"script-src": "'self'"` means "only run scripts from my own server". Talisman turns the dictionary into a header and also adds other useful headers, such as `X-Content-Type-Options`, for you.

</td>
</tr>
</table>

> [!IMPORTANT]
> When debug mode is off, Talisman redirects every request to HTTPS and only sends the session cookie over HTTPS. Your pages will not load until [TLS](../SSL_TLS_Encryption/README.md) and a domain have been configured. While you are testing over HTTP, add `force_https=False` and `session_cookie_secure=False` to `Talisman(...)`, then remove them once TLS and a domain have been configured.

### Allow the Google font

The first line of [style.css](../../static/css/style.css) loads the Nunito font from Google. A policy of `'self'` blocks it, so your pages will show a plain font instead. Google uses two websites, one for the CSS and one for the font files, so you need to allow both.

<table>
<tr>
<th align="left">Before: font blocked</th>
<td>

[main.py](../../main.py)

```python
csp = {
    # ...
    "style-src": "'self'",
    "font-src": "'self'",
}
```

</td>
</tr>
<tr>
<th align="left">After: font allowed</th>
<td>

[main.py](../../main.py)

```python
csp = {
    # ...
    "style-src": "'self' https://fonts.googleapis.com",
    "font-src": "'self' https://fonts.gstatic.com",
}
```

</td>
</tr>
<tr>
<th align="left">💡 Why it works</th>
<td>

You are naming the only two outside websites your app needs, and everything else stays blocked. If your policy only has `default-src`, add both lines to it. If you use the `<meta>` tag below, make the same change there. A stricter option is to download the font and serve it from your own `static` folder, so the policy can stay at `'self'`.

</td>
</tr>
</table>

### Report violations to the system log

The `report-uri` rule tells the browser where to send a report when it blocks something. Add a route to receive the reports.

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py)

```python
# No route: blocked attacks are never recorded
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
# report any CSP violations to the system log.
@app.route("/csp_report", methods=["POST"])
@csrf.exempt
def csp_report():
    app.logger.critical(request.data.decode())
    return "done"
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

You can see what was blocked and on which page, which helps you to spot an attack or fix a mistake in your policy. The browser cannot include a CSRF token in its report, so this route needs `@csrf.exempt`. Leave that line out if you have not set up [CSRF protection](../CSRF/README.md) yet.

</td>
</tr>
</table>

### Change the policy for one page

Sometimes one page needs a different rule. For example, a [2FA](../two_factor_authentication/README.md) page shows its QR code as a `data:` image, which `"img-src": "*"` does not allow. Add the `@talisman(...)` decorator between `@app.route(...)` and the function.

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), policy loosened for the whole app

```python
csp = {
    # ...
    "img-src": "* data:",
}
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py), policy loosened for one page

```python
@app.route("/enable_2fa", methods=["GET", "POST"])
@talisman(
    content_security_policy={**csp, "img-src": "'self' data:"}
)
def enable_2fa():
    # ...
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

Every other page keeps the stricter policy. `{**csp, ...}` copies your main policy and changes only the rule you name. Without it, the page would lose all of your other rules. If you also use the `<meta>` tag below, add `data:` to its `img-src` rule too.

</td>
</tr>
</table>

### Add a matching CSP meta tag to the `layout.html` template.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta
      http-equiv="Content-Security-Policy"
      content="base-uri 'self'; default-src 'self'; style-src 'self'; script-src 'self'; img-src 'self' *; media-src 'self'; font-src 'self'; connect-src 'self'; object-src 'self'; worker-src 'self'; frame-src 'none'; form-action 'self'; manifest-src 'self'"
    />
    <meta charset="utf-8" />
  </head>
</html>
```

> [!NOTE]
> Browsers ignore `frame-ancestors` and `report-uri` in a `<meta>` tag, so those rules must be sent in the header. When a page has both a header and a `<meta>` tag, the browser obeys both, so if you loosen a rule in one, loosen it in the other too.

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: No policy sent to the browser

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
from flask_talisman import Talisman

app = Flask(__name__)

csp = {
    "default-src": "'self'",
    "base-uri": "'self'",
    "object-src": "'none'",
    "form-action": "'self'",
    "frame-ancestors": "'none'",
}

talisman = Talisman(
    app,
    content_security_policy=csp,
    frame_options="DENY",
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

With no policy, the browser runs any script that reaches the page. With this policy, it only loads content from the app's own server and refuses inline scripts, so an injected `<script>` or `onerror` does nothing. This is a shorter version of the policy shown above, because `default-src` covers scripts, styles, images and other content you do not list. Talisman sends it with every response, so no page is missed. The quotes around `'self'` are required, because without them the browser looks for a website named `self`.

</td>
</tr>
</table>

### Pattern 2: Inline styles that a strict policy blocks

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/success.html](../../templates/success.html), feedback form

```html
<input style="height:100px;vertical-align:top" type="text" name="feedback" id="feedback" placeholder="Enter your feedback here" class="input__field" required/>
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/success.html](../../templates/success.html)

```html
<input type="text" name="feedback" id="feedback" placeholder="Enter your feedback here" class="input__field input__field--feedback" required/>
```

[static/css/style.css](../../static/css/style.css)

```css
.input__field--feedback {
  height: 100px;
  vertical-align: top;
}
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

A strict policy blocks `style="..."` because the browser cannot tell your inline code from injected code. Developers are often tempted to add `'unsafe-inline'` to make the page look right again, which weakens the policy. Moving the style to the CSS file keeps both the design and the strict policy. The same idea applies to inline JavaScript.

</td>
</tr>
</table>

### Pattern 3: Script from another website

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/layout.html](../../templates/layout.html), end of the page

```html
<script src="https//getfreebootstrap.ru/bootstrap.js"></script>
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/layout.html](../../templates/layout.html)

```html
<!-- Deleted: scripts are only served from static/js/ -->
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure page trusts whatever another website chooses to send, today or in the future. Keeping scripts on your own server lets the policy stay at `'self'`. The browser will then block a line like this one if somebody adds it back by mistake.

</td>
</tr>
</table>
