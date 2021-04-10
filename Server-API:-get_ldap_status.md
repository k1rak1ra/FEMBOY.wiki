# Properties
* **verify_session**: true
* **admin**: true
* **verify_feature_level**: true

# Inputs
None

# Outputs
**data**: JSON object
* **set_up**: boolean (1 if LDAP is connected to server, 0 if LDAP is not configured)

# Errors
**Error 1**: LDAP connection failed


In this case, **data** becomes a string that contains the error information