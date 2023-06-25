This page list various methods to influence the PostgreSQL query optimizer to generate query plans that perform better when certain constructs are used in queries.

# Volatility of User Defined Functions
User Defined Functions (UDFs) in PostgreSQL have a _volatility_ classification which is used to designate the side-effect behaviors of UDFs. The PostgreSQL query planner or optimizer uses the volatility classification to decide how this function is evaluated for query execution when used in parts of certain clauses. By default, all UDFs are classified as `VOLATILE`. For more details, please check the link to this feature: https://www.postgresql.org/docs/current/xfunc-volatility.html. 

Starting Babelfish 2.4 and 3.1, a new stored procedure `sp_babelfish_volatility` is made available to view and change the volatility classification of UDFs.

## sp_babelfish_volatility

**Syntax:**<br/>
`sp_babelfish_volatility function_name, volatility`

**Arguments:**<br/>
`function_name` (optional) : This can be provided in the format of two-part name i.e. `schema_name.function_name` or only `function_name`.
In case of when only `function_name` is specified, the schema name would be taken as the default schema for the current user.

`volatility` (optional) : This value must be valid PostgreSQL volatility category, i.e. `stable`, `volatile `or `immutable`.

**Behaviour:**<br/>
* **When called with no arguments**: It will display a list of functions (schema name, function name, volatility of the functions) present in current database. 
* **When only function_name is specified**: It will display the schema name, function name and volatility of the function that is specified.
* **When both arguments are passed**: It will set the volatility of the specified function to the specified volatility.

_Note_: When `sp_babelfish_volatility` is called with `function_name `which has multiple definitions, it will throw an error.

**Examples:**<br/>
```
1> use test_db
2> go
Changed database context to 'test_db'.
1> create function f1() returns int as begin return 0 end
2> go
1> create schema test_schema
2> go
1> create function test_schema.f1() returns int as begin return 0 end
2> go

-- display volatility of the functions
1> exec sp_babelfish_volatility
2> go
schemaname  functionname volatility
----------- ------------ ----------
dbo         f1           volatile
test_schema f1           volatile

-- change the volatility of functions
1> exec sp_babelfish_volatility 'f1','stable'
2> go
1> exec sp_babelfish_volatility 'test_schema.f1','immutable'
2> go

-- display volatility of functions after change
1> exec sp_babelfish_volatility 'test_schema.f1'
2> go
schemaname  functionname volatility
----------- ------------ ----------
test_schema f1           immutable
1> exec sp_babelfish_volatility 'f1'
2> go
schemaname  functionname volatility
----------- ------------ ----------
dbo         f1           stable
1> exec sp_babelfish_volatility
2> go
schemaname  functionname volatility
----------- ------------ ----------
dbo         f1           stable
test_schema f1           immutable
```