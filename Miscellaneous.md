# sp_babelfish_volatility

**Syntax:**
`sp_babelfish_volatility ‘function_name’, ‘volatility’`

**Arguments:**
`function_name` (optional) : This can be provided in the format of two-part name i.e. `‘schema_name.function_name’` or only `‘function_name’`.
In case of when only `‘function_name’` is specified, the schema name would be taken as the default schema for the current user.
`volatility` (optional) : This value can be valid Postgres volatility i.e. `stable`, `volatile `or `immutable`.

**Behaviour:**

* *_When no argument is passed:_ ** *It will display a list of functions (schema name, function name, volatility of the functions) present in current database. 
* _*When only function_name is specified:*_ It will display the schema name, function name and volatility of the function that is specified.
* *_When both arguments are passed:_* It will set the volatility of the specified function to the specified volatility.


Note: When `sp_babelfish_volatility` is called with `function_name `which has multiple definition, it will throw an error.

**Examples:**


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

