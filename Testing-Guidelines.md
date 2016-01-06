This is a list of guidelines to follow when manually testing apiman. Please add/edit/delete anything on this list as necessary.

#### First Steps
- Fork a brand new repo.
- Clear database if not empty.
- Start up apiman.
- Run the `FullTestSuite` class as an application (see below for more information). In Eclipse, you can use Command + Shift + T and search for 'FullTestSuite'. Click on it and then run it as an application. From the Eclipse Console view/tab, press enter to accept all default values (8 or 9 times).

#### Tests
- Account
 - User can register.
 - User can login.
 - User can logout.
 - User can change password.
 - User can change first and last name.
- API
 - User can create new API.
 - User can edit existing API.
 - User can delete existing API.
 - User can publish existing API.
 - User can retire existing API.
- Client
 - User can create new client.
 - User can edit existing client.
 - User can delete existing client.
 - User can retire existing client.
- Gateway
 - User can create new gateway.
 - User can test new or existing gateway.
 - User can edit existing gateway.
 - User can delete existing gateway.
- Import/Export: User can export data. To test export, run the following from within the apiman-wildfly root dir:
 - `./bin/standalone.sh -Dapiman.migrate.function=EXPORT -Dapiman.migrate.json.file=/tmp/apiman-export.json -Dapiman.migrate.overwrite=true`
 - `open /tmp/apiman-export.json`
- Import/Export: User can import data. To test this, clear the database and start from scratch again, this time importing the data you exported previously.
 - Start up wildfly
 - Add a bunch of APIs, plans, clients etc
 - Export the data via the UI
 - Shut down wildfly
 - Clear storage by rebuilding with: `cd ~/apiman/apiman/tools/server-all && mvn clean install -Pinstall-all-wildfly8`
 - Update apiman.properties to 'update' instead of 'validate'
 - Start wildfly again (should have 0 data now)
 - Import the previously exported file via the UI
- Plan
 - User can create new plan.
 - User can edit existing plan.
 - User can delete existing plan.
 - User can publish existing plan.
 - User can retire existing plan.

--

### Additional Information

#### `FullTestSuite`

A full apiman test suite.  Run this against an empty apiman installation as a smoke test.  The suite will do the following:

1. Global configuration
 - Add policy definitions
 - Add role definitions
 - Create a Gateway
2. Create a Test organization
3. Add two Plans (Gold, Silver)
4. Add an "Echo" API
5. Create a client
6. Create a contract from the client to the API via the Gold plan
7. Create a contract from the client to the API via the Silver plan
8. Publish and Register the API and client
9. Send requests to the gateway

The following are pre-requisites for this test suite:

1. apiman must be running :)
2. a valid user must exist with admin privs (role = apiadmin)
3. no data exists yet in apiman (empty database)
4. the echo REST API must be running somewhere (can be found in apiman-quickstarts)