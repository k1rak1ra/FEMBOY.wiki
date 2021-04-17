# Properties
* **verify_session**: false
* **admin**: false
* **verify_feature_level**: true

# Inputs
**sql_address**: string (SQL server address)


**sql_dbname**: string (Name of SQL database to connect to (must exist already)


**sql_user**: string (Username of user to connect to SQL server as)


**sql_password**: string (Password of user to connect to SQL server as)


**root_password**: string (New password for this server's root user)

# Outputs
**data**: JSON object 
* **session**: string (Session token for newly created root user)

# Errors
Returns nothing if server is already set up


**Error 1**: SQL connection failed, error message is in **error_text**