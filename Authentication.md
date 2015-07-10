# **[Authentication](https://github.com/RaniSputnik/Flox-GML/wiki)** #

Flox always keeps track of the current player, there will always be a current player. When the game starts the last player on the current device is loaded, if there was no last player then a new guest is logged in. Although Flox provides a logout function, it simply logs out the current player and logs in a new guest right away.

What follows are the functions that you can use in the GameMaker SDK, for more information about Authentication in Flox, check out the [official Flox documentation](https://www.flox.cc/docs/players).

### **Current Player** ###

```
flox_player_get() Entity
```

Gets the player who is currently logged in.

***

### **Login Key** ###

```
flox_player_login_key(String key,
    Script(Entity player) onComplete,
    Script(String error, Real httpStatus) onError)
```

Log in a player with just a single 'key' string. The typical use-case of this authentication is to combine Flox with other APIs that have their own user database (e.g. Mochi, Kongregate, GameCenter, etc).

**Parameters:**

* **key** The key to login with, use a key the player can not control.
* **onComplete** The script to call when the player is logged in successfully.
* **onError** The script to call when the login fails.

***

### **Login Email** ###

```
flox_player_login_email(String email,
    Script(Entity player) onComplete,
    Script(String error, Real httpStatus, Boolean confirmationMailSent) onError)
```

Log in a player with his e-mail address.

* If this is the first time this e-mail address is used, the current guest player will be converted into a player with auth-type fx_email.
* When the player tries to log in with the same address on another device, he will get an e-mail with a confirmation link, and the login will fail until the player clicks on that link.

In case of an error, the HTTP status tells you if a confirmation mail was sent: "http_status_forbidden" means that the mail was sent; "http_status_too_many_requests" means that a mail has already been sent within the last 15 minutes.

**Parameters:**

* **email** The e-mail address of the player trying to log in.
* **onComplete** The script to call when the player is logged in successfully.
* **onError** The script to call when the login fails.

***

### **Login Email Password** ###

```
flox_player_login_email_password(String email, String password, Boolean loginOnly,
    Script(Entity player) onComplete,
    Script(String error, Real httpStatus, Boolean confirmationMailSent) onError)
```

Log in a player with his e-mail address and a password. Depending on the 'loginOnly' parameter, this method can also be used to sign up a previously unknown player. Once an e-mail address is confirmed, a login will only work with the correct password.

* If the e-mail + password combination is correct, the player will be logged in — regardless of the 'loginOnly' setting.
* If 'loginOnly = true' and the mail address is unknown or the password is wrong, the method will yield an error with http_status_forbidden.
* If 'loginOnly = false' and the mail address is used for the first time, the player receives a confirmation mail and the method yields an error with http_status_unauthorized.
* If 'loginOnly = false' and the mail address was not yet confirmed, or if the mail address was already registered with a different password, the method will yield an error with http_status_forbidden.

If the player forgets the password, you can let him acquire a new one with the 'resetEmailPassword' method.

**Parameters:**

* **email** The e-mail address of the player trying to log in or sign up.
* **password** The password of the player trying to log in or sign up.
* **loginOnly** If true, the email/password combination must already exist. If false, an e-mail address that was used for the first time will trigger a confirmation e-mail.
* **onComplete** The script to call when then login is completed.
* **onError** The script to call if the login failed for any reason.

***

### **Reset Email Password** ###

```
flox_player_reset_email_password(String email, 
        Script() onComplete,
        Script(String error, Real httpStatus) onError)
```

Causes the server to send a password-reset e-mail to the player's e-mail address. If that address is unknown to the server, it will yield an error with http_status_not_found.

**Parameters:**

* **email** The email to reset.
* **onComplete** The script to call when the reset completes.
* **onError** The script to call when the reset fails.

***

### **Logout** ###

```
flox_player_logout()
```

Logs out the current player and logs in a new guest player.