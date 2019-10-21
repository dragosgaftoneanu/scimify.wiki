**Definition:** /resources/core/database.php

# Methods
## __construct()
**Description:** This method initiates $conn object which is used by the class for database operations.

## createResource($scimType, $type)
**Description:** This method creates a new entry for the resource inside the `resources` table and returns the universally unique identifier (UUID) of the resource.

**Parameters:**
* $scimType
   * what is the SCIM version of the resource
   * possible values: `"1.1"` (for SCIM 1.1) or `"2.0"` (for SCIM 2.0)
* $type
   * what is the type of the resource
   * possible values: `0` (for Users) or `1` (for Groups)

**Returns:** `string`

## deleteResource($resourceID)
**Description:** This method receives the UUID of the resource and then deletes all entries related to it from the database.

**Parameters:**
* $resourceID
   * the UUID of the resource (eg. `"69abb139-ded6-4703-bda7-62e82210a048"`)

**Returns:** `null`

## listResources($scimType, $type, $options, $countAll=false)
**Description:** This method returns a list of resources based on the parameters passed when called.

**Parameters:**
* $scimType
   * what is the SCIM version of the resource
   * possible values: `"1.1"` (for SCIM 1.1) or `"2.0"` (for SCIM 2.0)
* $type
   * what is the type of the resource
   * possible values: `0` (for Users) or `1` (for Groups)
* $options
   * an array containing the SCIM options used for listing the resources
   * usually, this parameter takes the value from `$_GET`
* $countAll=false
   * if this parameter is passed with true, instead of returning an array of resources, the function will return the total result of resources as integer, useful when returning the totalResults

**Returns:** `array` if $countAll is false, otherwise `integer`