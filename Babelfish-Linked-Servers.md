Babelfish for PostgreSQL supports linked servers from the PostgreSQL 15.2 (Babelfish 3.1.0) release by using the **tds_fdw** (TDS Foreign Data Wrapper) PG extension. To work with linked servers, you will need to install the tds_fdw PostgreSQL extension. For more information about the tds_fdw extension please see https://github.com/tds-fdw/tds_fdw.


### Instructions to build Babelfish with support for Linked Servers

To use linked servers you will need to build the babelfishpg_tsql extension with certain flags and create the tds_fdw extension in the babelfish database as mentioned in the build instructions: https://github.com/babelfish-for-postgresql/babelfish_extensions/blob/BABEL_3_X_DEV/contrib/README.md#how-to-build-the-babelfishpg_tsql-extension-with-linked-servers-enabled


### Supported functionality

Babelfish supports adding remote SQL Server or Babelfish endpoints as a linked server. You can then use OPENQUERY() to retrieve data from these linked servers.

In order to use linked servers, support for the following stored procedures and views have been added:

* Procedures:
    * **sp_addlinkedserver**
        * Babelfish does not support the **@provstr** parameter.
    * **sp_addlinkedsrvlogin**
        * You will need to provide an explicit remote username and password that can be used to connect to the remote data source. Connection using user’s self credentials is not supported. Babelfish currently supports only **@useself = true**.
        * Since configuring remote server access specific to local login is not supported, Babelfish does not currently support the **@locallogin** parameter.
    * **sp_linkedservers**
    * **sp_helplinkedsrvlogin**
    * **sp_dropserver**
    * **sp_droplinkedsrvlogin**
        * Since configuring remote server access specific to local login is not supported, Babelfish does not currently support the **@locallogin** parameter.
* Views:
    * **sys.servers**
    * **sys.linked_logins**



### Using encryption in transit for the connection

The connection from the source Babelfish for PostgreSQL server to the target remote server uses encryption in transit (TLS/SSL) depending on the remote server’s database configuration. If the remote server isn't configured for encryption, the source Babelfish for PostgreSQL server making the request to the remote database falls back to unencrypted.

If the target linked server is a Babelfish for PostgreSQL instance, set **babelfishpg_tsql.tds_ssl_encrypt = on** and **ssl = on** for the target server. For more information about SSL/TLS configuration for Babelfish for PostgreSQL, see [Babelfish Security - SSL/TLS support for client connections](https://babelfishpg.org/docs/usage/security/#ssltls-support-for-client-connections).

### Limitations

1. Adding a remote Babelfish for PostgreSQL instance as a linked server from SQL Server is currently not supported.
2. Referencing objects using four part names is currently not supported.
3. Babelfish only supports passthrough SELECT statements with OPENQUERY(). Passthrough INSERT/UPDATE/DELETE are currently not supported with OPENQUERY().
4. Babelfish major version upgrade might not work if there are objects dependent on OPENQUERY(). You need to ensure that any objects referencing OPENQUERY() should be dropped prior to major version upgrade.