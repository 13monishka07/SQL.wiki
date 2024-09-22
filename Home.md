**SQL**: SQL Stands for Structured Query Language. SQL is a Standard language for storing, manipulating and retrieving data in database.

### **What can SQL do?**
* SQL can execute Queries against database.
* SQL can retrieve data from the database.
* SQL can insert records in the database.
* SQL can update records in the database.
* SQL can delete records in the database.
* SQL can create new databases.

### Some of The Most Important SQL Commands

* **SELECT** - extracts data from a database
* **UPDATE** - updates data in a database
* **DELETE** - deletes data from a database
* ****INSERT INTO**** - inserts new data into a database
* **CREATE DATABASE** - creates a new database
* **ALTER DATABASE** - modifies a database
* **CREATE TABLE** - creates a new table
* **ALTER TABLE** - modifies a table
* **DROP TABLE** - deletes a table
* **CREATE INDEX** - creates an index (search key)
* **DROP INDEX** - deletes an index

# **Queries**

###  **Select all records from the Customer table:**
* Select * from Customer;

### **Return data from the Customer table:**
* **Syntax:** SELECT column1, column2, ... FROM table_name;
* Select Customer_Name, city from Customer;

***

**Select Distinct Statement:** The Select Distinct statement is used to return only distinct(different) values.

### Select all different countries from the "Customer" table:
**Syntax:** SELECT DISTINCT column1, column2, ... FROM table_name;
* Select Distinct countries from Customer;

***
**Where Clause:** where clause is used to filter records. It is used to extract only those record that fulfill a specified condition.

### Select all customers from Mexico:
* **Syntax:** SELECT column1, column2, ... FROM table_name WHERE condition;
* Select * from customer where country='Mexico';

### Text Field v/s Numeric Field
* SQL requires single quotes around text values(most of the database system will also allow double quotes). however, numeric fields should not enclosed in quotes.

### Operators in the Where Clause:

* **=:**Equal 
* **>:** Greater than 
* **<:** Less than
* **>=:** Greater than or equal
* **<=:** Less than or equal
* **<>:** Not equal. Note: In some versions of SQL this operator may be written as != 
* **BETWEEN:** Between a certain range 
* **LIKE:** Search for a pattern 
* **IN:** To specify multiple possible values for a column


***


**order by:** The order by keyword is used to sort the result-set in ascending or descending order.

### Sort the products by price:
* **Syntax:** SELECT column1, column2, ... FROM table_name ORDER BY column1, column2, ... ASC|DESC;
* Select * from products order by price ASC


***
**AND Operator:** The SQL AND operator is used to filter record based on more than one condition.

### Select all customers from Spain that starts with the letter 'G':
* **Syntax:** SELECT column1, column2, ... FROM table_name WHERE condition1 AND condition2 AND condition3 ...;
* Select * from customers where country = 'Spain' AND country_name like 'G%';

**OR Operator:** The SQL OR operator is used to filter record based on more than one condition.

### Select all customers from Germany or Spain:
* **Syntax:** SELECT column1, column2, ... FROM table_name WHERE condition1 OR condition2 OR condition3 ...;
* Select * from customers where country = 'Germany' OR country = 'Spain';

**AND v/s OR**
* **AND:** The AND operator display records if all the conditions are true.
* **OR:** The OR operator display records if any of the condition are true.

***



