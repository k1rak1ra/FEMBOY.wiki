# Introduction
Welcome to the FEMBOY wiki - server documentation.
Parameters are POST unless specific otherwise.
Every single API context except for **image** inherits from a common class that requires these parameters:

# verify_session
If true, requires:


**token**: string (Session token of the currently logged-in user)


**uid**: int (User ID of the currently logged-in user)

# verify_feature_level
If true, requires:


**feature_level**: int (Feature level of the client)

# admin
If true, requires: 


**uid**: int (User ID of the currently logged-in user to verify that user is an admin. Will never be alone without verify_session)

# Errors
**Error 0** will be thrown if session validity verification, feature level verification, or admin permission verification fails.


A client that gets error 0 should immediately delete a user's session data and kick them back to the login prompt.

# Common return parameters
All features have a **success** parameter that is either 1 or 0 to denote successful execution of a request


If **success** is 0, an **error** parameter will be provided containing the error number


In case of the server process catching an exception, only HTTP code 500 will be returned. This should never happen with properly formed input parameters.

# Common client flow
1. Do **info** and check the value of **setup_complete** and **feature_level**
2. If **feature_level** does not match client, abort and prompt for update
3. If **setup_complete** is 0, prompt user for setup info and then call do_setup
4. If **setup_complete** is 1, go to login prompt. If **error 1**, incorrect login info. If **error 0**, feature level no-match, prompt for update
5. If completed step 3, save received token and set UID=1 in local storage and send with all requests that have verify_session. If completed step 4, save received token and UID in local storage and send with all requests that have verify_session
6. Authentication process is done. Typically a client would fetch all images and tags at this point and display the images.