**Q: When accessing /scim/v1/ or /scim/v2/ endpoints, why do I always receive a 404 error?**

scimify requires [mod_rewrite](https://httpd.apache.org/docs/current/mod/mod_rewrite.html) to be enabled on Apache server level. This provides the capability for PHP applications to have virtual paths and handle requests from them.

**Q: When trying to search for the SCIM templates in Add Application section, why am I not seeing the list of SCIM apps?**

You need an Okta preview account in order to be able to see the SCIM templates. If you have an Okta Preview tenant and not see the SCIM templates, please send an email to support@okta.com and request the feature `DEV_APPS` to be enabled.

**Q: Does scimify work with OPP agent as SCIM connector?**

No. scimify is not compatible with OPP agent due to several checks that are done on the requests in order to have them compatible with the SCIM standards defined [here](http://www.simplecloud.info/#Specification).

**Q: Why do I receive `Error: Advanced SCIM Server could not connect to the provided database.`?**

This error occurs because the connection to the database has not been established properly. Please check the configuration file available under /resources/config.php and set the correct credentials in order to connect to the database.