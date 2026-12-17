# SQL Injection

A SQL injection attack consists of inserting or "injecting" SQL code via the input data from the client to the application. A successful SQL injection exploit can read sensitive data from the database and modify database data (Insert/Update/Delete). SQL injection attacks are a type of injection attack in which SQL commands are injected into data-plane input to affect the execution of predefined SQL commands.

[W3Schools has a range of SQL Injection examples with explanations](https://www.w3schools.com/sql/sql_injection.asp)

## How to penetrate test for this vulnerability

1. In any form, try known SQL injections.

   - `105 OR 1=1`
   - `" OR ""="`
   - `105; DROP TABLE users`

```SQL
--You need to force:
SELECT * FROM users WHERE username = '{user entered username}' AND password = '{user entered password}';
--To always evaluate as True:
SELECT * FROM users WHERE username = '105' OR 1=1 AND password = '105' OR 1=1;
```

2. Runtime errors are a sign that the vulnerability can be exploited.
3. You may need to try different combinations of `'` and `"` within the SQL injection to ensure the backend SQL query constructs are syntactically correct.

## How to countermeasure this vulnerability

- Regular [code reviews](../security_testing_approaches/README.md#code-review)
- Keep the backend language, database and libraries up to date. Updates fix known vulnerabilities, but they cannot fix unsafe queries in your own code.
- Implement an [API](../flask_safe_API/README.md) with built-in security as the interface to the SQL database
- Implement [Defensive data handling](../defensive_data_handling/README.md).
- Require authentication before accepting any form of input
- Never construct queries with concatenating and binary comparison, i.e. `cur.execute(f"SELECT * FROM users WHERE username == '{username}' AND password == '{password}'")`.
- Use query parameters, i.e. `cur.execute('SELECT * FROM users WHERE username == ? AND password == ?', (username, password))`.

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: Login query built with an f-string

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[user_management.py](../../user_management.py), `retrieveUsers()`

```python
cur.execute(f"SELECT * FROM users WHERE username = '{username}'")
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
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The f-string pastes the user's input into the SQL, so the username `' OR '1'='1` changes the query to one that matches every user. With a `?` placeholder, the SQL and the data are sent to the database separately. The input is only ever treated as a value, so the same attack just searches for a user with that strange name. Selecting only the column that is needed also limits what can leak.

</td>
</tr>
</table>

### Pattern 2: Feedback saved with an f-string

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[user_management.py](../../user_management.py), `insertFeedback()`

```python
cur.execute(f"INSERT INTO feedback (feedback) VALUES ('{feedback}')")
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[user_management.py](../../user_management.py)

```python
cur.execute(
    "INSERT INTO feedback (feedback) VALUES (?)",
    (feedback,),
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

In the unsecure version, the feedback `x'), ((SELECT password FROM users LIMIT 1)) --` saves a real password as public feedback. Even honest feedback such as `It's great` crashes the app, because the apostrophe ends the SQL string early. The placeholder fixes both problems. `insertUser()` in the same file already uses this secure pattern, so compare the two functions.

</td>
</tr>
</table>
