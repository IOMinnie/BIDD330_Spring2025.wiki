# Perform Advanced SQL Server Quiz
## Restore database
Restore database using a .bacpac file in Microsoft SQL Server Management Studio. After connecting to the SQL Server, right-click on Databases. Choose “Import Data-tier Application” option and locate the .bacpac file to import.

![image](https://github.com/user-attachments/assets/37e8c6be-8281-4559-b377-cbfd91a8f93f)

**Figure 1:** The “Restore Database” feature only work when you’re connected to a local server. On an online SQL Server, you’ll need to use Import Data-tier Application in order to browse directories from your computer.

![image](https://github.com/user-attachments/assets/2d7e5c5b-72a2-4d16-af1b-706e11e2ff16)

**Figure 2:** When restoring the backup file, you can name what the restored database. If it already exists, you need to delete it off the server to use the name again. Otherwise, use a different name.

## Quiz 1
**Step 1:** joins the orders with customers using an inner join
> SELECT 
>     c.first_name,
>     c.last_name,
> 	o.order_details
> FROM Customers c
> INNER JOIN Orders o ON c.id = o.cust_id

**Step 2:** sum the total amount spent by each customers
> SELECT 
>     c.first_name,
>     c.last_name,
> 	o.order_details,
>     SUM(o.order_cost) AS total_spent
> FROM Customers c
> INNER JOIN Orders o ON c.id = o.cust_id
> GROUP BY c.first_name, c.last_name, o.order_details

**Step 3:** find the % total spent (order cost / Sum(Order cost) by cusomter)
> SELECT 
>     c.first_name,
>     c.last_name,
> 	o.order_details,
>     SUM(o.order_cost) AS total_spent,
>     (SUM(o.order_cost) * 100.0) / (SELECT SUM(order_cost) FROM Orders) AS percent_total_spent
> FROM Customers c
> INNER JOIN Orders o ON c.id = o.cust_id
> GROUP BY c.first_name, c.last_name, o.order_details
> ORDER BY total_spent DESC;

**Step 4:** round(*100)
> SELECT 
>     c.first_name,
>     c.last_name,
> 	o.order_details,
>     SUM(o.order_cost) AS total_spent,
>     ROUND((SUM(o.order_cost) * 100.0) / (SELECT SUM(order_cost) FROM Orders), 2) AS percent_total_spent
> FROM Customers c
> INNER JOIN Orders o ON c.id = o.cust_id
> GROUP BY c.first_name, c.last_name, o.order_details
> ORDER BY total_spent DESC;


The expected output from the quiz is:
![image](https://github.com/user-attachments/assets/d08df7f4-cb57-46b4-8a0f-72d2eaf2ab24)

 
As such, the script has been tweaked slightly so that it won’t group by order_details.
> SELECT 
>     c.first_name,
>     c.last_name,
>     o.order_details,
>     ROUND((o.order_cost * 100.0) / customer_total.total_spent, 0) AS percent_total_spent
> FROM Orders o
> INNER JOIN Customers c ON o.cust_id = c.id
> INNER JOIN (
>     -- Calculate total spent per customer
>     SELECT cust_id, SUM(order_cost) AS total_spent
>     FROM Orders
>     GROUP BY cust_id
> ) customer_total ON o.cust_id = customer_total.cust_id
> ORDER BY c.first_name, c.last_name, percent_total_spent DESC;

## Quiz 2
**Part 1:** White a query to identify new users or MIN()
> SELECT 
>     user_id, 
>     MIN(time_id) AS new_user_start_date
> FROM fact_events
> GROUP BY user_id
> ORDER BY user_id asc;

**Part 2:** Write a Sub Query to identify existing users
> SELECT 
>     MONTH(new_user_start_date) AS month, 
>     COUNT(user_id) AS new_users
> FROM (
>     -- Subquery: Identify new users and their first event date
>     SELECT user_id, MIN(time_id) AS new_user_start_date
>     FROM fact_events
>     GROUP BY user_id
> ) AS new_users_subquery
> GROUP BY MONTH(new_user_start_date)
> ORDER BY month;

**Part 3:** Make both of them CTE's (Should be ran together 3 & 4)
> WITH NewUsersCTE AS (
>     -- Identify new users per month
>     SELECT 
>         MONTH(MIN(time_id)) AS month, 
>         COUNT(user_id) AS new_users
>     FROM fact_events
>     GROUP BY user_id
> ),
> PercentageChangeCTE AS (
>     -- Calculate share of new users and percentage change
>     SELECT 
>         month, 
>         CASE 
>             WHEN new_users > 0 THEN 1 
>             ELSE 0 
>         END AS share_new_users,
>         CASE 
>             WHEN LAG(new_users) OVER (ORDER BY month) IS NULL THEN 0
>             ELSE 1
>         END AS Percentage_Change
>     FROM NewUsersCTE
> )
> SELECT month, share_new_users, Percentage_Change
> FROM PercentageChangeCTE
> ORDER BY month;

**Part 4:** Expected output as follows:
![image](https://github.com/user-attachments/assets/d3a53d7c-fb14-4801-8dfb-4428bcf233dd)

 
As such, part 3 script has been tweaked as follows:
> WITH NewUsersCTE AS (
>     -- Identify new users and their first event date
>     SELECT 
>         user_id, 
>         MIN(time_id) AS new_user_start_date
>     FROM fact_events
>     GROUP BY user_id
> ),
> MonthlyNewUsersCTE AS (
>     -- Count new users per month
>     SELECT 
>         MONTH(new_user_start_date) AS month, 
>         COUNT(user_id) AS new_users
>     FROM NewUsersCTE
>     GROUP BY MONTH(new_user_start_date)
> ),
> PercentageChangeCTE AS (
>     -- Calculate share of new users and percentage change
>     SELECT 
>         month, 
>         CASE 
>             WHEN new_users > 0 THEN 1 
>             ELSE 0 
>         END AS share_new_users,
>         CASE 
>             WHEN LAG(new_users) OVER (ORDER BY month) IS NULL THEN 0
>             ELSE 1
>         END AS Percentage_Change
>     FROM MonthlyNewUsersCTE
> )
> SELECT month, share_new_users, Percentage_Change
> FROM PercentageChangeCTE
> ORDER BY month;


# Building Advanced Power BI Dashboard
Adjust navigation’s buttons to accommodate new Worldwide page

The navigation menu’s buttons now lead to 3 different bookmark views:

![image](https://github.com/user-attachments/assets/5f6bc3bc-60a7-4ef3-a6bb-c8d152702194)

**House icon:** Leads to the “Home” page that shows Top 5 data (HW04_Top5)

**Human & Gear icon:** Leads to Admin page that shows administrative metrics. (HW01_Admin)

**World icon:** Show the worldwide data charts (HW07_Worldwide).




## Create the following measures in respective Measures tables
_#Measures_FactUnemployment_

> FactCovid_Unemployment_Claims_Total = 
> var TotalUnemploy = 
> CALCULATE(
>     SUM('vFactUnemployment'[Initial Claims])
>     ,  FILTER ( 'vDimState', vDimState[State] <> "BLANK") -- data cleaning
>     )
> RETURN IF(TotalUnemploy = BLANK(),0,TotalUnemploy) --error handling

> FactUnemployment_Claims_Total = 
> VAR USA = CALCULATE(
>     Sum(vFactUnemployment[Initial Claims])
> )
> RETURN IF(USA = BLANK(),0,USA)

> FactUnemployment_Claims_Total_US = 
> CALCULATE(SUMX(vFactUnemployment,[FactCovid_Unemployment_Claims_Total])
>    ,  FILTER ( 'vDimState', 'vDimState'[state] = "United States") 
>    ,  FILTER ( 'vDimState', 'vDimState'[state] <> "blank") 
> )

> FactCovid_Cases_FactUnemployment_Claims % = 
> DIVIDE('#Measures_Worldwide'[FactCovid_Confirmed_Worldwide],'#Measures_FactUnemployment'[FactCovid_Unemployment_Claims_Total])

_#Measures_Worldwide_

> FactCovid_Confirmed_Worldwide = 
> CALCULATE(
>    MAX(vw_Fact_Covid_2023[Confirmed])
>    ,  FILTER ( vDimCountry, vDimCountry[Country] <> "Worldwide")
>     )

> FactCovid_Deaths_Worldwide = 
> CALCULATE(
>     MAX(vw_Fact_Covid_2023[Deaths])
>     )

> FactCovid_Death_Rate = 
> DIVIDE('#Measures_Worldwide'[FactCovid_Deaths_Worldwide],'#Measures_Worldwide'[FactCovid_Confirmed_Worldwide])

> FactCovid_Confirmed_US = 
> CALCULATE(
>     MAX('vw_Fact_Covid_2023'[Confirmed])
>    ,  vDimCountry[Country] = "United States"
>     )

## Create Top 10, time trend, and drill-through
Create a table that display the Confirmed Cases, Deaths, and Death Rate by Country.

![image](https://github.com/user-attachments/assets/1fd1b280-64d7-4749-9635-13ab956764c0)

**Figure 3:** You can right-click on the column in the Visualization panel to set a conditional format to show bar colors.

![image](https://github.com/user-attachments/assets/d95d118e-b386-416a-a313-6225d319e30f)

**Figure 4:** Show a time trend of the Confirmed Cases vs. Unemployment Claims during the Covid-19 years.

![image](https://github.com/user-attachments/assets/8b11c0d5-3edc-4de2-b167-89a86a8a270e)
 
**Figure 5:** Drill through page display details information. Viewer can right-click on the Top 10 chart to drill-through the data point.
