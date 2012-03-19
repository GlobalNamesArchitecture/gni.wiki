h2. Reconciliation of Name Strings

h2. This API is an **early ALPHA** release. We do not guarantee it's stability or performance. It might crash or go off-line for several hours. Use the resolver API at your own risk and submit problems at it's issue tracker. Resource URLs might get deprecated when API approaches stable release.

h3. Purpose

This API can be used to normalize a list of scientific names against one or more checklists. It will help to get answers to the following questions:

* Is this string a scientific name
* Is it spelled correctly
* Is it a currently used scientific name?
* Where this name is placed in a hierarchy?

h3. Limits

One request can have up to 5000 name strings, compared against up to 5 data sources simultaneously.
Requests smaller than 500 name strings will be dealt with immediatelly, bigger requests will be sent to a que. In the later case you will receive a resource URL which can be used to check on the status of your request.

h3. Workflow

* Find a collection/collections of names strings you want to use for name resolution. Use Data Source Resource to find them.

* Submit a query with a list of name strings to Name Resolver resource, and indicate IDs of data sources you want to use.

h3. Data Source Resource URL:

bq. http://resolver.globalnames.org/data_sources.xml (xml output)

bq. http://resolver.globalnames.org/data_sources.json (json output)

bq. http://resolver.globalnames.org/data_sources (html output)

h3. Name Resolver Resource URL:

bq. http://resolver.globalnames.org/name_resolvers.xml (xml output)

bq. http://resolver.globalnames.org/name_resolvers.json (json output)

bq. http://resolver.globalnames.org/name_resolvers (html output)

