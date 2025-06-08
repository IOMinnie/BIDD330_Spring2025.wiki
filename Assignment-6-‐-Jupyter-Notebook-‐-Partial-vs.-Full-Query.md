# Import the libraries
Create a new python file and import the libraries using the following script:
`import pyodbc`
`import pandas as pd`
`from sqlalchemy import create_engine`
`import matplotlib.pyplot as plt`
`import warnings`
`warnings.filterwarnings("ignore", category=DeprecationWarning)`

# Partial vs. Full Query
Connect to the SQL Server database using the following credentials:
> Server: uwc-studentsql.continuum.uw.edu\uwcbiddsql
> 
> Database: Black_Unemployment
> 
> User Name: ***
> 
> Password: ***

Write 2 queries from the same database. One will be partial query that select the top 1000000 rows (all columns) from the table [Raw_BingCovid] and one that select everything. The latter query will likely take some time to finish due to the massive size of the table.

![image](https://github.com/user-attachments/assets/d64e8cd3-5092-4365-8db4-e52c36ea776a)

**Figure 1:** The above partial query was running for 1000000 rows. But after 30 seconds of running, the notebook froze. As such, the process was stopped mid-way through. The second full query didn’t get executed fully either.

The next script will query 3 selected columns from the table: id, confirmed, deaths.

![image](https://github.com/user-attachments/assets/8f4096ae-ea2b-40fe-aecf-336b8198ed4e)

**Figure 2:** Lesson learned from previous test query, this time the query will only select the top 1000 rows to speed up the process.

This next script will query data with a condition. It will return the top 1000 rows with all columns where the deaths count is 0.

![image](https://github.com/user-attachments/assets/ebd4122e-ce7b-4d26-a624-477bd3207019)

**Figure 3:** The conditional statement “where deaths=0” will make the query only return rows that fit the condition.
