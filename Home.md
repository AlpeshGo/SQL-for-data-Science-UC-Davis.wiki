# Welcome to the SQL-for-data-Science-UC-Davis wiki!
# Week-1 
This module's primary focus was to introduce the world of SQL to you and to get you started with a few simple querying techniques. Attached to this posting, are a few good, quality overviews of SQL that go into a little bit more depth than what we can cover in our lecture videos. I encourage you to check out and review one or more of these resources.

* [What is SQL and How is it Used?](https://www.thebalancecareers.com/what-is-sql-and-uses-2071909)
* [NTC Hosting: Structured Query Language (it's worth exploring this site, not just this singular posting)](https://www.ntchosting.com/encyclopedia/databases/structured-query-language/)
* [SQLite Tutorial](https://www.tutorialspoint.com/sqlite/index.htm)

# Data Modeling and ER Diagrams
We introduced ER diagrams and the concept of database modeling in this module. Naturally, these are deep topics and we barely scratched the surface in our lecture videos. I encourage you to review some of the resources below to learn more about these topics in more depth.

* [Norwalk Aberdeen: Entity-Relationship Diagrams (9 Minute YouTube Video)](https://www.youtube.com/watch?v=c0_9Y8QAstg)
* [Star Schema vs. Snowflake Schema](http://www.vertabelo.com/blog/technical-articles/data-warehouse-modeling-star-schema-vs-snowflake-schema)
* [Explain Star Schema & Snow Flake Design (5 Minute YouTube Video)](https://www.youtube.com/watch?v=KUwOcip7Zzc)
* [Data Modeling 101](http://www.agiledata.org/essays/dataModeling101.html)
* [What is Data Modeling - An Introduction for Business Analysts](http://business-analysis-excellence.com/what-is-data-modeling/)
* [Wikipedia: Data Modeling](https://en.wikipedia.org/wiki/Data_modeling)
----------------------------------------------------------------------------------------------
### Module 1 Quiz

_**Q. 1 Select the jobs below that may use SQL in their work (select all that apply).**_

* **Data Analyst**
* **Data Scientist**
* **QA Engineer**
* **Backend Developer**
* **DBA**
----------------------------------------------------------------------------------------------

_**Q. 2 How does a data scientist and DBA differ in how they use SQL?**_

* **DBAs manage the database for other users.**
* DBA’s are the only ones who merge datasets together. 
* Data scientists don’t write complex queries.
* Data scientists only query the database and don’t create tables.
----------------------------------------------------------------------------------------------

**_Q. 3 Which of the following statements are true of Entity Relationship (ER) Diagrams?_**

* **They usually are represented in a visual format.**
* **They show you the relationships between tables.**
* **They are usually a representation of a business process.**
* They only represent entities in the diagram.
* They speed up your querying time. 
* **They identify the Primary Keys**
----------------------------------------------------------------------------------------------

_**Q. 4 Select the query below that will retrieve all columns from the customers table.**_

* SELECT (*) FROM customers
* **SELECT * FROM customers**
* RETRIEVE * FROM customers
* SELECT
FirstName
,LastName
,Address
,City
,State
,ZipCode
,PhoneNumber
FROM customers
----------------------------------------------------------------------------------------------
_**Q. 5 Select the query that will retrieve only the Customer First Name, Last Name, and Company.**_
* SELECT
FirstName 
LastName 
Company
FROM customers
* SELECT
FirstName 
,LastName
 Company
FROM customers
* **SELECT **
**FirstName**
**,LastName**
**,Company**
**FROM customers**
* SELECT * FROM customers
----------------------------------------------------------------------------------------------

_**Q. 6 The ER diagram below is depicting what kind of relationship between the EMPLOYEES and CUSTOMERS tables?**_
* One-to-one
* **One-to-many**
* Many-to-one
* Many-to-many
![https://d3c33hcgiwev3.cloudfront.net/imageAssetProxy.v1/GRZWnMmPEeennA48Ffy7uA_9f7f93871411ee0036a5e3e1a549e0de_2017_11_14_14_56_19_ChinookDatabaseSchema.png_690_557_.png?expiry=1624579200000&hmac=DQMUXMAR3p1haO18NXJy6EP-uar0oJQ8JtfLJ_WrIfY](ER Diagram)

7.
Question 7
The data model depicted in the ER diagram below could be described as a _______________.


1 / 1 point

Relational Model


Transactional Model


Star Schema

Correct
See the video entitled, "Data Models, Part 3: Relational vs. Transactional Models" for more information.

8.
Question 8
When using the "CREATE TABLE" command and creating new columns for that table, which of the following statements is true?

1 / 1 point

You must  assign a data type to each column


You can create the table and then assign data types later


You must insert data into all the columns while creating the table

Correct
See the video entitled, "Creating Tables" for more information.

9.
Question 9
Look at the values in the two columns below. Based on the values in each column, which column could potentially be used as a primary key?

Column 1	Column 2
5	2
6	4
1	5
2	5
34	32
8	6
9	4
1 / 1 point

Column 1


Column 2


Column 1 OR Column 2

Correct
See the video entitled, "Creating Tables" for more information.

10.
Question 10
In order to retrieve data from a table with SQL, every SQL statement must contain?

1 / 1 point

CREATE


SELECT


WHERE


FIND

Correct
See the video entitled, "Retrieving Data with a Select Statement" for more information.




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

### Week-3 Quiz

**Question 1 Which of the following statements is true regarding subqueries?**
1 / 1 point
 * Subqueries always process the outermost query first and the work inward.
 * **Subqueries always process the innermost query first and the work outward.**
 * Subqueries will process whichever query you indicate for them to process first. 

**Question 2 If you can accomplish the same outcome with a join or a subquery, which one should you always choose?**
1 / 1 point
- a. Joins are usually faster, but subqueries can be more reliable, so it depends on your situation. 
b. Whichever one you understand better and can write faster.
c. A join because they are always faster
d. A subquery because they are always faster

**Question 3 The following diagram is a depiction of what type of join?**
1 / 1 point
a. Right Join
b. Left Join
c. Full Outer Join
- d. Inner Join

**Question 4 Select which of the following statements are true regarding inner joins. (Select all that apply) **
1 / 1 point
- a. Inner joins are one of the most popular types of joins use
- b. There is no limit to the number of table you can join with an inner join. 
- c. Performance will most likely worsen with the more joins you make
d. Inner joins retrieve all matching and nonmatching rows from a table

Question 5
**Which of the following is true regarding Aliases? (Select all that apply.) **

1 / 1 point

- An alias only exists for the duration of the query.

- Aliases are often used to make column names more readable.

- SQL aliases are used to give a table, or a column in a table, a temporary name.

Question 6
**What is wrong with the following query?**

SELECT Customers.CustomerName, Orders.OrderID
FROM LEFT JOIN ON Customers.CustomerID = Orders.CustomerID FROM Orders AND Customers
ORDER BY
CustomerName;

1 / 1 point

Column names do not have an alias 

Should be using an inner join rather than a left join

- The table name comes after the join condition

Question 7
**What is the difference between a left join and a right join? **

1 / 1 point

A right join is always used before a full outer join, whereas a left join is always used after a full outer join

- The only difference between a left and right join is the order in which the tables are relating. 

There is actually no difference between a left and a right join.

A left join always is used before a right join in a query statement

Correct
See the video entitled, "Advanced Joins: Left, Right, and Full Outer Joins" for more information.

Question 8
**If you perform a cartesian join on a table with 10 rows and a table with 20 rows, how many rows will there be in the output table?**

 1 / 1 point

20

- 200

15

10

Question 9
**Which of the following statements about Unions is true? (select all that apply)**

1 / 1 point

- Each SELECT statement within UNION must have the same number of columns

The order of the SELECTed columns in a UNION does not matter

- The UNION operator is used to combine the result-set of two or more SELECT statements

- The columns must also have similar data types

Question 10
**Data scientists need to use joins in order to: (select the best answer)**

1 / 1 point

Filter data from multiple tables.

- Retrieve data from multiple tables. 

Create new tables.
