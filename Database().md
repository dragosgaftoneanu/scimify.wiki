**Definition:** /resources/core/database.php

## Methods
### __construct()
**Description:** This method initiates $conn object which is used by the class for database operations.

***

### createResource($scimType, $type)
**Description:** This method creates a new entry for the resource inside the `resources` table and returns the universally unique identifier (UUID) of the resource.

**Parameters:**
* $scimType
   * what is the SCIM version of the resource
   * possible values: `"1.1"` (for SCIM 1.1) or `"2.0"` (for SCIM 2.0)
* $type
   * what is the type of the resource
   * possible values: `0` (for Users) or `1` (for Groups)

**Returns:** string

***

### deleteResource($resourceID)
**Description:** This method receives the UUID of the resource and then deletes all entries related to it from the database.

**Parameters:**
* $resourceID
   * the UUID of the resource

**Returns:* null

***