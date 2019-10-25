# Local configuration
* Download scimify from GitHub and upload it in the public directory of your local web server (the path to the web server should look like `/var/www/public_html/scimify`)
* Create a MySQL database and add the configuration details (database username, database password, database host and database name) under `{path_to_scimify}/resources/config.php` in the constant definitions 
* Start ngrok from command line (eg. `ngrok http 80`) and copy the https link under `Forwarding link` sections
* Append to this URL the path to scimify and then `/scim/v2` (for example `https://abcdef.ngrok.io/scimify/scim/v2`); this will be the URL that we will need to add in Okta for base URL

# Configuration in Okta
* In your Okta preview tenant, navigate to Admin and hover over `Developer Console` on top left corner and select `Classic UI`
* Navigate to `Applications` >> `Add Application` and search for "SCIM 2.0 Test App" (any of the options will work)
* Name your application as preferred under `Application label` and then select `Next`
* Select `Done`, the Sign On Methods present on this page and in the application are placeholders
* Once redirected to the application, select `Provisioning` tab, click on `Configure API Integration` >> `Enable API Integration` and add the base URL copied earlier (eg. `https://abcdef.ngrok.io/scimify/scim/v2`) in SCIM 2.0 Base URL; for credentials you can add any values as scimify will not check them
* After the credentials are saved, the provisioning options will be enabled
* Under `Provisioning` tab >> `To App`, click Edit and enable `Create Users`, `Update User Attributes`, `Deactivate Users` and, optionally `Sync Password`, saving the values at the end by pressing `Save`

# Reviewing requests and response
* When a provisioning event occurs from Okta to scimify, you will be able to see it in ngrok by navigating in the browser to ngrok's web interface available at `http://127.0.0.1:4040`

# Resetting the environment
* If you would like to reset scimify to test new values, simply drop the tables scimify creates by running the following MySQL command

`DROP TABLE %60memberships%60, %60resources%60, %60resource_attributes%60, %60resource_schemas%60;`