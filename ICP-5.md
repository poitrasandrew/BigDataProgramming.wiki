# Lesson_5 
Lesson_5 ICP 
Name: Andrew Poitras 
email: ap3h7@mail.umkc.edu 
Description: 
1. 
I began by following the lecture to create a table in mysql and import it into hdfs through sqoop then export it from hdfs to mysql. 
1-1. I started mysql and created a database named db1 to put my table into. 
Query: 

1-2. I then created a table called acad and inserted values into it and displayed the table to make sure that it worked. Query+Result: 

1-3. I then imported acad into hdfs and displayed it to make sure that it worked. 
Query:
Result: 
1-4. I then practiced by exporting acad back to mysql Query: 

2. For part 2 I had to create a table with an hql script and run some queries on it. 
2-1. I ran the hql script in hive and created the table Query:
Result: 

2-2. I then created a simple table called emp and loaded the data from acad from question 1 into it. 
Queries+Results:


2-3. Then I made a new table in mysql that matched emp called newEmp and exported emp into it and viewed newEmp to make sure that it worked. 
Queries: 
Results: 

3. For part 3 I used the dividends.csv data and imported it into a hive table. 
3-1. I created a hive table called dividends and loaded dividends.csv into it. 
Query:

3-2. I then exported this table into mysql to run queries from there. I started this by making a similar table in mysql and then exporting into there. 
Queries: 
Results: 

3-3. I chose to run a query that grouped the data by dividend and ordered by dividend descending to see what dates had the highest dividends and when the dividends would change. 
Query+Results:
