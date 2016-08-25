Resource URI:

```
POST /api/v1/users
```

### Request parameters

`username`: New user's username, **required parameter**

* String that contains only characters `a-z`, `0-9`, `-`, `_`, `'` or `.`. Max length is `23`.

`password`: New user's password, **required parameter**

* String that contains only ASCII characters. Min length is `8`.

`email`: New user's e-mail address, **required parameter**

* String, valid e-mail address representation.

`firstName`: New user's first name

* String

`lastName`: New user's last name

* String

### Possible responses

Status **`200`** - sent after successful registration

* response body

```javascript
{
  status: true,
  user: Object // User data type
}
```

***

Status **`400`** - occurs when input parameters are incorrect

* response body:
```javascript
{
  error: String // error message
}
```

***

Status **`409`** - occurs if `username` or `email` are already taken by other users

* response body 
```javascript
{
  error: String // error message
}
```
Where `error` can be `'User with this username is already registered'` or `'User with this email is already registered'`

***

Status **`401`** - occurs if db has threw an exception during the registration but previuos checks returned `true`

* response body 
```javascript
{
  error: 'User already exists'
}
```