## Welcome to the SQL-for-data-Science-UC-Davis wiki!
## SQL Join vs Subquery

### What are Joins?

A join is a query that combines records from two or more tables. A join will be performed whenever multiple tables appear in the FROM clause of the query. The select list of the query can select any columns from any of these tables. If join condition is omitted or invalid then a Cartesian product is formed. If any two of these tables have a column name in common, then must qualify these columns throughout the query with table or table alias names to avoid ambiguity. Most join queries contain at least one join condition, either in the FROM clause or in the WHERE clause.

### What is Subquery?

A Subquery or Inner query or Nested query is a query within SQL query and embedded within the WHERE clause. A Subquery is a SELECT statement that is embedded in a clause of another SQL statement. They can be very useful to select rows from a table with a condition that depends on the data in the same or another table. A Subquery is used to return data that will be used in the main query as a condition to further restrict the data to be retrieved. The subquery can be placed in the following SQL clauses they are WHERE clause, HAVING clause, FROM clause.

### Advantages Of Joins:
- The advantage of a join includes that it executes faster.
- The retrieval time of the query using joins almost always will be faster than that of a subquery.
- By using joins, you can maximize the calculation burden on the database i.e., instead of multiple queries using one join query. This means you can make better use of the database’s abilities to search through, filter, sort, etc.

### Disadvantages Of Joins:

- Disadvantage of using joins includes that they are not as easy to read as subqueries.
- More joins in a query means the database server has to do more work, which means that it is more time consuming process to retrieve data
- As there are different types of joins, it can be confusing as to which join is the appropriate type of join to use to yield the correct desired result set.
- Joins cannot be avoided when retrieving data from a normalized database, but it is important that joins are performed correctly, as incorrect joins can result in serious performance degradation and inaccurate query results.

### Advantages Of Subquery:

- Subqueries divide the complex query into isolated parts so that a complex query can be broken down into a series of logical steps.
- It is easy to understand and code maintenance is also at ease.
- Subqueries allow you to use the results of another query in the outer query.
- In some cases, subqueries can replace complex joins and unions.

### Disadvantages of Subquery:

- The optimizer is more mature for MYSQL for joins than for subqueries, so in many cases a statement that uses a subquery can be executed more efficiently if you rewrite it as join.
- We cannot modify a table and select from the same table within a subquery in the same SQL statement.

### Conclusion :
A subquery is easier to write, but a joint might be better optimized by the server. For example a Left Outer join typically works faster because servers optimize it.

Week-3 Quiz
Question 1
Which of the following statements is true regarding subqueries?

1 / 1 point

Subqueries always process the outermost query first and the work inward.


Subqueries always process the innermost query first and the work outward.


Subqueries will process whichever query you indicate for them to process first. 

Correct
See the videos on subqueries in the module for more information.

2.
Question 2
If you can accomplish the same outcome with a join or a subquery, which one should you always choose?

1 / 1 point

Joins are usually faster, but subqueries can be more reliable, so it depends on your situation. 


Whichever one you understand better and can write faster.


A join because they are always faster


A subquery because they are always faster

Correct
See the videos on subqueries in the module for more information.

3.
Question 3
The following diagram is a depiction of what type of join?


1 / 1 point

Right Join


Left Join


Full Outer Join


Inner Join

Correct
See the videos entitled, "Inner Joins" and "Advanced Joins" for more information.

4.
Question 4
Select which of the following statements are true regarding inner joins. (Select all that apply) 

1 / 1 point

Inner joins are one of the most popular types of joins use

Correct
See the video entitled, "Inner Joins" for more information.


There is no limit to the number of table you can join with an inner join. 

Correct
See the video entitled, "Inner Joins" for more information.


Performance will most likely worsen with the more joins you make

Correct
See the video entitled, "Inner Joins" for more information.


Inner joins retrieve all matching and nonmatching rows from a table

5.
Question 5
Which of the following is true regarding Aliases? (Select all that apply.) 

1 / 1 point

An alias only exists for the duration of the query.

Correct
See the video entitled, "Aliases and Self Joins" for more information.


Aliases are often used to make column names more readable.

Correct
See the video entitled, "Aliases and Self Joins" for more information.


SQL aliases are used to give a table, or a column in a table, a temporary name.

Correct
See the video entitled, "Aliases and Self Joins" for more information.

6.
Question 6
What is wrong with the following query?

54321
SELECT Customers.CustomerName, Orders.OrderID
FROM LEFT JOIN ON Customers.CustomerID = Orders.CustomerID FROM Orders AND Customers
ORDER BY
CustomerName;

1 / 1 point

Column names do not have an alias 


Should be using an inner join rather than a left join


The table name comes after the join condition

Correct
See the videos entitled, "Inner Joins" and "Advanced Joins" for more information.

7.
Question 7
What is the difference between a left join and a right join? 

1 / 1 point

A right join is always used before a full outer join, whereas a left join is always used after a full outer join


The only difference between a left and right join is the order in which the tables are relating. 


There is actually no difference between a left and a right join.


A left join always is used before a right join in a query statement

Correct
See the video entitled, "Advanced Joins: Left, Right, and Full Outer Joins" for more information.

8.
Question 8
If you perform a cartesian join on a table with 10 rows and a table with 20 rows, how many rows will there be in the output table?

 

1 / 1 point

20


200


15


10

Correct
See the video entitled, "Cartesian (Cross) Joins" for more information.

9.
Question 9
Which of the following statements about Unions is true? (select all that apply)

1 / 1 point

Each SELECT statement within UNION must have the same number of columns

Correct
See the video entitled, "Unions" for more information.


The order of the SELECTed columns in a UNION does not matter


The UNION operator is used to combine the result-set of two or more SELECT statements

Correct
See the video entitled, "Unions" for more information.


The columns must also have similar data types

Correct
See the video entitled, "Unions" for more information.

10.
Question 10
Data scientists need to use joins in order to: (select the best answer)

1 / 1 point

Filter data from multiple tables.


Retrieve data from multiple tables. 


Create new tables.

Correct
See any of the videos on Joins in this module for more information.