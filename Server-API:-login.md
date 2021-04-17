# Properties
* **verify_session**: false
* **admin**: false
* **verify_feature_level**: false

# Inputs
**user**: string (Username of user to log in as)


**password**: string (Password of user to log in as)

# Outputs
**data**: JSON object
* **session**: string (Token for this session)
* **uid**: string (UID of the user)
* **admin**: boolean (1 if user is admin, 0 if false)

# Errors
**Error 1**: Username or password is incorrect


**Error 2**: Feature level mismatch