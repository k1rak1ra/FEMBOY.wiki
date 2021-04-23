# Properties
* **verify_session**: true
* **admin**: true
* **verify_feature_level**: true

# Inputs
None

# Outputs
**data**: JSON object
* **set_up**: boolean (1 if LDAP is connected to server, 0 if LDAP is not configured)
* **ldap_tls**: boolean
* **ldap_bind_user**: String
* **ldap_bind_password**: String
* **ldap_user_dn**: String
* **ldap_user_filter**: String
* **ldap_user_uid_attribute**: String
* **ldap_group_dn**: String
* **ldap_group_filter**: String
* **ldap_group_name_attribute**: String
* **ldap_admin_group_name**: String

# Errors
**Error 1**: LDAP connection failed


In this case, **data** becomes a string that contains the error information