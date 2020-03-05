## Motivation

Over the recent years, several extensions have been developed in the server.
Up until now, all of these changes were developed in separate branches.
Unfortunately, these separate branches tended to diverge, which made features incompatible with each other.

To avoid such incompatibilities in the future, we have modularized the server.
Concretely, the server itself has been split up into different _modules_ (=npm packages).
Each of these modules contain a specific feature, for example the module [`@ldf/datasource-hdt`](https://github.com/LinkedDataFragments/Server.js/tree/master/packages/datasource-hdt) contains an HDT-based datasource type, and the module [`@ldf/feature-memento`](https://github.com/LinkedDataFragments/Server.js/tree/master/packages/feature-memento) adds support for the Memento protocol.

Using these modules, people can configure their own server, containing only the features they need/want.
For people that want to just use the server like they did before, [`@ldf/server`](https://github.com/LinkedDataFragments/Server.js/tree/master/packages/server) has been created to contain all default features that you would expect in an LDF server, such as support for different kinds of datasources that are exposed via a TPF/QPF interface.

## Breaking Changes

### 1. `ldf-server` to `@ldf/server`

The main npm package has been moved from `ldf-server` to `@ldf/server`.
This is to be in line with the naming convention of the modules of this server,
and to allow other types of server in the future.

Concretely, instead of running `npm install -g ldf-server`, you must now run `npm install -g @ldf/server`.
The CLI command of the new server is still exposed through `ldf-server`.

If you already had a previous version of the server installed, make sure to uninstall it first via `npm uninstall -g ldf-server`.

## Migration from 2.x.x