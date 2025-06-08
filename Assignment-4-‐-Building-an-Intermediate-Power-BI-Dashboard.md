# Edit Data Source(s)
In assignment 1, the dashboard is connected to raw data table. In this assignment, the dashboard will use Views instead. Right-click on a table in the Data panel and select Edit Query.

![image](https://github.com/user-attachments/assets/5ed1deac-9f70-482e-a882-e9adc41179c5)

**Figure 1:** You can right-click on a table or hover to a table and click on the 3 dots to bring up the pop up.

Click on a table on the Queries panel on the left to select the table you want to edit. On the Properties panel on the right, click the gear icon next to Navigation to bring up the resource navigation. Select the corresponding View of the table to switch the navigation. In Figure 2 below, I’ll need to switch from [DimDate] to [vDimDate]. Do the same for all other tables except for [vw_Fact_Covid_2023] because it was already a view table.

![image](https://github.com/user-attachments/assets/78b79cd5-02e5-450a-8f93-72c2bdeb9523)

**Figure 2:** After selecting [vDimDate], hit OK. Then, you can proceed to rename the table to [vDimDate] or leave the same name.

Once done, go to File  Close & Apply. The charts will now refreshed to be using the data from the new Views-version tables. If there’s no significant changes to the columns in these tables (there shouldn’t be any), charts will refresh just fine. If in-used columns are missing or changed, you might see broken charts. Just go ahead and reconnect the charts to the new corresponding columns.

# Adding Navigation Panel
A navigation panel allows you to switch pages. Start by adding a rectangular shape to make the “panel”.

![image](https://github.com/user-attachments/assets/701cae57-14f7-4ca3-a54f-895be26ca009)

**Figure 3:** There are many shapes of rectangle to choose. A rectangle with corners look nice if you plan to leave some gaps at the top and bottom of the page.


After creating the panel, you can add buttons on top. Choose either to make the buttons icon-only, text-only, or both.

![image](https://github.com/user-attachments/assets/e5907572-5038-4dc4-a93a-7908af53f982)

**Figure 4:** To be accessibility inclusive, it’s best to have both icon and text if it’s not intuitive. Tooltip helps but it’s not too straight forward. You can add actions to button so that it navigate to pages, or to bookmark views. 


# Create FactCovid and FactUnemployment Measures
Create 2 new measure tables for FactCovid and FactUnemployment, then create respective measures as follows:

`Fact_Confirmed = 
CALCULATE(
    SUM('vw_Fact_Covid_2023'[Confirmed])
    ,  FILTER ( vDimState, vDimState[State] <>  "BLANK")
    , FILTER(vDimDate, vDimDate[TheDate])
    )`

`Fact_Deaths = 
CALCULATE(
    SUM('vw_Fact_Covid_2023'[Deaths])
    ,  FILTER ( 'vDimState', vDimState[State] <> "BLANK")
    )`

`FactCovid_Unemployment_Claims_Total = 
var TotalUnemploy = 
CALCULATE(
    SUM('vFactUnemployment'[Initial Claims])
    ,  FILTER ( 'vDimState', vDimState[State] <> "BLANK") -- data cleaning
    )
RETURN IF(TotalUnemploy = BLANK(),0,TotalUnemploy) --error handling`


# Create “Top 5” Pie Charts 
Create 3 charts for “Unemployment by State”, “Confirmed Cases by State”, and “Deaths by State”. To filter the chart to show only Top 5 states, add “State” dimension to Filters on this visual for the chart. Then switch Filter type to “Top N” and set the value condition to the measure corresponding to the chart’s value.

![image](https://github.com/user-attachments/assets/9a4f1240-e00d-4b58-a40f-0be11952aa9a)

**Figure 5:** The chart above is filtered to show only top 5 states.
