# Welcome to the SQL-for-data-Science-UC-Davis wiki!
This course is joined by Thousands of learners and it is must for aspiring Data Scientist, like you and me.
In this Wiki I have tried to summarised the content of course, I hope this will help you in revising some theory of SQL and you can apply this to practice. Remember to practice as much as possible from W3 School, LeetCode, Hackerrank and many more such amazing practice sites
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

***

## Weelk-1 Quiz

_**Q. 1 Select the jobs below that may use SQL in their work (select all that apply).**_

* **Data Analyst**
* **Data Scientist**
* **QA Engineer**
* **Backend Developer**
* **DBA**

***

_**Q. 2 How does a data scientist and DBA differ in how they use SQL?**_

* **DBAs manage the database for other users.**
* DBA’s are the only ones who merge datasets together. 
* Data scientists don’t write complex queries.
* Data scientists only query the database and don’t create tables.

***

**_Q. 3 Which of the following statements are true of Entity Relationship (ER) Diagrams?_**

* **They usually are represented in a visual format.**
* **They show you the relationships between tables.**
* **They are usually a representation of a business process.**
* They only represent entities in the diagram.
* They speed up your querying time. 
* **They identify the Primary Keys**

***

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

***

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

***

_**Q. 6 The ER diagram below is depicting what kind of relationship between the EMPLOYEES and CUSTOMERS tables?**_
* One-to-one
* **One-to-many**
* Many-to-one
* Many-to-many

***


_**Q. 7 The data model depicted in the ER diagram below could be described as a _______________.**_
* **Relational Model**
* Transactional Model
* Star Schema

***

_**Q. 8 When using the "CREATE TABLE" command and creating new columns for that table, which of the following statements is true?**_

* **You must  assign a data type to each column**
* You can create the table and then assign data types later
* You must insert data into all the columns while creating the table

***

_**Q. 9 Look at the values in the two columns below. Based on the values in each column, which column could potentially be used as a primary key?**_

|Column 1| Column 2|
|-------:|:--------|
|5  |  2|
|6  |  4|
|1  |  5|
|2  |  5|
|34  |  32|
|8  |  6|
|9  |  4|

* **Column 1**
* Column 2
* Column 1 OR Column 2

***

_**Q. 10 In order to retrieve data from a table with SQL, every SQL statement must contain?**_

* CREATE
* **SELECT**
* WHERE
* FIND

***
# Week - 2
## SQL for Various Data Science Languages
In this class we’ve gone over relational databases and how SQL is used to retrieve data from them. However, because of the popularity and versatility of SQL, SQL is also used for many big data applications. Below are a few resources for how SQL is used with common big data and data science languages.

