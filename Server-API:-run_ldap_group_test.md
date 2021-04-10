# Properties
* **verify_session**: true
* **admin**: true
* **verify_feature_level**: true

# Inputs
**user**: string (User to query)

# Outputs
**data**: JSON object
* **list**: string (List of group user is a member of, separated by newlines)
* **is_admin**:boolean (1 if user is admin, 0 if not)