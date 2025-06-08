# Connect Data Source(s)
The data source this dashboard will pull data from come from an online server “uwc-studentsql.continuum.uw.edu\uwcbiddsql”. So select Microsoft SQL Server option on the left to start a source connection.

![image](https://github.com/user-attachments/assets/34593e08-95d9-48aa-b048-7914a39100a2)
Figure 1: Online database connection is only available on Tableau Desktop. The Tableau Public Edition (Free) only support Google Sheet and local files.

1.	Type in the server URL in the Server field. 
2.	If you already know the specific database to use, type in the database’s name in the Database field, otherwise leaves it blank. 
3.	Since we’re using an online database, select “Use a specific username and password” in Authentication field.
4.	Click Sign In to start connection.

If you leave the Database field empty when connecting to the server in the above step, you’ll be offering the option to select the database you want to use. Otherwise, drop down will be pre-selected base on the name you typed into the Database field.

![image](https://github.com/user-attachments/assets/29ad34f3-3293-4163-a262-d6278703a460)

**Figure 2:** Below the connection, you can select the database to use in the drop-down menu. 

# Create Relationship Between Tables
To do a cross-filter of data between tables, you’ll need to set up a relationship bridge using keys. Drag the necessary table from the left panel into the blank area on the right. The first table dragged in is vw_Fact_Covid_2023, which is the main table that the rest of the tables will connect to. Every subsequent table drag in, there’ll be a line appearing to connect to a table on the canvas. Click on the relationship line to join the tables with the following relationships.
•	[vw_Fact_Covid_2023] Country Region  [DimCountry] Country
•	[vw_Fact_Covid_2023] Updated  [DimDate] The Date
•	[vw_Fact_Covid_2023] Admin Region 1  [DimState] State
•	[DimDate] The Date  [FactUnemployment] Filed week ended

![image](https://github.com/user-attachments/assets/6d155d64-c443-4dc7-8f8d-f5d9af18ba90)

**Figure 3:** FactCovid is the parent table, all subsequent children tables are left-joined to FactCovid. FactUnemployment left-joined to DimDate and then left-joined to FactCovid.

# Create a Story, a Dashboard, or a Chart
At the bottom of the screen, there’s a tabs ribbon. Data Source will bring you back to the source page in the previous step. Next to it, a default Sheet1 is created. A sheet allows you to build a chart on it. There are 3 buttons you can use to create new modules. 

![image](https://github.com/user-attachments/assets/7e63ba2f-3097-4a1c-a2f2-0df437d8a9da)

**Figure 4:** New sheets, dashboards, and stories will appear as tabs in this menu. 

The first button is New Worksheet which allows you to build a chart. 

![image](https://github.com/user-attachments/assets/c0d455c9-f255-458b-ba64-b46864125710)

**Figure 5:** Drag in dimensions to the Column & Row to start building the chart. Use the modules in the Marks section to edit the chart.

The second button is New Dashboard where you can add multiple worksheets/charts into it to create a report dashboard. 

![image](https://github.com/user-attachments/assets/70e5c473-4e81-41e7-a49a-ad7ce2bda639)

**Figure 6:** Drag a sheet onto the dashboard. Use the objects from the Objects section to organize the dashboard. When a sheet is added into a dashboard, you can right-click on the tab afterward to “hide” it from the menu to declutter.

The third button is New Story. Unlike the dashboard that can hold multiple charts, Story only allows one chart at a time. In Dashboard mode, you have to make your own navigation menu to change between sheets or dashboards. In Story mode, a navigation menu is provided by default. 

![image](https://github.com/user-attachments/assets/3100ec76-bbe1-4001-bb60-7730f1618654) 

**Figure 7:** Drag a sheet into the specified area. Then you can rename the Add a caption button. You can add a new page to the story by clicking on Blank in the New Story Point section at the top left corner.

# Saving The Workbook
You can save the workbook as a .twb file (Tableau Workbook) which is a light size file. It only retains the objects you added to the workbook but not the data within, hence the light size. If you want to save the workbook with all the data imported, you need to save it as a .twbx file (Tableau Packaged Workbook). This file type will save the data as an extract, which results in a larger size file.

![image](https://github.com/user-attachments/assets/0543e20e-501f-4b4d-9a51-94e17e483dd3)

**Figure 8:** Use “Save as…” to save as a light size file. Or use “Export Packaged Workbook…” to create and save an extract version. If you open a packaged workbook file and make changes, you can use the Save button to save the changes without exported another copy.
