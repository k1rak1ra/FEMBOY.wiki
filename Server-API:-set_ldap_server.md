# Properties
* **verify_session**: true
* **admin**: true
* **verify_feature_level**: true

# Inputs
**ldap_server**: string (LDAP server to connect to)


**ldap_tls**: boolean (1 for TLS enabled, 0 for disabled)


**ldap_bind_user**: string (If LDAP server needs sign-in for access, this will be the user used)


**ldap_bind_password**: string (If LDAP server needs sign-in for access, this password will be used with the user above)

# Outputs
None

# Errors
**Error 1**: LDAP connection failed


In this case, **data** becomes a string that contains the error information