## SQL for R
* [SQLDF Package](https://cran.r-project.org/web/packages/sqldf/index.html)
*[Documentation](https://cran.r-project.org/web/packages/sqldf/sqldf.pdf)
* [Examples](https://www.r-bloggers.com/manipulating-data-frames-using-sqldf-a-brief-overview/)

## SQL for Spark
* [Overview](https://spark.apache.org/docs/latest/sql-programming-guide.html#overview)
* [Documentation](https://spark.apache.org/docs/latest/sql-programming-guide.html)

## SQL with Hadoop
* [Hive Overview](https://hive.apache.org/)
* [Documentation](https://cwiki.apache.org/confluence/display/Hive/LanguageManual)

## SQL for Python
* [Python-SQL Package Documentation](https://pypi.python.org/pypi/python-sql)

***

## Week - 2 Quiz

_**Q. 1 Filtering data is used to do which of the following? (select all that apply)**_
* **Helps you understand the contents of your data**
* **Reduces the strain on the client application**
* **Narrows down the results of the data. **
* **Reduce the time it takes to run the query**
* **Removes unwanted data in a calculation**

***

_**Q. 2You are doing an analysis on musicians that start with the letter “K”. Select the correct query that would retrieve only the artists whose name starts with this letter.**_
* SELECT name
FROM Artists
WHERE name IN ‘K%’;
* SELECT name
FROM Artists
WHERE name LIKE ‘%K%’;
* SELECT name
FROM Artists
WHERE name LIKE ‘%K’;
* **SELECT name**
**FROM Artists**
**WHERE name LIKE ‘K%’;**

***

_**Q. 3 A null and a zero value effectively mean the same thing. True or false?**_
* True
* **False**

***

_**Q. 4 Select all that are true regarding wildcards (Select all that apply.)**_
* Wildcards can be used for non-text data items
* **Wildcards at the end of search patterns take longer to run**
* **Wildcards take longer to run compared to a logical operator**

***

_**Q. 5 Select the statements below that ARE NOT true of the ORDER BY clause (select all that apply).**_
* It's only applied to the column names it directly precedes
* **Cannot sort by a column not retrieved**
* Can take the name of one or more columns
* **Can be anywhere in the select statement**

***

_**Q. 6 Select all of the valid math operators in SQL (select all that apply).**_
* **- (subtraction)**
* **/ (division)**
* ^ (exponents)
* **+ (addition)**
* * **(multiplication)**

***

_**Q. 7 Which of the following is an aggregate function? (select all that apply)**_

* **COUNT()**
* **MIN()**
* DISTINCT()
* **MAX()**

***

_**Q.8 Which of the following is true of GROUP BY clauses? (Select all that apply.)**_
* **NULLs will be grouped together if your Group By column contains NULLs**
* **Every column in your select statement may/can be present in a group by clause, except for aggregated calculations.**
* **GROUP BY clauses can contain multiple columns**

***
_**Q. 9 Select the true statement below.**_
* WHERE filters after the data is grouped
* **HAVING filters after the data is grouped.**

***

_**Q. 10 Which is the correct order of occurrence in a SQL statement?**_
* select, from, where, order by, having
* select, group by, from, where, having
* **select, from, where, group by, having**
* select, having, where, group by

***

# Week - 3
## SQL and Python
Python is a common language used for data science purposes. Many of you already know python or will soon be working in python. The following article goes over some of the differences in thinking between python and SQL.

[Thinking in SQL vs Thinking in Python](https://blog.modeanalytics.com/learning-python-sql/)

***

## Union and Union All

In the video lectures in this module, we discussed the Union join. However we didn’t go into detail regarding the differences between Union and Union all. Please read the following article for further explanation regarding the differences and performance of the two joins. 

[Difference Between Union and Union All - Optimal Performance Comparison](https://blog.sqlauthority.com/2009/03/11/sql-server-difference-between-union-vs-union-all-optimal-performance-comparison/)

***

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

***

### Week-3 Quiz

_**Q. 1 Which of the following statements is true regarding subqueries?**_
 * Subqueries always process the outermost query first and the work inward.
 * **Subqueries always process the innermost query first and the work outward.**
 * Subqueries will process whichever query you indicate for them to process first. 

***

_**Q. 2 If you can accomplish the same outcome with a join or a subquery, which one should you always choose?**_
* **Joins are usually faster, but subqueries can be more reliable, so it depends on your situation.**
* Whichever one you understand better and can write faster.
* A join because they are always faster
* A subquery because they are always faster

***

_**Q. 3 The following diagram is a depiction of what type of join?**_
* Right Join
* Left Join
* Full Outer Join
* **Inner Join**

***

_**Q. 4 Select which of the following statements are true regarding inner joins. (Select all that apply)**_

* **Inner joins are one of the most popular types of joins use**
* **There is no limit to the number of table you can join with an inner join.** 
* **Performance will most likely worsen with the more joins you make**
* Inner joins retrieve all matching and nonmatching rows from a table

***

_**Q. 5 Which of the following is true regarding Aliases? (Select all that apply.)**_
* **An alias only exists for the duration of the query.**
* **Aliases are often used to make column names more readable.**
* **SQL aliases are used to give a table, or a column in a table, a temporary name.**

***

_**Q. 6 What is wrong with the following query?**_
**_SELECT Customers.CustomerName, Orders.OrderID_**
**_FROM LEFT JOIN ON Customers.CustomerID = Orders.CustomerID FROM Orders AND Customers_**
**_ORDER BY_**
**_CustomerName;_**
* Column names do not have an alias 
* Should be using an inner join rather than a left join
* **The table name comes after the join condition**

***

_**Q. 7 What is the difference between a left join and a right join?**_
* A right join is always used before a full outer join, whereas a left join is always used after a full outer join
* **The only difference between a left and right join is the order in which the tables are relating.** 
* There is actually no difference between a left and a right join.
* A left join always is used before a right join in a query statement

***

_**Q. 8 If you perform a cartesian join on a table with 10 rows and a table with 20 rows, how many rows will there be in the output table?**_
* 20
* **200**
* 15
* 10

***

**Q. 9 Which of the following statements about Unions is true? (select all that apply)**
* **Each SELECT statement within UNION must have the same number of columns**
* The order of the SELECTed columns in a UNION does not matter
* **The UNION operator is used to combine the result-set of two or more SELECT statements**
* **The columns must also have similar data types**

***

_**Q. 10 Data scientists need to use joins in order to: (select the best answer)**_
* Filter data from multiple tables.
* **Retrieve data from multiple tables.** 
* Create new tables.

***
# Week -4 
## Additional SQL Resources to Explore
Haven’t had enough SQL? Or do you want to keep practicing to improve your skills? SQL puzzles are a great way to do this! Below is one of my favorite resources for practicing SQL Puzzles. I use it all the time.

[SQL Authority: SQL Puzzles](https://blog.sqlauthority.com/category/sql-puzzle/)

In addition, many of you may be taking this class with a desire to get a new job or position. Below is a resource that includes quizzes and is recommended by many recruiters to practice SQL for a data science interview.

[SQLZOO](http://sqlzoo.net/)

***
## Week- 4 Quiz:
_**Q.1 Which of the following are supported in SQL when dealing with strings? (Select all that apply)**_
* **Upper**
* **Lower**
* **Substring**
* **Trim**
* **Concatenate**

***

_**Q. 2 What will the result of the following statement be?**_

_**SELECT SUBSTR('You are beautiful.', 3)**_

* This will return an error
* **u are beautiful.**
* beautiful.
* You are beautiful.

***
_**Q.3 What are the results of the following query?**_

_**select * orders**_
_**where order_date = ‘2017-07-15’**_
_**Additional information:**_

_**Orders = integer**_
_**Order_date = datetime**_

* **You won't get any results.(This query is missing a from statement, so it won't know where to pull the orders from and you'll get an error. See the videos entitled, "Working with Text Strings" and "Working with Date and Time Strings" for more information.)**
* You will get all the orders with an order date of 2017-07-15.
* You will get all of the orders.

***
_**Q. 4 Case statements can only be used for which of the following statements (select all that apply)?**_
* **Update**
* **Insert**
* **Select**
* **Delete**

***

_**Q. 5 Which of the following is FALSE regarding views?**_
* **Views will remain after the database connection has ended**
* Views are stored in a query
* Views can be used to encapsulate queries

***

_**Q. 6 You are only allowed to have one condition in a case statement. True or false?**_
* True
* **False**

***

**Q. 7 Select the correct SQL syntax for creating a view.**

* INSERT VIEW customers AS
Select * 
FROM customers
WHERE Name LIKE '%I'

* CREATE VIEW AS
SELECT * 
FROM customers
WHERE Name LIKE '%I'

* **CREATE VIEW**
**customers AS**
**SELECT** *
**FROM customers**
**WHERE Name LIKE '%I'**

***
_**Q. 8 Profiling data is helpful for which of the following? (Select all that apply)**_
* Joining tables together
* **Understanding your data**
* **Filter out unwanted data elements**

***

_**Q. 9 What is the most important step before beginning to write queries?**_
* Deciding what should be done on the client application vs the RDMS
* **Understanding your data**
* Deciding what tables you want to join

***

_**Q. 10 When debugging a query, what should you always remember to do first?**_
* Make sure you didn’t miss any commas.
* Start by examining the joins
* Start with the inner most query
* **Start simple and break it down first**

### _**Note:** The content is taken from the SQL for Data Science course by UC DAVIS from Coursera. The Practice Coding assessment will be uploaded soon._