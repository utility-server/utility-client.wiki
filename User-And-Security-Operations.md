### Activate Account
```bash
$ utility-client -activateAccount
```
Activates a user account using their registered email.

### Login
```bash
$ utility-client -login
```
Prompts user login with credential validation.

### Logout
```bash
$ utility-client -logout
```
Ends the current session.

### Reset Password
```bash
$ utility-client -resetPassword
```
Initiates password reset by sending email.

### Push Access Key / Secret Key
```bash
$ utility-client -pushAccessKey
$ utility-client -pushSecretKey
```
Pushes a new access or secret key for secured requests.

### Rotate Access Key / Secret Key
```bash
$ utility-client -rotateAccessKey
$ utility-client -rotateSecretKey
```
Replaces current keys with new ones.

### Whitelist IPs
```bash
$ utility-client -whitelistIPs <IPV4 IPV6 ...>
```
Adds IPs to the whitelist for client access.
