To use the API or the Mindbreeze-generated search application, you must create a client service.

## Creating a new Client Service

1. In the Mindbreeze admin, go to the Configuration tab, then click Client Services.
2. In the Client Services tab, click the add button (plus sign with green asterisk)
3. Check “Advanced settings”
4. Setup
    1. Enter a Display Name (nice name)
    2. Port (I'm not sure if you have to change this)
    3. Change Requires Authentication to No
    4. In Fabasoft app.telemetry Web API URL, enter `http://localhost/web.telemetry`
5. Trusted Peer Communication To Query Services
    1. Select the Mindbreeze certificated in the Credential Certificate dropdown
    2. Check the Authentication Generates Trusted Peer Credentials checkbox
6. Query Engines: check the indices for which you want to search in the search application. Note: indicies are opt-out so make sure you uncheck any indicies you do not want included


## Using a Client Service

* Mindbreeze-generated application
    * https://search.jh.edu:23352/apps/client/?query=academics
    * URL: https://search.jh.edu:{client_service_port}
    * Enter “ALL” in the Mindbreeze-generated search application to see all results
    * Append ?query={query} to the search app to prefill the query
* API
    * URL: https://search.jh.edu:{client_service_port}/api/v2/search