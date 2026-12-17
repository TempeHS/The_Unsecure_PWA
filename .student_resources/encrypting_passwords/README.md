# Encrypting & Decrypting Passwords for Safer Storage

__Encryption__: Encryption is the process of encoding plain text or any information so that only authorized people can read it with a corresponding key, protecting confidential data from unauthorized persons.
__Hashing__: Hashing converts any amount of data into a fixed-length hash that cannot be reversed. It is widely used in cryptography. The hash allows us to validate if the input has changed even slightly; if it has, the resulting hash will be different.
__Salting__: In cryptography, a salt is random data used as an additional input to a one-way function that hashes data, such as a password. Salts are used to keep passwords safe while they are being stored.

| Same password | + | Different salt | Same hashing function | = | Different 64 character output |
| --- | --- | --- | --- | --- | --- |
| "gwW$3zHw" | + | 12gT3 | SHA256 Hash | = | "12d6a36ff1ffba1d24fd3ac0d270315bef3c3de4f6765b8788301f9fd57c084e" |
| "gwW$3zHw" | + | 97xH7 | SHA256 Hash | = | "3820b409b311a3534dcc30bbaa11f0ff5ce064fb476647ede393c8d94937ae15" |

In this article, we will learn the Salted Password Hashing technique. This technique involves converting an algorithm to map data of any size to a fixed length.

## Byte String Explained

To store anything in a computer, you must first encode it, i.e. convert it to bytes. For example:

- If you want to store music, you must first encode it using MP3, WAV, etc.
- If you want to store a picture, you must first encode it using PNG, JPEG, etc.
- If you want to store text, you must first encode it using ASCII, UTF-8, etc.

In Python, a byte string is just that: a sequence of bytes. It isn't human-readable. Under the hood, everything must be converted to a byte string before it can be stored in a computer.

On the other hand, a character string, often just called a "string," is a sequence of characters that is human-readable. A character string can't be directly stored in a computer; it has to be encoded first (converted into a byte string). Multiple encodings, such as ASCII and UTF-8, allow a character string to be converted into a byte string.

Encoding and decoding are inverse operations. Everything must be encoded before it can be written to disk, and it must be decoded before it can be read by a human.

In Python, a byte string is represented by a b, followed by the byte string's ASCII representation.

A byte string can be decoded back into a character string if you know the encoding that was used to encode it.

__Example of a string:__

```python
my_string = "This string, will be stored as a string"
```

bytes = b'...' literals = a sequence of bytes. A “byte” is the smallest integer type addressable on a computer, which is nearly universally an octet or 8-bit unit, thus allowing numbers between 0 and 255.

__Example of a byte string:__

```python
my_byte_string = b"This is a byte string It will be stored as a sequence of bytes"
```

## Hashing Passwords

### Why do we need to Hash a Password?

Hashing is used mainly to protect a password from hackers. Suppose a website is hacked, and cybercriminals don’t get access to your password. Instead, they get access to the “hash” created by the method of hashing.

### Why do we use salt in hashing?

Historically, only the password’s cryptographic hash function was maintained on a system, but over time, additional precautions were developed to prevent the identification of duplicate or common passwords. One such prevention is salting.

### What is BCrypt?

BCrypt is a password hashing algorithm, and `bcrypt` is the Python library that implements it. It adds a salt to each password and is deliberately slow, so guessing passwords takes a long time. The work factor can be increased as computers become faster.

All the necessary code snippets for this task are found in [example.py](example.py).

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: Password saved as plain text

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[user_management.py](../../user_management.py), `insertUser()`

```python
cur.execute(
    "INSERT INTO users (username,password,dateOfBirth) VALUES (?,?,?)",
    (username, password, DoB),
)
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[user_management.py](../../user_management.py)

```python
import bcrypt

hashed = bcrypt.hashpw(password.encode(), bcrypt.gensalt())
cur.execute(
    "INSERT INTO users (username,password,dateOfBirth) VALUES (?,?,?)",
    (username, hashed.decode(), DoB),
)
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

Anyone who sees the unsecure database can read every password and try it on the user's other accounts. A hash cannot be reversed, and bcrypt is deliberately slow, so guessing takes far longer. `gensalt()` creates a new random salt for each user, so two people with the same password have different hashes. The fixed salt in [example.py](example.py) is only there to make the demonstration repeatable, so do not copy it into an app.

</td>
</tr>
</table>

### Pattern 2: Password compared as plain text

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[user_management.py](../../user_management.py), `retrieveUsers()`

```python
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
stored = cur.fetchone()[0]
password_ok = bcrypt.checkpw(password.encode(), stored.encode())
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

You cannot search for a salted hash with SQL, because the same password gives a different hash for every user. `checkpw` reads the salt from the stored hash, hashes the password that was entered, and compares the results safely. This code runs after the app has checked that the username exists. Accounts created before this change still hold plain text passwords, so delete them and sign up again.

</td>
</tr>
</table>
