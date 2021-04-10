# Properties
* **verify_session**: true
* **admin**: false
* **verify_feature_level**: true

# Inputs
**tags**: JSON array of strings (Tags to search for. Can be empty array to fetch all images. ["example1","example2"])

# Outputs
**data**: JSON object
* **ids**: JSON array of strings (Image IDs that match search criteria)
* **aspects**: JSON array of strings (Aspect ratios height/width for images - matched by index to IDs list)