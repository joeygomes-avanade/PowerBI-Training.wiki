# Data Transformation Exercises
For the Data Transformation part we created three exercises:
1. In the first exercise, you will import data to Power BI Desktop from an Access database file.
2. In the second exercise, you will import data from CSV files which resides in a file folder. You will append this new data to the corresponding existing data that comes from the Access Database.
3. In the third exercise, you will import data to Power BI Desktop from an Excel file that is less structured.
# Downloads
In order to do the exercises please first download the following files. If the files are in a zip file, please extract the files as well.
* [Exercise 1 file(s)](https://github.com/joeygomes-avanade/PowerBI-Training/blob/master/PowerBI.rar)
* Exercise 2 file(s)
* Exercise 3 file(s)
# Exercise 1 - Import & Transform Data from an Access Database:
VanArsdel's US office stores the sales data on an Access database. You will need to perform analysis on that data, but before you can do so, you need to import the data to Power BI Desktop and perform some transformations.
IMPORTANT! Before you start, if your locale settings are not English (United States), you might want to change this, since the data you will import is based on this locale. This is covered in "Changing Locale".

3.	Open **Power BI Desktop**.
4.	Click **Get data**.
5.	Click **Access database**, and click **Connect**.
6.	Navigate to the folder where you saved (and extracted) the Exercise 1 zip file needed for the exercises. **Select PowerBI.accdb**, and click **Open**.
7.	Select **bi_date**, **bi_geo**, **bi_manufacturer**, **bi_product**, and **bi_salesFact** and click **Edit**.
8.	In Queries, select **bi_salesFact**.
9.	Select the **Date** column.
10.	Click the **Transform** ribbon.
11.	In the **Any Column** group, select **Data Type** and select **Date**.
12.	Click the drop-down button at the top of the **Date** column.
13.	Click **Date Filters** and click **After**.
14.	In the first **Enter or select a value field**, type **12/31/1999** if you are using DD/MM/YYYY dates and 31/12/1999 if you are using DD/MM/YYYY dates and **click OK**.
15.	In Queries, select **bi_Date**.
16.	Select the **Date** column.
17.	Click the **Transform** ribbon.
18.	In the **Any Column** group, select **Data Type** and select **Date**.
19.	Click the drop-down button at the top of the **Date** column.
20.	Click **Date Filters** and click **After**.
21.	In the first Enter or select a value field, type **12/31/1999** if you are using DD/MM/YYYY dates and **31/12/1999** if you are using DD/MM/YYYY dates and click **OK**.
22.	Rename the queries as follows:
* In **Queries**, right-click **bi_date**, click **Rename**, replace the text with **Date**, and press Enter.
* In **Queries**, right-click **bi_geo**, click **Rename**, replace the text with **Locations**, and press Enter.
* In **Queries**, right-click **bi_manufacturer**, click **Rename**, replace the text with Manufacturers, and press Enter.
* In **Queries**, right-click **bi_product**, click **Rename**, replace the text with **Products**, and press Enter.
* In **Queries**, right-click **bi_salesFact**, click **Rename**, replace the text with **Sales**, and press Enter.
1.	Click the **Home** ribbon.
2.	Click **Close and Apply**.
3.	Click **Data** and explore the imported data in the Data View.
#Exercise 2

