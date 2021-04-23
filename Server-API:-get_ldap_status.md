# Properties
* **verify_session**: true
* **admin**: true
* **verify_feature_level**: true

# Inputs
None

# Outputs
**data**: JSON object
* **set_up**: boolean (1 if LDAP is connected to server, 0 if LDAP is not configured)
* **ldap_tls**: boolean (returns only if LDAP is configured and connection is successful)
* **ldap_bind_user**: String (returns only if LDAP is configured and connection is successful)
* **ldap_bind_password**: String (returns only if LDAP is configured and connection is successful)
* **ldap_user_dn**: String (returns only if LDAP is configured and connection is successful)
* **ldap_user_filter**: String (returns only if LDAP is configured and connection is successful)
* **ldap_user_uid_attribute**: String (returns only if LDAP is configured and connection is successful)
* **ldap_group_dn**: String (returns only if LDAP is configured and connection is successful)
* **ldap_group_filter**: String (returns only if LDAP is configured and connection is successful)
* **ldap_group_name_attribute**: String (returns only if LDAP is configured and connection is successful)
* **ldap_admin_group_name**: String (returns only if LDAP is configured and connection is successful)
* **ldap_server**: String (returns only if LDAP is configured and connection is successful)

# Errors
**Error 1**: LDAP connection failed


In this case, **data** becomes a string that contains the error information