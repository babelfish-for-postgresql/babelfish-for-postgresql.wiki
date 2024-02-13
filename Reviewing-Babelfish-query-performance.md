Starting with version 2.1.0, Babelfish includes support for SET statements that transparently use the PostgreSQL optimizer to generate estimated and actual (executed) query plans for T-SQL queries on the TDS port. This allows you to use the TDS port to identify and refine slow-performing queries. The functions can display a query plan for:

- `SELECT`, `INSERT`, `UPDATE`, and `DELETE` statements
- Nested procedures, multiple statements in a batch
- Variable declarations (for example, `DECLARE @t TABLE (a int, b int);`)

> [!NOTE]
> The SET statements ***do not*** support query plan retrieval from functions, control flows, and cursors.

You can use a SET statement on the TDS port to turn on/off the following functions: 

- `SET BABELFISH_STATISTICS PROFILE {ON|OFF}` to display the query plan used to execute a statement. The command implements the behavior of the [PostgreSQL EXPLAIN ANALYZE statement](https://www.postgresql.org/docs/current/using-explain.html#USING-EXPLAIN-ANALYZE).
    
- `SET BABELFISH_SHOWPLAN_ALL {ON|OFF}` to display estimated execution plans for a statement without performing the command. The command implements the behavior of the [PostgreSQL EXPLAIN statement](https://www.postgresql.org/docs/current/using-explain.html#USING-EXPLAIN-BASICS).


In the following example, `SET BABELFISH_STATISTICS PROFILE ON` instructs the server to display the query results and plan for the SELECT statement that follows. `SET BABELFISH_STATISTICS PROFILE OFF` then stops the server from displaying the results and plans from any subsequent queries:

```sql
SET BABELFISH_STATISTICS PROFILE ON
GO

SELECT CategoryID, CategoryName FROM dbo.categories ORDER BY 1 DESC
GO

CategoryID  CategoryName
----------- ---------------
8           Seafood
7           Produce
6           Meat/Poultry
5           Grains/Cereals
4           Dairy Products
3           Confections
2           Condiments
1           Beverages
(8 rows affected)
QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Query Text: select CategoryID, CategoryName from dbo.categories order by 1 desc
Sort  (cost=45.59..47.17 rows=630 width=36) (actual rows=8 loops=1)
  Sort Key: categoryid DESC NULLS LAST
  Sort Method: quicksort  Memory: 25kB
  ->  Seq Scan on categories  (cost=0.00..16.30 rows=630 width=36) (actual rows=8 loops=1)
Completion time: 2022-06-13T10:18:53.3661572-07:00

SET BABELFISH_STATISTICS PROFILE OFF
GO
```

In the following example, `SET BABELFISH_SHOWPLAN_ALL ON` instructs the server to display the query plan for the `SELECT` statement that follows. `SET BABELFISH_SHOWPLAN_ALL OFF` then stops the server from displaying the plan for any subsequent queries:

```sql
SET BABELFISH_SHOWPLAN_ALL ON
GO

SELECT CategoryID, CategoryName FROM dbo.categories ORDER BY 1 DESC
GO

QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Query Text: select CategoryID, CategoryName from dbo.categories order by 1 desc
Sort  (cost=45.59..47.17 rows=630 width=36)
  Sort Key: categoryid DESC NULLS LAST
  ->  Seq Scan on categories  (cost=0.00..16.30 rows=630 width=36)
Completion time: 2022-06-13T10:20:13.1794503-07:00
1:20
select CategoryID, CategoryName from dbo.categories order by 1 desc
1:21
SELECT        dbo.Orders.OrderID, dbo.Orders.CustomerID, dbo.Orders.EmployeeID, dbo.Orders.OrderDate, dbo.Employees.LastName, dbo.Employees.FirstName, dbo.Employees.Title
FROM            dbo.Orders LEFT OUTER JOIN
                         dbo.Employees ON dbo.Orders.EmployeeID = dbo.Employees.EmployeeID
order by dbo.Orders.EmployeeID, dbo.Orders.CustomerID, dbo.Orders.OrderID

SET BABELFISH_SHOWPLAN_ALL OFF
GO
```


## Parameters that control Babelfish explain options

You can use settings that are similar to the PostgreSQL [EXPLAIN and EXPLAIN ANALYZE statement settings](https://www.postgresql.org/docs/current/sql-explain.html) to control the type of information that is displayed with your query plan.  

You can use the parameters shown in the following table to control the type of information that's displayed by your query plan.
To query Babelfish for a list of settings and their current values, use the following command:

```sql
execute sp_babelfish_configure '%explain%';
```

| name                               | setting | short_desc                          |
| ---------------------------------- | ------- | ----------------------------------- |
| babelfishpg_tsql.explain_buffers | off | Include information on buffer usage bool |
| babelfishpg_tsql.explain_costs | on | Include information on estimated startup and total cost |
| babelfishpg_tsql.explain_format | text | Specify the output format for `EXPLAIN` plan, which can be TEXT, XML, JSON, or YAML |
| babelfishpg_tsql.explain_settings | off | Include information on configuration parameters |
| babelfishpg_tsql.explain_summary | off | Include summary information (e.g., totaled timing information) after the query plan |
| babelfishpg_tsql.explain_timing | off | Include actual startup time and time spent in each node in the output |
| babelfishpg_tsql.explain_verbose | off | Display additional information regarding the plan |
| babelfishpg_tsql.explain_wal | off | Include information on WAL record generation |

You can change the setting for these parameters using `sp_babelfish_configure`, as shown in the following example.

```sql
execute sp_babelfish_configure 'explain_verbose', 'on';
```

If you want make the setting permanent on a cluster-wide level, include the keyword _server_, as shown in the following example.

```
execute sp_babelfish_configure 'explain_verbose', 'on', 'server';
```

### Example

The following example shows a verbose version of the query plan used to execute the statement:

```sql
execute sp_babelfish_configure 'explain_verbose', 'on';
GO

SET BABELFISH_SHOWPLAN_ALL ON;
GO

SELECT dbo.Orders.OrderID, dbo.Orders.CustomerID, dbo.Orders.EmployeeID, dbo.Orders.OrderDate, dbo.Employees.LastName, dbo.Employees.FirstName, dbo.Employees.Title
FROM dbo.Orders LEFT OUTER JOIN dbo.Employees ON dbo.Orders.EmployeeID = dbo.Employees.EmployeeID
ORDER BY dbo.Orders.EmployeeID, dbo.Orders.CustomerID, dbo.Orders.OrderID
GO

QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
Query Text: SELECT dbo.Orders.OrderID, dbo.Orders.CustomerID, dbo.Orders.EmployeeID, dbo.Orders.OrderDate, dbo.Employees.LastName, dbo.Employees.FirstName, dbo.Employees.Title
FROM dbo.Orders LEFT OUTER JOIN dbo.Employees ON dbo.Orders.EmployeeID = dbo.Employees.EmployeeID
ORDER BY dbo.Orders.EmployeeID, dbo.Orders.CustomerID, dbo.Orders.OrderID

Sort  (cost=80.38..82.45 rows=830 width=118)
  Output: orders.orderid, orders.customerid, orders.employeeid, orders.orderdate, employees.lastname, employees.firstname, employees.title
  Sort Key: orders.employeeid NULLS FIRST, orders.customerid NULLS FIRST, orders.orderid NULLS FIRST
  ->  Hash Left Join  (cost=13.60..40.13 rows=830 width=118)
        Output: orders.orderid, orders.customerid, orders.employeeid, orders.orderdate, employees.lastname, employees.firstname, employees.title
        Inner Unique: true
        Hash Cond: (orders.employeeid = employees.employeeid)
        ->  Seq Scan on northwind_dbo.orders  (cost=0.00..24.30 rows=830 width=22)
              Output: orders.orderid, orders.customerid, orders.employeeid, orders.orderdate
        ->  Hash  (cost=11.60..11.60 rows=160 width=100)
              Output: employees.lastname, employees.firstname, employees.title, employees.employeeid
              ->  Seq Scan on northwind_dbo.employees  (cost=0.00..11.60 rows=160 width=100)
                    Output: employees.lastname, employees.firstname, employees.title, employees.employeeid
Completion time: 2022-06-13T10:22:02.0657336-07:00

SET BABELFISH_SHOWPLAN_ALL off;
GO

execute sp_babelfish_configure 'explain_verbose', 'off';
GO
```