# Invalid Forwards and Redirects

Invalid (or unvalidated) forwards and redirects are a form of user-controlled input in which a web application accepts untrusted input that could cause the web application to redirect. Because the domain name in the modified link is identical to the trusted domain name, phishing attempts may appear more trustworthy.

This vulnerability is often combined with a CSRF, man in the middle or website spoofing as a more complex threat vector.

```text
https://www.trustedwebsite.com/examples/example.html?url=http://www.malicious.com
```

| Protocol | subdomain | domain             | path     | endpoint     | parameters                   |
| -------- | --------- | ------------------ | -------- | ------------ | ---------------------------- |
| https    | www       | trustedwebsite.com | examples | example.html | url=http://www.malicious.com |

## How to penetrate test for this vulnerability

1. Look for forms collecting URLs that are rendered on the front end. Enter a malicious URL and see if it validates and renders.
2. Look for frontend URL, path, or endpoint parameter passing, construct a URL to an untrusted domain, and test whether the site redirects. `https://127.0.0.1:5000?url=http://www.malicious.com`

## How to countermeasure this vulnerability

1. Code review
2. Explicitly declare the protocol, subdomain and domain as a minimum in the backend code and do not allow URLS to be manipulated by input.
3. Validate inputs, if a form requires URL's use regular expressions to explicitly define the URL specifications (HTTPS, subdomains, domains, paths and endpoints were possible) and exclusions ( >, <, ?, etc). This is particularly important if the input will be rendered on the front end or processed in the backend.
4. Update backend languages (early versions of asp.net are vulnerable)

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: Redirecting to any URL

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `home()`, `signup()` and `addFeedback()`

```python
if request.method == "GET" and request.args.get("url"):
    url = request.args.get("url", "")
    return redirect(url, code=302)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
from flask import abort

ALLOWED_PAGES = {"/", "/signup.html", "/success.html"}

if request.method == "GET" and request.args.get("url"):
    url = request.args.get("url", "")
    if url not in ALLOWED_PAGES:
        abort(400)
    return redirect(url, code=302)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure app sends users wherever the link says, so `http://127.0.0.1:5000/?url=http://www.malicious.com` starts at a site they trust and ends at one they should not. The secure version compares the whole value with a short list of known pages and rejects everything else. An exact match is safer than checking that the URL starts with `/`, because `//www.malicious.com` also starts with `/` and leads to another website.

</td>
</tr>
</table>

### Pattern 2: Menu links that depend on the redirect

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/layout.html](../../templates/layout.html), navigation menu

```html
<li><a href="?url=/">Home</a></li>
<li><a href="?url=/signup.html">Signup</a></li>
{% if state %}
    <li><a href="?url=/success.html">Success</a></li>
    <li><a href="?url=/">Logout</a></li>
{% endif %}
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/layout.html](../../templates/layout.html)

```html
<li><a href="/">Home</a></li>
<li><a href="/signup.html">Signup</a></li>
{% if state %}
    <li><a href="/success.html">Success</a></li>
    <li><a href="/">Logout</a></li>
{% endif %}
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

This is the best fix, because ordinary links do the same job with no redirect at all. Once the menu uses them, the `url` code can be deleted from all three routes in `main.py`, and code that does not exist cannot be attacked. The Logout link still needs to [end the session](../broken_authentication_and_session_management/README.md).

</td>
</tr>
</table>
