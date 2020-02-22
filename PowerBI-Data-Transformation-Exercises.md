# Overview
For the Data Transformation part we created three exercises:
1. In the first exercise, you will import data to Power BI Desktop from an Access database file.
2. In the second exercise, you will import data from CSV files which resides in a file folder. You will append this new data to the corresponding existing data that comes from the Access Database.
3. In the third exercise, you will import data to Power BI Desktop from an Excel file that is less structured.
# Downloads
In order to do the exercises please first download the following files. If the files are in a zip file, please extract the files in separate folders.
* [Exercise 1 file(s) - _PowerBI_Access_DB.zip_](https://github.com/joeygomes-avanade/PowerBI-Training/raw/master/PowerBI_Access_DB.zip)
* [Exercise 2 file(s) - _PowerBI_Country_Population.zip_](https://github.com/joeygomes-avanade/PowerBI-Training/raw/master/PowerBI_Country_Population.zip)
* [Exercise 3 file(s) - _PowerBI_International_Sales.zip_](https://github.com/joeygomes-avanade/PowerBI-Training/raw/master/PowerBI_International_Sales.zip)
# Exercise 1 - Import & Transform Data from an Access Database:
VanArsdel's US office stores the sales data on an Access database. You will need to perform analysis on that data, but before you can do so, you need to import the data to Power BI Desktop and perform some transformations.
IMPORTANT! Before you start, if your locale settings are not English (United States), you might want to change this, since the data you will import is based on this locale. This is covered in "Changing Locale".

1. Open **Power BI Desktop**.
4. Click **Get data**.
5. Click **Access database**, and click **Connect**.
6. Navigate to the folder where you saved (and extracted) the Exercise 1 zip file needed for the exercises. **Select PowerBI.accdb**, and click **Open**.
7. Select **bi_date**, **bi_geo**, **bi_manufacturer**, **bi_product**, and **bi_salesFact** and click **Edit**.
8. In Queries, select **bi_salesFact**.
9. Select the **Date** column.
10. Click the **Transform** ribbon.
11. In the **Any Column** group, select **Data Type** and select **Date**.
12. Click the drop-down button at the top of the **Date** column.
13. Click **Date Filters** and click **After**.
14. In the first **Enter or select a value field**, type **12/31/1999** if you are using DD/MM/YYYY dates and 31/12/1999 if you are using DD/MM/YYYY dates and **click OK**.
15. In Queries, select **bi_Date**.
16. Select the **Date** column.
17. Click the **Transform** ribbon.
18. In the **Any Column** group, select **Data Type** and select **Date**.
19. Click the drop-down button at the top of the **Date** column.
20. Click **Date Filters** and click **After**.
21. In the first Enter or select a value field, type **12/31/1999** if you are using DD/MM/YYYY dates and **31/12/1999** if you are using DD/MM/YYYY dates and click **OK**.
22. Rename the queries as follows:
* In **Queries**, right-click **bi_date**, click **Rename**, replace the text with **Date**, and press Enter.
* In **Queries**, right-click **bi_geo**, click **Rename**, replace the text with **Locations**, and press Enter.
* In **Queries**, right-click **bi_manufacturer**, click **Rename**, replace the text with Manufacturers, and press Enter.
* In **Queries**, right-click **bi_product**, click **Rename**, replace the text with **Products**, and press Enter.
* In **Queries**, right-click **bi_salesFact**, click **Rename**, replace the text with **Sales**, and press Enter.
1. Click the **Home** ribbon.
2. Click **Close and Apply**.
3. Click **Data** and explore the imported data in the Data View.

# Exercise 2 - Import Data from a Folder Containing CSV Files
Continue with your Power BI file from the previous exercise. You want to create a Query for the International sales and append the Query to the Query from US Sales.
1. On the Home ribbon, click **Get Data**, click **Folder**, and click **Connect**.
3. Again navigate to the folder where you saved (and extracted) the Exercise 1 zip file. **Select the International Folder**, and click **OK**.
4. Click Edit.
5.	In **QUERY SETTINGS** change the name to **International Sales**.
6.	On the **Content header**, click **Combine Files**.
7.	Click **OK**.
8.	Click **File**, click **Options and settings**, and click **Options**.
9.	Click **Regional Settings** and, in Locale for import, select **English (United States)**.
10.	Click **OK**.
11.	Select the **Date** column.
12.	Click the **Transform** ribbon.
13.	In the **Any Column** group, select **Data Type** and select **Date**.
14.	Click **Replace**current.
15.	Click the drop-down button at the top of the **Date**column.
16.	Click **Date Filters** and click **After**.
17.	In the first **Enter** or select a value field, type **31/12/1999** and click **OK**.
18.	In **Queries**, select **Sales**.
19.	On the **Home **ribbon, click **Append Queries**.
20.	Select **International Sales** and click **OK**.
21.	On the **Add Column** ribbon, click **Custom Column**.
22.	In New column name type **Country Name**.
23.	To replace null values with **USA**, in Custom column formula, type the following formula and click **OK**: 
`= if [Country] = null then "USA" else [Country]`
24.	Right-click the header of the **Country**column and click **Remove**.
25.	Click the **Home** ribbon.
26.	Click **Close & Apply**.
27.	Click **Data** and explore the imported data in the **Data View**.

# Exercise 3 - Import a Less Structured Data from an Excel File
Continue with your Power BI file from the previous exercise. You want to import an Excel report containing population data for the countries that VanArsdel operates.
1. Download the zip file containing the Country Population data. (Data is a subset of the “World Data Bank's Population, total” dataset). Extract the file to "C:\DAT207x". You can use other folders, but if you are going to use the starter file provided at each lab instead of your own file, then it is recommended to use the absolute path given above in order to successfully perform the schedule refresh in Lab 4.
2.	Import the data from the file folder by clicking Get Data, clicking Excel and clicking Connect.
3.	Select C:\DAT207x\Country Population by Year.xlsx and click Open.
4.	Select Sheet1 and click Edit.
5.	In QUERY SETTINGS change Name to Country Population.
6.	On the ribbon, click Remove Rows, click Remove Top Rows, in Number of rows, type 3, and click OK.
7.	On the ribbon, click Use First Row as Headers.
8.	Select the 1999 column, hold Shift and select the 2014 column.
9.	On the Transform ribbon, click Unpivot Columns.
10.	Right-click the Attribute column header and click Rename.
11.	Type Year and press Enter.
12.	Right-click the Value column header and click Rename.
13.	Type Population and press Enter.
14.	Click the drop-down button on the Year header, unselect 1999, and click OK.
15.	Click the Year header, on the Transform ribbon click Data Type, and click Whole Number.
16.	Click the Population header, on the Transform ribbon click Data Type, and click Whole Number.
17.	Click the Home ribbon.
18.	Click Close & Apply.
19.	If you receive an error, close the error, click the Model view, right-click each relationship connecting Country Population, and click Delete. Now click Apply changes.
20.	Load the data into Power BI Desktop.
21.	Explore the imported data in the Data View.


