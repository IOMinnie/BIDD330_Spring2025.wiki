# Installing Python & Pip
Following installation instructions to install Python and Pip module to your computer. Update them if it’s been a while since the installation.

# Installing packages
Open up command prompt and install relevant packages below:
`pip install pyodoc`
`pip install pandas`
`pip install sqlalchemy`
`pip install matplotlib`
`pip install warnings`
`pip install notebook`

# Create a new file
Once packages are installed, run the Jupyter notebook by using the following prompt:
	`python -m notebook`

This will open up a local path http://localhost:8888/tree tab on your default browser. 
If it doesn’t open the localhost path by default, there should be a link in the kernel you can click on to open it.
**Keep the command prompt kernel open!** If you close it, it’ll also close the connection to jupyter.

Click on New -> Python 3 (pykernel) -> Rename the new python file.

![image](https://github.com/user-attachments/assets/c16dfd44-03eb-4a80-823b-41ef2bf9fa68)

**Figure 1:** You can create a python file at the default location as shown above and then move the file into a different directory later. Or navigate to the proper directory and then create a new file there.

1. Type in to the kernel the following scripts in each cell as follows:
1. Connect to the server and test the connection by querying the top 10 values of the [FactCarbone] table of the selected database [Crimson_Team].
1. Import libraries
1. Install ipython-sql
1. Select top 10 values from [FactCovid] table of the selected database [Crimson_Team]
1. Query another table from another database.
1. Select specific columns from unemployment table from selected database. This query will yield an expected failure output.

![image](https://github.com/user-attachments/assets/00cdb3ea-da83-4b06-8a1f-90f396b9a810)

**Figure 2:** Each cell can hold separate scripts that are completely independent from each other.
