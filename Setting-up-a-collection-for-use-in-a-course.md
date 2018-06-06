## Steps

### 1. If not already done, create a new user account for the instructor. 
    * Open Django admin (e.g. https://<host>/admin/login)
    * Create new bridge_user model (set username and password

### 2. Log in as bridge user to authoring interface (e.g. https://<host>/)

### 3. Create a collection (collection is defined as an unordered set of activities)

### 4. Create a collection group to put the collection in. This is where engine settings are configured, e.g. which engine to use, parameters, etc.
    * After creating the collection group, click "copy Launch URL" to get the launch url to use in the LMS LTI component. The URL is in the form (https://<host>/lti/launch/collection/<collection_id>/group/<group_slug>)

### 5. (optional) Create a course to put the collection group in. (Just a model for grouping multiple collection groups together)
