Babelfish for PostgreSQL 3.1 version supports authentication to your DB cluster using Kerberos. This method allows you to use a Key Distribution Center (KDC) server to authenticate users when they connect to your Babelfish database. To do so, you must first configure your DB cluster to use one of the available KDC servers which is a central entity with information of users, computers and services. 

There are various options available to setup the KDC server, for example, one can use Microsoft Active Directory, AWS Managed Active Directory, MIT Kerberos, etc. Typically any setup would require one KDC server, one machine to manage users in the directory (can be same as the KDC server), one machine to host Babelfish instance and optionally there could be one or more other machines to run database clients.

## Setting up KDC server

In this documentation we will be illustrating setting up kerberos based authentication with two different KDC servers and users can choose which one to use for their organizational setup.

For the purpose of documentation, we will use the following sample configurations.

**Realm**: EXAMPLE.COM<br/>
**Primary KDC**: [kdc.example.com](http://kdc.example.com/)<br/>
**Primary KDC**: [kdc.example.com](http://kdc.example.com/)<br/>
**Admin server**: [kdc.example.com](http://kdc.example.com/) (same as KDC)<br/>
**Babelfish server**: [bbf.example.com](http://bbf.example.com/)<br/>
**Client**: [client.example.com](http://client.example.com/)<br/>

### Set up AWS Managed Microsoft AD

To setup AWS Managed Microsoft AD, please follow this [guide](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_tutorial_test_lab_base.html). This guide includes [steps](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/microsoftadbasestep3.html) to create an EC2 instance to manage users and computers. To create users in AWS Managed Microsoft AD, please refer this [guide](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_manage_users_groups.html) for details.

#### Create Active Directory user for Babelfish and set Service Principal names

On the machine configured to manage users and computers, create new user (e.g. `bbf-user`) using this [guide](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_manage_users_groups_create_user.html). The option “`Password never expires`” is good for the test setup. Consult the IT Security of your organization for password expiration policies. 

For Babelfish server, we would require four service principals to be configured, namely: `postgres/bbf.example.com` (for Postgres endpoint), `MSSQLSvc/bbf.example.com` (For Babelfish endpoint), `postgres/bbf.example.com:<PG-port>` and `MSSQLSvc/bbf.example.com:<TDS-port>`. Update <PG-port> and <TDS-port> based on your server configurations. 

Use the newly created account, `bbf-user`, to set service principal name. 

Set the SPN using the setspn.exe tool on the EC2 machine created to manage users and computers. The SPN must be formatted exactly as per below steps.

```
setspn -A MSSQLSvc/<Babelfish host FQDN> bbf-user
setspn -A MSSQLSvc/<netbios name of the babelfish host machine> bbf-user

setspn -A postgres/<Babelfish host FQDN> bbf-user
setspn -A postgres/<netbios name of the babelfish host machine> bbf-user

setspn -A MSSQLSvc/<Babelfish host FQDN>:<tds port> bbf-user
setspn -A MSSQLSvc/<netbios name of the Babelfish host machine>:<tds port> bbf-user

setspn -A postgres/<Babelfish host FQDN>:<pg port> bbf-user
setspn -A postgres/<netbios name of the Babelfish host machine>:<pg port> bbf-user
```

You can use hostname `--all-fqdns` to find the fully qualified domain name of the Babelfish server host. The value for `<tds port>` and `<pg port>` should updated based on server configuration, specifically `babelfishpg_tds.port` for `<tds port>`.

An example:

`setspn -A MSSQLSvc/bbf.example.com:1433 bbf-user
`

#### Configure Babelfish service keytab file

As any service that uses Kerberos authentication, Babelfish will require a keytab file to authenticate users to the KDC. 
Using the utility `ktpass`, add keytab entries for each SPN created above. Run these commands on the EC2 machine which manages users and computers.

```
ktpass /princ MSSQLSvc/<Babelfish host FQDN>@<domain name in caps> /ptype KRB5_NT_PRINCIPAL /crypto ALL /mapuser <domain-name>\<user-name> /out babelfish.keytab -setpass -setupn /kvno <#> /pass <StrongPassword>
ktpass /princ MSSQLSvc/<netbios name of the babelfish host machine>@<domain name in caps> /ptype KRB5_NT_PRINCIPAL /crypto all /mapuser <domain-name>\<user-name> /in babelfish.keytab /out babelfish.keytab -setpass -setupn /kvno <#> /pass <StrongPassword>

ktpass /princ MSSQLSvc/<Babelfish host FQDN>:<tds port>@<domain name in caps> /ptype KRB5_NT_PRINCIPAL /crypto ALL /mapuser <domain-name>\<user-name> /in babelfish.keytab /out babelfish.keytab -setpass -setupn /kvno <#> /pass <StrongPassword>
ktpass /princ MSSQLSvc/<netbios name of the babelfish host machine>:<tds port>@<domain name in caps> /ptype KRB5_NT_PRINCIPAL /crypto all /mapuser <domain-name>\<user-name> /in babelfish.keytab /out babelfish.keytab -setpass -setupn /kvno <#> /pass <StrongPassword>

ktpass /princ postgres/<Babelfish host FQDN>:<pg port>@<domain name in caps> /ptype KRB5_NT_PRINCIPAL /crypto ALL /mapuser <domain-name>\<user-name> /in babelfish.keytab /out babelfish.keytab -setpass -setupn /kvno <#> /pass <StrongPassword>
ktpass /princ postgres/<netbios name of the babelfish host machine>:<pg port>@<domain name in caps> /ptype KRB5_NT_PRINCIPAL /crypto all /mapuser <DomainName>\<UserName> /in babelfish.keytab /out babelfish.keytab -setpass -setupn /kvno <#> /pass <StrongPassword>

ktpass /princ <user-name>@<domain name in caps> /ptype KRB5_NT_PRINCIPAL /crypto ALL /mapuser <domain-name>\<user-name> /in babelfish.keytab /out babelfish.keytab -setpass -setupn /kvno <#> /pass <StrongPassword>
```

`<domain-name>\<user-name>`: User created above (`bbf-user`) to mapped with SPN<br/>
`@<domain name in caps>`: Domain name e.g., `EXAMPLE.COM`

The command above allows ALL encryption ciphers for Kerberos authentication. This should be updated as per the security needs of your organization. This should be repeated for all the SPNs created above using the `setspn` utility.

Now, `babelfish.keytab` file should have been generated in current working directory. 

### Setup MIT’s Kerberos KDC server

You can setup MIT Kerberos using these [instructions](https://web.mit.edu/kerberos/krb5-devel/doc/admin/install_kdc.html). 

#### Add users to the Kerberos database

On the KDC follow [this instruction](https://web.mit.edu/kerberos/krb5-1.12/doc/admin/admin_commands/kadmin_local.html#add-principal) to add user and service principals to KDC. One can use following command from KDC to do the same, 

```
kadmin.local
kadmin.local: addprinc bbf-user 
```

Remember that adding principal should be done with a user with the add privilege. One can check list of principals using `listprincs` command to confirm that user is created by looking for entry bbf-user@EXAMPLE.COM in the output of listprincs.

#### Add service principals for Babelfish server

On the KDC server, follow [this instruction](https://web.mit.edu/kerberos/krb5-1.12/doc/admin/admin_commands/kadmin_local.html#add-principal) to add service principals to KDC. For example,

```
kadmin.local
kadmin.local: addprinc postgres/bbf.example.com
...
...
kadmin.local: addprinc postgres/bbf.example.com:<PG-port>
...
...
kadmin.local: addprinc MSSQLSvc/bbf.example.com
...
...
kadmin.local: addprinc MSSQLSvc/bbf.example.com:<TDS-port>
```

This operation would also require the **add** privilege. Update `<PG-port>` and `<TDS-port>` based on your server configurations.

#### Verify user principal using a client machine

Configure a client machine by following instructions mentioned [here](https://web.mit.edu/kerberos/krb5-devel/doc/admin/install_clients.html#installing-and-configuring-unix-client-machines). And use [kinit command](https://web.mit.edu/kerberos/krb5-devel/doc/user/user_commands/kinit.html#kinit-1) to obtain and caches an initial ticket-granting ticket for user principal. For example,

```
kinit bbf-user
Password for bbf-user@EXAMPLE.COM:
```

Use [klist command](https://web.mit.edu/kerberos/krb5-devel/doc/user/user_commands/klist.html#klist-1) to list all the cached ticket-granting ticket for the user. Verify that output contains entry for cache ticker granting ticket for `bbf-user`. For example,

```
Ticket cache: FILE:/tmp/krb5cc_1000
Default principal: bbf-user@EXAMPLE.COM

Valid starting Expires Service principal
05/04/23 13:11:20 05/04/23 23:11:20 krbtgt/EXAMPLE.COM@EXAMPLE.COM
 renew until 05/05/23 13:11:18
```

At this point of your Kerberos setup is ready and you should be able to use it with Babelfish server. If you are not able to verify user principal on client machine then you may need to revisit your setup. 

#### Create Babelfish service keytab file

On KDC, extract all the service principals created for Babelfish server from KDC principal database to a so called keytab file, which will be used to configure Babelfish server. Keytab file can be generated using [ktutil](https://web.mit.edu/kerberos/krb5-1.12/doc/admin/admin_commands/ktutil.html) utility. Details of creating keytab can be found [here.](https://web.mit.edu/kerberos/krb5-devel/doc/admin/appl_servers.html#keytabs) Configure the encryption type based on their security needs. For example, below commands will save babelfish.keytab inside the current folder. 

```
ktutil
ktutil:  add_entry -password -p postgres/bbf.example.com@EXAMPLE.COM -k 1 -e aes256-cts-hmac-sha1-96
Password for postgres/bbf.example.com@EXAMPLE.COM: 
ktutil:  add_entry -password -p MSSQLSvc/bbf.example.com@EXAMPLE.COM -k 1 -e aes256-cts-hmac-sha1-96
Password for MSSQLSvc/bbf.example.com@EXAMPLE.COM:
ktutil:  add_entry -password -p postgres/bbf.example.com:5432@EXAMPLE.COM -k 1 -e aes256-cts-hmac-sha1-96
Password for postgres/bbf.example.com:5432@EXAMPLE.COM: 
ktutil:  add_entry -password -p MSSQLSvc/bbf.example.com:1433@EXAMPLE.COM -k 1 -e aes256-cts-hmac-sha1-96
Password for MSSQLSvc/bbf.example.com:1433@EXAMPLE.COM:
ktutil: wkt babelfish.keytab
```

_Configure the encryption type (-e) based on your security needs._

## Install Open source Babelfish on a Linux based machine

There are various operating system options available to host Babelfish server but in this document we will use a Ubuntu Linux. The first step is to join this Linux instance with the KDC server. Babelfish server instance can be joined with the AWS Managed AD through one of the two options:

1. [Manually join a Linux instance](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/join_linux_instance.html) to your AWS Managed Microsoft AD directory
2. [Seamlessly join a Linux EC2 instance to your AWS Managed Microsoft AD directory](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/seamlessly_join_linux_instance.html)

With a Linux-based instance that has joined AWS managed AD, proceed with Babelfish installation. This will include creating user(s), service principals and the keytab file which will be used to authenticate user(s).

Note: Users are not required to explicitly join the client instances and Babelfish server with MIT KDC. Verify that client instances and Babelfish server can connect to MIT KDC.

### Build Babelfish from source with Kerberos authentication support

Please follow instructions mentioned in [How to build the Babelfish server with Kerberos authentication enabled](https://github.com/babelfish-for-postgresql/babelfish_extensions/blob/BABEL_3_X_DEV/contrib/README.md#how-to-build-the-babelfish-server-with-kerberos-authentication-enabled)

### Configure Babelfish to use keytab file

* Copy the file babelfish.keytab generated in the previous steps to the Babelfish server host, location /etc/postgresql/ ). 
* Permission and ownership of the file must allow the OS user to setup database server.
* Configure krb_server_keyfile in postgresql.conf to point to the keytab file
    krb_server_keyfile = '/etc/postgresql/babelfish.keytab'
* Restart the Babelfish server by following instructions mentioned [here](https://www.postgresql.org/docs/current/app-pg-ctl.html#:~:text=next%20server%20start.-,restart,-mode%20effectively%20executes)

At this point, you are ready to use Kerberos authentication in Babelfish.

## Login and user provisioning in Babelfish

Logins created from the TDS port can be used either with the TDS port or the PostgreSQL port. The converse is however not true. Before T-SQL users and applications can authenticate using Kerberos to the Babelfish for PostgreSQL database, logins which can use Kerberos for authentication (referred to as Windows logins) have to be provisioned from the TDS port. When creating Windows logins, administrators can provide the Windows login using either the DNS domain name (e.g., `example.com\test1`) or the NetBIOS domain name (e.g., `example\test1`). NetBIOS domain is the subdomain of the DNS domain name. For example, if the DNS domain name is `CORP.EXAMPLE.COM`, then NetBIOS domain can be `CORP`. If the NetBIOS domain name format is provided for a login, a mapping must exist to the DNS domain name.

### Managing NetBIOS domain name to DNS domain name mapping

To manage mappings between NetBIOS domain name and DNS domain name, Babelfish provides system stored procedures to add, remove, and truncate mappings. Only a user with a sysadmin role can run these procedures.

To create mapping between NetBIOS and DNS domain name, use the Babelfish provided system stored procedure **babelfish_add_domain_mapping_entry**.

`EXEC babelfish_add_domain_mapping_entry 'netbios_domain_name', 'fully_qualified_domain_name'`

Both arguments must have a valid value and are not NULL.

The following example shows how to create the mapping between the NetBIOS name CORP and DNS domain name CORP.EXAMPLE.COM:

`EXEC babelfish_add_domain_mapping_entry 'corp', 'corp.example.com'`

To delete an existing mapping entry, use the system stored procedure **babelfish_remove_domain_mapping_entry**:

`EXEC babelfish_remove_domain_mapping_entry 'netbios_domain_name'`

The following example shows how to remove the mapping for the NetBIOS name CORP:

`EXEC babelfish_remove_domain_mapping_entry 'corp'`

To remove all existing mapping entries, use the system stored procedure **babelfish_truncate_domain_mapping_table**:

`EXEC babelfish_truncate_domain_mapping_table`

To view all mappings between NetBIOS and DNS domain name, use the following query:

`SELECT netbios_domain_name, fq_domain_name FROM babelfish_domain_mapping;`

### Managing Logins

#### Create logins

Connect to the DB through the TDS endpoint using a login that has the correct permissions. Create a Windows login using the following query. The FROM WINDOWS option allows authentication using kerberos authentication.

`CREATE LOGIN login_name FROM WINDOWS [WITH DEFAULT_DATABASE=database]`

The following example shows creating a login for the realm user [corp\test1] with a default database of db1.

`CREATE LOGIN [example\test1] FROM WINDOWS WITH DEFAULT_DATABASE=db1`

This example assumes that there is a mapping between the NetBIOS domain `EXAMPLE` and the DNS domain name `EXAMPLE.COM`. If there is no mapping, then you must provide the DNS domain name [`EXAMPLE.COM\test1`]. 

> [!TIP]
> Logins based on Active Directory users, are limited to names of fewer than 21 characters.

#### Drop login

To drop a login, use the same syntax as for any login, as shown in the following example:

`DROP LOGIN [domain\login]`

#### Alter login

To alter a login, use the same syntax as for any login, as in the following example:

`ALTER LOGIN [domain\login] { ENABLE|DISABLE|WITH DEFAULT_DATABASE=[master] }`

The ALTER LOGIN command supports limited options for Windows logins, including the following:
_DISABLE_ – To disable a login. You can't use a disabled login for authentication.
_ENABLE_ – To enable a disabled login.
_DEFAULT_DATABASE_ – To change the default database of a login.

> [!IMPORTANT] 
> _All password management is performed through the KDC server, so the ALTER LOGIN command doesn't allow database administrators to change or set passwords for Windows logins_.

#### Connecting to Babelfish using Kerberos authentication

Test database connection through client machine. Use [kinit command](https://web.mit.edu/kerberos/krb5-devel/doc/user/user_commands/kinit.html#kinit-1) on client machine to obtain and cache an initial ticket-granting ticket for user principal. Then connect to database using Kerberos authentication mechanism, i.e. without providing the usual login/password combination. For example, to access database using sqlcmd client

`sqlcmd -S <DNS domain name of babelfish server ie., bbf.example.com>`

 #### Connecting to Babelfish on the PostgreSQL port with Kerberos authentication

A principal added through the TDS endpoint can be used to login to the PostgreSQL endpoint. In PostgreSQL, the authentication mechanism is commonly set at server side in the files `pg_hba.conf` and `pg_ident.conf`. There are various ways to allow Kerberos authentication for some or all users. One way is to add the following entry to the `pg_hba.conf` file and restart the server.

`host all all samenet gss include_realm=1 krb_realm=<domain name in caps>`

PostgreSQL  uses case-sensitive comparisons by default for user names. In order for PostgreSQL to interpret Kerberos user names case-insensitively, you need to set the [krb_caseins_users](https://www.postgresql.org/docs/current/runtime-config-connection.html#GUC-KRB-CASEINS-USERS) parameter to true . In addition, the login user name has to be specified in the format `<login@DNS domain name>`  from the PostgreSQL client applications (the `<DNS domain\login>` format cannot be used).