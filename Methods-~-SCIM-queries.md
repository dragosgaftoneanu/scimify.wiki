**Definitions:** 
* /resources/versions/1.1.php
* /resources/versions/2.0.php

# Table of contents
  * [__construct()](##__construct)

# Methods
## __construct()
**Description:** This method instatiates a Database() object into $db, which is used by the other methods to make requests to the database.

## createUser($requestBody)
**Description:** This method takes a request from an identity provider, parses the request and, if checks pass, creates the user in the database and prints the user's SCIM profile.

**Parameters:**
* $requestBody
   * the body of the request coming from the identity provider