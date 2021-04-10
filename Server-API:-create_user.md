# Properties
* **verify_session**: true
* **admin**: true
* **verify_feature_level**: true

# Inputs
**name**: string (Name of user to be created - must be unique)

**password**: string (Password for user to be created)


**admin**: boolean (1 if user will be admin, 0 if not)

# Outputs
**data**: int (User ID of newly created user)

# Errors
**Error 1**: User's name was not unique