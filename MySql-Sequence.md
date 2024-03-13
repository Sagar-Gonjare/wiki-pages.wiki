## Sequences in MySQL
>*  MySQL does not have a built-in sequence feature but provides an alternative in the form of the AUTO_INCREMENT column, which serves a similar purpose.
>*  In MySQL, the AUTO_INCREMENT attribute is used to automatically generate unique integer values for a column. 
>*  By default, this sequence begins with an initial value of 1 and increments by 1 for each new row that is added.

## Purpose of Sequences
> * A sequence in MySQL is an arrangement of integers generated in the ascending order (1, 2, 3, and so on) on specific demand. 
> * Sequences are used in databases to generate unique numbers. Many applications require each row of a table to contain a distinct value.
> * such as student roll number in student_table, employee numbers in HR, customer ID in cutsomer_management_table, etc. 
> * To fulfill this type of arrangement, we use sequences that provide an easy way to generate them.

## Using AUTO_INCREMENT in MySQL
1. Define a Table: First, create a table with a column that we want to auto-increment. Typically, this would be a primary key column.


CREATE TABLE example_table (
    id INT PRIMARY KEY,
    name VARCHAR(50)
);


2. AUTO_INCREMENT Attribute: By adding the AUTO_INCREMENT attribute to a column, MySQL automatically generates a unique value for each new row inserted into the table. It increments the value based on the highest existing value in the column.


CREATE TABLE example_table (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(50)
);

Create Sequence Using AUTO_INCREMENT The simplest way for creating a sequence in mySql is by defining the column as AUTO_INCREMENT during table creation, which should be a primary key column.
We can create only one AUTO_INCREMENT column in each table, and the data type of this column is an integer. 3.The AUTO_INCREMENT column should also have either PRIMARY or UNIQUE KEY indexing. 4.The AUTO_INCREMENT column must contain NOT NULL However, MySQL automatically adds the NOT NULL constraint to the column implicitly when we set the column as an AUTO_INCREMENT attribute.