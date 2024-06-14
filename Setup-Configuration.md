The Setup Configuration procedure is executed if the Backend cannot determine a valid database using the 'Determine the Database' steps.

## Determine the Database
On startup the Backend searches for the DB configuration file. If a configuration file is found it is used to open the database. If this is successful the normal authentication process is entered as described in [Security and Authentication](https://github.com/SwissGacho/Docs/wiki/Architecture-Model#security-and-authentication).

* If a configuration file was specified on the command line starting the application it is used and no further search is performed.
* A file named `configuration.json` is searched at the following locations and the first file found is used:
  1. Active directory of the application invocation.
  1. Application root directory (location if the main `.py` file)
  1. Home directory of the user executing the application.

## Setup Configuration Procedure
The following steps are followed if the Backend cannot determine a valid database:
1. Connections created by the Frontend are initiated by a `HelloMessage` with the status `noDB`.
1. The Backend waits for a [SetupMessage](https://github.com/SwissGacho/Docs/wiki/Admin-Messages#setupmessage). This is the only occasion where the Backend accepts another message than a `LoginMessage` as reply to the `HelloMessage`.
1. The Frontend closes or prevents from opening any component not involved in the Setup Configuration procedure.
1. The Frontend explains the user mode options and queries the initial user mode.
1. The Frontend displays a dialogue explaining the DB options and queries the configuration details.
1. The Frontend explains how the DB configuration file is searched and asks the user for the location of the file.
1. The Frontend sends a `SetupConfigMessage` to the Backend. (see [SetupMessage](https://github.com/SwissGacho/Docs/wiki/Admin-Messages#setupmessage))
1. The Backend stores the DB configuration file and tries to open the database.
   1. If a valid database is found the user mode is updated accordingly
   1. If a new database is created or an empty database is found the DB schema is initialized.
1. If the DB configuration is successful:
   1. The Backend sends a new `HelloMessage` on all open connections with the status `single` or `multi` and waits for `LoginMessage`s.
   1. The Frontend activates components according to the regular startup procedure.
1. If the configuration is unsuccessful the Backend sends an `ErrorMessage` on the connection that issued the `SetupConfigMessage`.
