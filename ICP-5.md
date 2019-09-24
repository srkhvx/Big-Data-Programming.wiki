# Big Data Programming Hadoop/Spar

## Introduction
We had to learn how to work in "Sqoop" .
We were supposed to do following tasks that were involved in the ICP-5.

### Import and Export from Sqoop (Mysql) to Hadoop
### Import and Export from Sqoop (Mysql) to Hive
### Apply statistical query on the table

## 1. Creating an SQL Table
Cloudera has Sqoop already installed in it.
We use the below command to enter into MYSQL.

### start mysql-u root -pcloudera

Now we create an SQL table. This SQL table becomes available in our database. There are some default databases present in Sqoop. You can create a new database and use it to store new tables.
We make a new database using the following command.

### create database db1;

db1 is the name of the database.

In order to visualize the databases use the following command.

### show databases;
![](https://user-images.githubusercontent.com/44099157/65454640-2e0b2680-de0b-11e9-8a13-b4c5aa5597c9.JPG)

The screenshot below shows how to make an SQL table.
![](https://user-images.githubusercontent.com/44099157/65454107-1a12f500-de0a-11e9-94d1-18ffd1e7c2ba.JPG)

After creating the table we now insert some values into it.
The screenshot shows the data entry in the table.
![](https://user-images.githubusercontent.com/44099157/65454112-1a12f500-de0a-11e9-9d9b-8cb8cb603e6e.JPG)

## 2. Data from SQL to Hadoop
Following command is used to export from SQL to hadoop.

### sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table employee --m 1
![](https://user-images.githubusercontent.com/44099157/65454118-1aab8b80-de0a-11e9-95da-ed9217f239b8.JPG)


![](https://user-images.githubusercontent.com/44099157/65454111-1a12f500-de0a-11e9-9332-7985e040cf33.JPG)

## 3. From Hadoop to SQL
Following command is used to transfer from Hadoop to SQL

### sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table employee_1 --export-dir employee/part-m-00000

![](https://user-images.githubusercontent.com/44099157/65454109-1a12f500-de0a-11e9-91d7-6888fb514d81.JPG)


## 4. From SQL to Hive
In order to transfer table from SQL to hive we first have to create a table in hive. After that use the following command to export from SQL to hive.

### LOAD DATA INPATH 'employee/' INTO TABLE EMP_NEW;

![](https://user-images.githubusercontent.com/44099157/65454119-1aab8b80-de0a-11e9-8d3e-fe44be38f386.JPG)

## 5. From Hive to SQL
Exporting data from hive to SQL can be done by creating an empty SQL table and then using the following command to transfer the table data.

### sqoop export --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table new_emp --export-dir /user/hive/warehouse/emp -m 1

![](https://user-images.githubusercontent.com/44099157/65456620-539a2f00-de0f-11e9-950e-0a7bd0f83cf6.JPG)

![](https://github.com/srkhvx/Big-Data-Programming/blob/master/Our%20Table.PNG)

## 6. Statistical Query
In order to make a statistical query I am using the query of word count. For word count I have downloaded the dataset of shakespear.txt. After that I have created an SQL table and imported the data in the table.

### create table shakes(line VARCHAR(10000));

### load data local infile '/home/cloudera/Downloads/shakespeare.txt' into table shakes;

![](https://github.com/srkhvx/Big-Data-Programming/blob/master/changeshake123.jpg)

After making the table export the table to hive. For that we have to export it to Hadoop and after that from hadoop to hive.

### load data inpath 'shakes/' into table shakeshive;

![](https://github.com/srkhvx/Big-Data-Programming/blob/master/shakesagain.jpg)

![](https://github.com/srkhvx/Big-Data-Programming/blob/master/chakes.jpg)

After making the hive table use the following query for word count.

### create table shakes_count as select word, count(1) as from (select explode(split(line, ' ')) as word from shakeshive) w group by word order by word;

![](https://github.com/srkhvx/Big-Data-Programming/blob/master/shakeshive.jpg)


The result:

![](https://github.com/srkhvx/Big-Data-Programming/blob/master/shakescount.jpg)