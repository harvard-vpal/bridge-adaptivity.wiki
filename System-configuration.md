## Setting up a OpenedX Content Source

* Go to LMS admin ({host}/admin).

### Set up api access
* In LMS admin panel, go to Django OAuth Toolkit > Applications > Add application (/admin/oauth2_provider/application/add)
* Copy the client id / client secret that is generated. Fill in other fields:
    * User = choose an existing admin user (API is able to list all courses the user has access to)
    * Redirect uris: leave blank
    * Client type = Confidential
    * Authorization grant type = Client credentials
    * Name = choose a useful name (e.g. domain of the bridge host)
    * Skip authorization = leave unchecked
* Save
* Then go to the bridge admin.
* In bridge admin, go to API > OAuth Clients to create a new oauth client (/admin/api/oauthclient/add/), using the id and secret you previously generated in the content source admin, and provide a useful name (e.g. domain of the open edX instance).


