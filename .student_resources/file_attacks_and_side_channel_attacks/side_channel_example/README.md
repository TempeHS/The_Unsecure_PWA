# Time based information leak

This example side channel exploits a time-based information leak vulnerability. The exploit can enumerate if a username is valid by analysing the different response times for a valid versus invalid username. The threat actor would use datasets from data breaches, with the now verified usernames, to perform a more targeted dictionary attack informed by the corresponding known previous passwords.

> [!Note]
> Students are not expected to be able to duplicate this application or understand the complex Python implementation. This example is to model how information can leak and then be exploited only.

## Requirements

```bash
pip install requests
pip install matplotlib
pip install rich
```

## Demonstration

### Step 1: Setup

The app needs to be running on port 5000 and the list of usernames to test are in [users.txt](users.txt).

### Step 2: Analysis of time differences between valid and invalid usernames

Now you need to analyse whether there is a time based leak of information on the login algorithm. This is done by comparing the average login time of 20 attempts for a known username (admin) versus the average login time of 20 attempts for a random string username:

```python
python TimeBasedLoginAnalysis.py -u admin -S
```

![An example graph output of the time analysis](README_Resources/graph.png)

### Step 3: Enumerate usernames based on response times

Now that we know that there is a time based leak of information, we can enumerate each user in a list [users.txt](users.txt) by comparing the average login time of 100 attempts for each username with the average login time of 100 attempts of a known username (admin):

```python
python TimeBasedLoginUserEnum.py -u admin -t 32 -s 100 -f users.txt
```

![An example username validation](README_Resources/example.png)

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it. A `# ...` comment marks lines that have been left out.

### Pattern 1 (extension): Unknown usernames answered faster

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[user_management.py](../../../user_management.py), `retrieveUsers()`

```python
cur.execute(f"SELECT * FROM users WHERE username = '{username}'")
if cur.fetchone() == None:
    con.close()
    return False
else:
    cur.execute(f"SELECT * FROM users WHERE password = '{password}'")
    # ...
    time.sleep(random.randint(80, 90) / 1000)
    if cur.fetchone() == None:
        con.close()
        return False
    else:
        con.close()
        return True
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[user_management.py](../../../user_management.py)

```python
import bcrypt

# Used when the username does not exist
DUMMY_HASH = bcrypt.hashpw(b"not a real user", bcrypt.gensalt())


def retrieveUsers(username, password):
    con = sql.connect("database_files/database.db")
    cur = con.cursor()
    cur.execute(
        "SELECT password FROM users WHERE username = ?",
        (username,),
    )
    row = cur.fetchone()
    con.close()
    stored = row[0].encode() if row else DUMMY_HASH
    password_ok = bcrypt.checkpw(password.encode(), stored)
    return row is not None and password_ok
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure code replies immediately if the username is wrong, but takes at least 80 milliseconds longer if it is right. That difference is the leak. The secure code does the same slow step, one bcrypt check, whether or not the user exists, so the response time no longer gives away the answer. The random `sleep` does not hide anything: it only runs for real usernames, and random delays disappear when an attacker averages many attempts. The visitor count is left out here because it should also not run only for real usernames.

</td>
</tr>
</table>

### Pattern 2: Unlimited timing measurements

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[main.py](../../../main.py), `home()`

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

[main.py](../../../main.py)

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

The scripts above need 20 to 100 login attempts per username to find a reliable average. The unsecure app allows this, while the secure version blocks the sixth attempt in a minute. This is a second layer of defence. It slows the attack down, but making the response times equal is what removes the leak.

</td>
</tr>
</table>
