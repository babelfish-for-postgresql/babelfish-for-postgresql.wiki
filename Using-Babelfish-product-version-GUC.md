A new Grand Unified Configuration (GUC) parameter called `babelfishpg_tds.product_version` is introduced from Babelfish 2.4.0 and 3.1.0 versions. This parameter allows you to set the SQL Server product version number as the output of Babelfish.

The parameter is a 4-part version ID string, and each part should be separated by “.”.

_Syntax_

_`Major.Minor.Build.Revision`_

* Major Version: A number between 11 and 16.
* Minor Version: A number between 0 and 255.
* Build Version: A number between 0 and 65535.
* Revision: 0 and any positive number.

## Configuring Babelfish product version parameter

> [!TIP]
**Prerequisite**: _User should must have SUPERUSER role to set this GUC_.

User can set the GUC value by specifying it in postgresql.conf or by ALTER SYSTEM as shown following.

```
ALTER SYSTEM SET babelfishpg_tds.product_version = "15.2.4000.1";
SELECT pg_reload_conf();
```

When user sets this GUC to an invalid value, the setting will not take effect and the GUC will retain the previous value even though the console will reflect the newly set value. Please check engine log file for details on the error messages. 

## Affected queries and parameter
Query/Parameter | Result | Effective Time
-- | -- | --
SELECT @@VERSION | Returns user defined SQL Server version | Immediately |
SELECT SERVERPROPERTY('ProductVersion') | Returns user defined SQL Server version or default | Immediately |
SELECT SERVERPROPERTY('ProductMajorVersion') | Returns Major Version of the user defined SQL Server version | Immediately |
VERSION tokens in PRELOGIN Response Message | Server returns PRELOGIN messages with user defined SQL Server version | Takes effect when a user creates a new session |
SQLServerVersion in LoginAck when using JDBC | DatabaseMetaData.getDatabaseProductVersion() returns user defined SQL Server version | Takes effect when a user creates a new session |

## Interface with babelfishpg_tsql.version parameter
You can set the output of the @@VERSION using the GUCs `babelfishpg_tsql.version` and `babelfishpg_tds.product_version`. The following examples show how these two parameters interface.

* When `babelfishpg_tsql.version` GUC is "default" and `babelfishpg_tds.product_version` is **15.0.2000.8**.
  * Output of @@version – 15.0.2000.8.
* When `babelfishpg_tsql.version` GUC is set to **13.0.2000.8** and `babelfishpg_tds.product_version` GUC is **15.0.2000.8**.
  * Output of @@version – 13.0.2000.8.