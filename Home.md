Welcome to the monitoring_api_udb wiki!

# Orientation
The main documentation and YAML file are found on SwaggerHub here: https://app.swaggerhub.com/apis/energiesprong/user/

New issues and feature requests should first go to the issues on this repository: https://github.com/Stroomversnelling/monitoring_api_udb/issues

Each company/contributor can work and make changes in their own branches if they would like to propose specific changes and show what it will look like. For now, the only changes are made on SwaggerHub. The sync is not two way, so this is a manual change made by Marten Witkamp.

# Current iteration
At the moment we are working on the first iteration of the UDB. The goal is to define the minimum endpoints required for a client and the PDB to operate. The version as of writing this is 0.0.2: https://app.swaggerhub.com/apis/energiesprong/user/0.0.2

The expectation is that the UDB will have a connection on the backend with the Auth server to manage users and contracts, connections, etc. will be added out of band by the UDB administrator.

What is not included:
* User management
* Contract management
* Connection management

This minimum set is consistent with the goals of the API and shouldn't limit us at this point to conduct extensive testing.

Nick Dickinson is working on:
* Setting up an OAuth testing platform for UDB authentication (Auth0 service + JS customization of auth rules)
* Setting up a minimal Python-Flask API for the UDB based on this YAML with a relation DB backend (probably sqlite)
* Setting up a Python and/or SPA client to test the UDB and these endpoints

He will document findings in GitHub issues and provide tips on the wiki.