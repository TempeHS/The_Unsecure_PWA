# Unencrypted Communication

Unencrypted data is unprotected information that is easily readable. Unencrypted data is a high security risk because it can be intercepted during transmission. Secure Sockets Layer (SSL) and its more modern and secure replacement, Transport Layer Security (TLS) is the protocol for encrypting HTTP traffic.

> [!NOTE]
> Modern SSL/TLS certificates use the TLS protocol, but SSL remains a popular acronym amongst security experts.

## How to penetrate test for this vulnerability

- Manually navigate to [https://{domainname}.com](https://127.0.0.1:5000) and inspect the certificate if any.
- Manually navigate to [http://{domainname}.com](http://127.0.0.1:5000) you should be redirected to [https://{domainname}.com](https://127.0.0.1:5000).
- Inspect network traffic using [Wireshark](https://www.wireshark.org/) or similar.

## How to countermeasure this vulnerability

- Implement HTTPS with a signed certificate from a Certificate Authority (CA).
- Configure the web server to redirect HTTP to HTTPS, and send the HSTS header so browsers always use HTTPS.

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: App served over plain HTTP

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
app.run(
    host="127.0.0.1",
    port=5000,
    ssl_context=("cert.pem", "key.pem"),
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure app sends usernames and passwords as readable text, so anyone on the same network can capture them with a tool like Wireshark. With a certificate, all traffic is encrypted and any change made to it on the way is detected. A self-signed certificate is fine for testing. A live site needs a CA-signed certificate, so browsers can also confirm they are talking to the real server, and a production web server in place of `app.run()`.

</td>
</tr>
</table>

### Pattern 2: Browser never told to insist on HTTPS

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

talisman = Talisman(
    app,
    force_https=True,
    strict_transport_security=True,
    strict_transport_security_max_age=31536000,
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

Offering HTTPS is not enough if a user can still be tricked into using `http://`. `force_https` redirects HTTP requests to HTTPS when debug mode is off. `strict_transport_security` sends a header (HSTS) that tells the browser to use only HTTPS for this site for the next year, so a threat actor on the network cannot downgrade the connection. Browsers only obey it when it arrives over HTTPS with a trusted certificate, so it works on a live domain but not on `127.0.0.1`. Talisman also sends a basic [Content Security Policy](../content_security_policy/README.md). If you already use Talisman for your own policy, add these settings to your existing code, as you only need one `Talisman(...)` in your app.

</td>
</tr>
</table>

> [!IMPORTANT]
> When debug mode is off, Talisman redirects every request to HTTPS, so your pages will not load until TLS and a domain have been configured. While you are testing over HTTP, set `force_https=False` and `session_cookie_secure=False` in `Talisman(...)`, then change both to `True` once TLS and a domain have been configured.

## Important links

- [Let’s Encrypt](https://letsencrypt.org/docs/) is a free, automated, and open certificate authority (CA).
- Follow this tutorial to implement a [Flask Self-Signed TLS Certificate](https://yuxingonwork.medium.com/understand-https-with-a-python-flask-example-self-signed-certificate-ec2cd2e41567).
- [Cloudflare](https://www.cloudflare.com/en-gb/) offers cheap domain names, easy TLS/SSL certification security tools to enforce HTTPS transfer.
