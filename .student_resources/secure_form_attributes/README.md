# Form Attributes

HTML form attributes define the behaviors and properties of a form element.

## Example input form with attributes declared

```html
    <input    
        id="email" type="email" name="email" maxlength="32" required  
        class="email input_field input_field_email"  
        pattern="[a-z0-9._%+\-]+@[a-z0-9.\-]+\.[a-z]{2,}"  
        placeholder="Email address: you@address.com.au"  
    >  
```

```html
    <input 
        id="password" type="password" name="password" maxlength="16" required  
        class="password input__field input_field_password"  
        pattern="^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[!@#$%^&*_=+\-]).{8,16}$"  
        placeholder="Enter password"  
    >  
```

## Pattern Attribute

```html
    <input pattern="">
```

The pattern attribute specifies a regular expression the form control's value should match. Read more about [form patterns here](https://developer.mozilla.org/en-US/docs/Web/HTML/Attributes/pattern).

## Placeholder  Attribute

```html
    <input placeholder="">
```

Places guiding text in the input field to help the user know what data is expected. This is a feature of a User Interface called 'type hints, ' which improves the user experience when completing the form.

## Maxlength Attributes

```html
    <input maxlength="">
```

Maxlength sets the length a characters a user can input, the attribute helps secure against long strings containing scripts being entered.

## Unsecure and secure patterns

The unsecure code is copied directly from The Unsecure PWA. The secure code is one way to patch it.

### Pattern 1: Username field with no limits

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/signup.html](../../templates/signup.html), sign up form

```html
<input type="text" name="username" placeholder="Username" class="input__field">
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/signup.html](../../templates/signup.html)

```html
<input type="text" name="username" placeholder="Username" class="input__field"
    required minlength="3" maxlength="20" pattern="[A-Za-z0-9_]+"
    title="3 to 20 letters, numbers or underscores" autocomplete="username">
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure field accepts a blank name, a whole essay or a script. The secure field tells the browser what is valid, so honest mistakes are caught before the form is sent, and `title` explains the rule. These attributes help users, but they do not stop threat actors, who can edit the page or send a request without it. Always repeat the checks on the server with [defensive data handling](../defensive_data_handling/README.md).

</td>
</tr>
</table>

### Pattern 2: Password field with no rules

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/signup.html](../../templates/signup.html), sign up form

```html
<input type="password" name="password" placeholder="Password" class="input__field">
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/signup.html](../../templates/signup.html)

```html
<input type="password" name="password" placeholder="Password" class="input__field"
    required minlength="8" maxlength="20"
    pattern="(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[@$!%*?&])[^ ]+"
    title="8 to 20 characters with upper case, lower case, a number and one of @$!%*?&"
    autocomplete="new-password">
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

The unsecure field accepts `a` as a password. The secure field asks for the same rules that [data_handler.py](../defensive_data_handling/data_handler.py) checks on the server, so the front end and back end agree. `type="password"` hides the password from people nearby, so keep it. `autocomplete="new-password"` invites the browser's password manager to suggest a strong, unique password.

</td>
</tr>
</table>

### Pattern 3: Invalid input type for date of birth

<table>
<tr>
<th align="left">❌ Unsecure</th>
<td>

[templates/signup.html](../../templates/signup.html), sign up form

```html
<input type="dateOfBirth" name="dob" placeholder="Date of Birth" class="input__field">
```

</td>
</tr>
<tr>
<th align="left">✅ Secure</th>
<td>

[templates/signup.html](../../templates/signup.html)

```html
<input type="date" name="dob" class="input__field"
    required min="1900-01-01" autocomplete="bday">
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

`dateOfBirth` is not a real input type, so the browser treats the field as ordinary text and accepts anything. `type="date"` shows a date picker and always sends the date as `YYYY-MM-DD`, which is easy for the server to check. Also ask whether the app needs a date of birth at all. Data that is never collected cannot be stolen.

</td>
</tr>
</table>

### Pattern 4: Feedback field with no maximum length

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
<textarea name="feedback" id="feedback" placeholder="Enter your feedback here"
    class="input__field" rows="4" required maxlength="500"></textarea>
```

</td>
</tr>
<tr>
<th align="left">💡 Why it is better</th>
<td>

`required` is already used here, but the length is unlimited. `maxlength` stops users from pasting in huge amounts of text, and a `<textarea>` is the correct element for longer writing. A short limit does not stop [XSS](../XSS/README.md), because a harmful script can be very short.

</td>
</tr>
</table>
