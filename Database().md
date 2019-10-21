**Definition:** /resources/core/database.php

## Methods
### __construct()
This method initiates $conn object which is used by the class for database operations.

### createResource($scimType, $type)
This method receives the following parameters:
* $scimType
   * what is the SCIM version of the resource
   * possible values: `"1.1"` (for SCIM 1.1) or `"2.0"` (for SCIM 2.0)
* $type
   * what is the type of the resource
   * possible values: `0` (for Users) or `1` (for Groups)

This method creates a new entry for the resource inside the `resources` table and returns the UUID of the resource as string.

