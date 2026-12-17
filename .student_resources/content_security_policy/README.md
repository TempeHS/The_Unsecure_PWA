# Content Security Policy

Content Security Policy (CSP) can significantly reduce the risk and impact of cross-site scripting attacks in modern browsers. A CSP has been a W3C recommendation since 2016 and is now the industry standard in securing web applications.

More information on CSP: [w3c documentation](http://www.w3.org/TR/CSP2/)

## To add a Content Security Policy header to your Flask application

### Design your policy

Students can either follow the CSP documentation to design their policy or they can use a [CSP generator](https://www.validbot.com/tools/csp-wizard.php).

### Installation

Install the extension using pip. [Pypi Link](https://pypi.python.org/pypi/flask-csp)

```bash
$ pip install flask-csp
```

## Usage

Add the csp_header(...) decorator after the app.route(...) decorator to create a csp header on each route. The decorator can either be passed no value (Add default policies) or custom values by a dict (Add custom policies).

### Add default header

```python
    @app.route('/', methods=['POST', 'GET'])
    @app.route('/index.html', methods=['GET'])
    @csp_header({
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
    })
    def index():
        #index implementation

# report any CSP violations to the system log.
@app.route("/csp_report", methods=["POST"])
@csrf.exempt
def csp_report():
    app.logger.critical(request.data.decode())
    return "done"
```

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

> [!Note]
> Browsers ignore `frame-ancestors` and `report-uri` in a `<meta>` tag, so those rules must be sent in the header.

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
app = Flask(__name__)


@app.after_request
def add_csp(response):
    response.headers["Content-Security-Policy"] = (
        "default-src 'self'; "
        "base-uri 'self'; "
        "object-src 'none'; "
        "form-action 'self'; "
        "frame-ancestors 'none'"
    )
    return response
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

With no policy, the browser runs any script that reaches the page. With this policy, it only loads content from the app's own server and refuses inline scripts, so an injected `<script>` or `onerror` does nothing. The decorator shown above protects one route at a time, while `after_request` covers every response. Use one approach or the other. The quotes around `'self'` are required, because without them the browser looks for a website named `self`.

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
