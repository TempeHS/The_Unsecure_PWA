# API

API is the acronym for application programming interface — a software intermediary that allows two applications to talk to each other. APIs are an accessible way to extract and share data within and across organizations.

> [!NOTE]
> The [W3C defines API's as best practice](https://www.w3.org/TR/dwbp/#accessAPIs) in making data available.

This safe API example is a incomplete implementation for a random movie generator. The API will randomly select a film for its database and return it as JSON. An API argument call can return whether the movie was liked or disliked by users to create a voting system. A new movie can also be added to the database through the POST method with a JSON file to the API.

| API Call                                                                 | Result                                                                                                                                                             |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [http://127.0.0.1:3000/](http://127.0.0.1:3000/)                         | A random movie is selected from the database and returned to the user as a JSON file with a response code 200.                                                     |
| [http://127.0.0.1:3000/?dislike=123](http://127.0.0.1:3000/?dislike=123) | A database entry is created recording a dislike for film_id "123" if the id exists and a response code 200 returned to the user.                                   |
| [http://127.0.0.1:3000/?like=456](http://127.0.0.1:3000/?like=456)       | A database entry is created recording a like for film_id "456" if the id exists and a response code 200 returned to the user.                                      |
| [http://127.0.0.1:3000/add_film](http://127.0.0.1:3000/add_film)         | If the submitted JSON is correctly constructed and validated, then a film entry will be added to the films database, and a response code 201 returned to the user. |

Because this API is intended to be a public access and it will be accessed by other websites the API needs to allow cross origins, to do this install and configure the [Flask CORS](https://pypi.org/project/Flask-Cors/) library as per the documentation. The library also allows you to limited CORS to specific domains if your API is not intended as a public access API.

```bash
    pip install flask_cors
```

Allowing open cross origin introduces vulnerabilities of DoS and excessive demand affecting availability and response times. As a countermeasure the API needs rate limiting, to do this install and configure [Flask Limiter](https://flask-limiter.readthedocs.io/en/stable/) library as per the documentation.

```bash
    pip install Flask-Limiter
```

> [!IMPORTANT]
> This example API is assumed to be in a development environment. A safe and secure public API would have the following additional features:
>
> - Authentication and authorisation, for example, [Authentication with Flask](https://www.youtube.com/watch?v=71EU8gnZqZQ).
> - HTTPS encryption.
> - A [Content Security Policy (CSP)](../content_security_policy/README.md) that enforces HTTPS for all communication
> - Detailed [logging](../defensive_data_handling/README.md#logging) of all HEAD, POST, and GET requests for security analysis.
> - Detailed and explicit [defensive data handling](../defensive_data_handling) practices.

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it. A `# ...` comment marks lines that have been left out.

### Pattern 1: Every website allowed to read responses

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), app setup

```python
CORS(app)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
CORS(
    app,
    origins=["https://www.example.com"],
    methods=["GET", "POST"],
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

`CORS(app)` lets scripts on any website read this app's responses. That suits a public API, like the film example, but not an app with a login. The secure version names the only website that needs access. If no other website needs it, delete the `CORS` line, because browsers block cross-origin reading by default. CORS only controls browsers, so an API still needs authentication.

</td>
</tr>
</table>

### Pattern 2: Routes that accept every method

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `addFeedback()`

```python
@app.route("/success.html", methods=["POST", "GET", "PUT", "PATCH", "DELETE"])
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[main.py](../../main.py)

```python
@app.route("/success.html", methods=["GET", "POST"])
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure route accepts PUT, PATCH and DELETE, although the app has no code for them and treats them like a GET. The secure route accepts only what it uses, and Flask answers everything else with `405 Method Not Allowed`. Fewer ways in means fewer ways to attack, and fewer cases to test.

</td>
</tr>
</table>

### Pattern 3: No authentication or rate limit

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../main.py), `addFeedback()`

```python
@app.route("/success.html", methods=["POST", "GET", "PUT", "PATCH", "DELETE"])
def addFeedback():
    # ...
    if request.method == "POST":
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
from flask import abort, session
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

limiter = Limiter(
    get_remote_address, app=app, storage_uri="memory://"
)


@app.route("/success.html", methods=["GET", "POST"])
@limiter.limit("10 per minute", methods=["POST"])
def addFeedback():
    if "username" not in session:
        abort(401)
    if request.method == "POST":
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

Anyone, or any script, can fill the unsecure database with feedback without logging in. The secure version asks three questions before saving anything: is this client sending too many requests (`429`), is the user logged in (`401`), and is the data valid (`400`)? Clear status codes also tell honest users of the API what went wrong. The session is created at login, as shown in [Broken Authentication and Session Management](../broken_authentication_and_session_management/README.md).

</td>
</tr>
</table>

## Helpful Links

- [Flask PWA API Extension Task](https://github.com/TempeHS/Flask_PWA_API_Extension_Task_Template) is a detailed tutorial on how to incrementally build and test a Flask API.
- [Open Movie Database](https://www.omdbapi.com/) an example API interface.
- [Create a Python Flask API in 12 minutes](https://www.youtube.com/watch?v=zsYIw6RXjfM) a basic video tutorial.
- [Thunder Client](https://marketplace.visualstudio.com/items?itemName=rangav.vscode-thunder-client), a VSCode extension to test your API.
- The [index.html](index.html) file serves as both a front-end javascript code sample for making API requests but also a simple API testing tool. The webpage allows you to test a POST, GET or HEAD request to your API and confirm the response.
- [Thunder Client](https://www.thunderclient.com/) is a VS Code extension provides full API testing functionality.
- [Postman](https://www.postman.com/), a alternative local app to test your API.
