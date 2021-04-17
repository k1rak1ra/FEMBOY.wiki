# Properties
* **verify_session**: false
* **admin**: false
* **verify_feature_level**: false

# Inputs
None

# Outputs
**setup_complete**: boolean (1 if server is set up and users can log in, 0 if server needs to be set up)


**server_feature_level**: int (Make sure this matches client and prompt for update if it does not. Requests to a server with a non-matching feature level will fail)