# **Overview**
Apache Cassandra is a free and open-source, distributed, wide column store, NoSQL database management system designed to handle large amounts of data across many commodity servers, providing high availability with no single point of failure
# **Installation Procedure**
Download Python 2.7.X (https://www.python.org/downloads/release/python-2717/)
Install Python and during installation select Entire python paths
Download Cassandra Version 3.11.6 or latest (http://cassandra.apache.org/download/)
Extract it in you localsystem, i.e., C Drive
Add envrionemnt variable CASSANDRA_HOME with value "C:\apache-cassandra-3.11.6"
Navigate to "C:\apache-cassandra-3.11.6\bin" folder
Open command terminal window as administratior, navigate to "C:\apache-cassandra-3.11.6\bin" and Type "cassandra.bat -f" for starting cassandra server on localhost
Wait for server to initialize completely for atleast 3 - 5 minutes
open new terminal windows navigate to "C:\apache-cassandra-3.11.6\bin" and type "cqlsh"
# **Namespace creation and using :**
CREATE KEYSPACE AHAMEDRAZI WITH REPLICATION={'class':'SimpleStrategy','replication_factor':1};
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/KEYSPACECREATED-2.PNG)
# **creating table and displaying empty table:**
// creating table drop table if exists employeesnormal;

CREATE TABLE employeesnormal (employee_id int,department text,last_name text,years_with_company int,hire_date date, job_title text,salary int,manager_id int,PRIMARY KEY(employee_id));
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/TABLECREATED-3.PNG)
# **populating table with employees data**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/VALUESINSERTED.PNG)
# **1.List the empID,ename,jobtitle,and hiredate of employee from the employee table.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/QUERY-1.PNG)
# **2.List the name,salary of the employees who are clerks.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/QUERY-2.PNG)
# **3.List the name,job,salary of every employee joined on ‘february18,2000’,**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/QUERY-3.PNG)
# **4.List name and annual salary of all the employees.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/QUERY-4.PNG)
# **5.Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/QUERY-5.PNG)
# **BONUS:**
# **CREATING EMPLOYEES TABLE And DISPLAY EMPTY TABLE :**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/BONUSTABLE.PNG)
# **copying employees.csv data into employee table using copy command.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/BONUSTABLEPOPULATED.PNG)
# **1-List the empID,ename,jobtitle,and hiredate of employee from the employee table.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/BONUSQUERY-1.PNG)
# **2.List the name,salary of the employees who are clerks.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/BONUSQUERY-2.PNG)
# **3-List the name,job,salary of every employee joined on ‘february18,2000’,**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/BONUSQUERY-3.PNG)
# **4-List name and annual salary of all the employees.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/BONUSQUERY-4.PNG)
# **5-Display employees’ names, salary and manager values of those employees whose salary is 45000 from EMP table using SELECT statement.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/BONUSQUERY-5.PNG)
# **last name Starting with j,s,g and count.**
![](https://github.com/pranithakarumanchi99/BDP/blob/master/icp7/documentation/bonus-part-2.PNG)