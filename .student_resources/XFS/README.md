# Cross Frame Scripting

Cross-frame scripting (XFS) is an attack that combines malicious JavaScript with an iframe that loads a legitimate page in an effort to steal data from an unsuspecting user. This attack is usually only successful when combined with social engineering. An example would consist of an attacker convincing the user to navigate to a web page the attacker controls. The attacker’s page then loads malicious JavaScript and an HTML iframe pointing to a legitimate site. Once the user enters credentials into the legitimate site within the iframe, the malicious JavaScript steals the keystrokes.

## How to penetrate test for this vulnerability

1. Create a simple webpage that loads the source website in an `<iframe>`. [index.html](index.html) demonstrates how easy it is to spoof a website, in this case, the Unsecure PWA.
2. If the page loads, then it is likely this vulnerability can be exploited.
3. Write a script to read the form data in the iframe and post it to a threat actor every 10 seconds.

```html
<script>
    setTimeout(intercept, 10000);
    function intercept() {
        let iframe = document.getElementById("myFrame");
        let theirUsername = iframe.contentWindow.document.getElementById('username').value;
        console.log(theirUsername);
        setTimeout(intercept, 10000);
    }
</script> 
```

> [!NOTE]
> Modern browsers stop a page from reading an iframe that comes from a different website, so this script logs an error when it is tested against the Unsecure PWA. The threat actor needs to get around that protection, for example by using a proxy as described below, or trick the user into clicking on the hidden page.

This attack is particularly effective on mobile devices, as the browser hides most of the URL, and the spoofing page only requires some HTML and some inline JS. That is why XFS, coupled with SMS phishing, are some of the most successful.

### As a more sophisticated attack, the threat actors would

1. Serve both sites through a proxy circumventing any CORS [Content Security Policy (CSP)](../content_security_policy/README.md).
2. Have a back-to-base script that intercepts and transmits input data (username, password, credit card, etc) without the user knowing.
3. Have a threat actor listening for inputs and interacting/handling the victim, which is how [2FA](../two_factor_authentication/README.md) is often bypassed.

## How to countermeasure this vulnerability

1. End user education.
2. Monitor server [logs](../defensive_data_handling/README.md#logging) for unusually repetitive GET calls.
3. Implement a [Content Security Policy (CSP)](../content_security_policy/README.md) with `frame-ancestors 'none'`, so other websites cannot load your app in an `<iframe>`.

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: Any website can load the app in a frame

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

The unsecure app sends no framing rules, so [index.html](index.html) can display the real login page inside a page the threat actor controls. `frame-ancestors 'none'` tells the browser to refuse to show this app in any frame, and `frame_options="DENY"` sends the `X-Frame-Options` header, which does the same job in older browsers. Talisman adds both headers to every response, so no page is missed. This rule must be sent as a header, as browsers ignore `frame-ancestors` in a `<meta>` tag. If you already use Talisman to send a [Content Security Policy](../content_security_policy/README.md), add `frame-ancestors` and `frame_options` to your existing code, as you only need one `Talisman(...)` in your app.

</td>
</tr>
</table>

> [!IMPORTANT]
> When debug mode is off, Talisman redirects every request to HTTPS, so your pages will not load until [TLS](../SSL_TLS_Encryption/README.md) and a domain have been configured. While you are testing over HTTP, add `force_https=False` and `session_cookie_secure=False` to `Talisman(...)`, then remove them once TLS and a domain have been configured.
