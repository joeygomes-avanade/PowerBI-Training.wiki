# Scenario
VanArsdel is a company that manufactures and sells sporting goods. The company has offices in the United States (US) and several other countries. Its sales comprise of US sales and International sales. VanArsdel’s sales come from its own manufactured products, as well as other manufacturers’ products.
# Overview
In this part, you will create several reports using several visualizations in Power BI Desktop. You can either use the PowerBI file you created during the last exercises. If you struggled to get through the exercises successfully, please download the already completed file to ensure you have the correct data. 

# Downloads
* [Pre-completed PowerBI File](https://github.com/joeygomes-avanade/PowerBI-Training/raw/master/PowerBI_Starting_Completed.zip)

# Exercise 1 - Cross-Tabular Report
Let's start with an easy one. You want to show VanArsdel's sales (revenue) and units for each month and year in a single report. You choose to show this using two Matrix visualizations.
1. Start with your “Starting.pbix” or the "Starting_Completed.pbix" file.
2.	In the navigation pane on the left, click Report.
3.	In the **FIELDS** list, on the right, click the **Sales** table.
4.	Drag the **Total Sales** field from the **Sales** table to the report to create a chart.
5.	In the **FIELDS** list, on the right, click the **Date** table.
6.	Drag the **MonthName** and Year fields from the **Date** table to the chart.
7.	In the **VISUALIZATIONS** list, click **Matrix**.
8.	In the **VISUALIZATIONS** list, in **Rows**, select **MonthName**, in **Columns**, select **Year**, and in **Values**, select **Total Sales**.
9.	Repeat Step 5 to 10 to add another chart, but this time, display the **Total Units** field in place of **Total Sales**.
10.	From the **Home** ribbon, click **Text box**.
11.	In the text box, type VanArsdel Sales and Units and resize and move the text box so that it appears as the title of the report.
12.	At the bottom of the screen, right-click Page 1, and click Rename Page.
13.	Type Sales and Units and press Enter.

You should have something similar to the following:
![Sales Visualization](https://github.com/joeygomes-avanade/PowerBI-Training/blob/master/sales_visualizations.png)

# Exercise 2 - Part-to-Whole Report
Now that you have the big picture, let's start analyzing the data sales data by product category, segment and manufacturer.
1.	Use the same file you have already open.
2.	Create a new report page by clicking **New Page (+)** at the bottom of the report view.
3.	Drag the **Total Sales** field from the **Sales** table to the report and create a chart.
4.	Drag the **Category** and **Segment** fields from the **Products** table to the chart.
5.	In the **VISUALIZATIONS** list, click **100% Stacked Bar Chart**.
6.	In the **VISUALIZATIONS** list, in **Axis**, select **Category**, in **Legend**, select **Segment**, and in **Value**, select **Total Sales**.
7.	In the **VISUALIZATIONS** list, click the Format button.
8.	Click **Data Labels**.
9.	Set **Data Labels** to **On**.
10.	Set **Value** decimal places to 0.
11.	Drag the **Total Sales** field from the **Sales** table to the report and create another chart.
12.	Drag the **Manufacturer** field from the **Manufacturers** table to the chart.
13.	Modify the chart to use the **Treemap** visualization.
14.	Drag the **MonthName** field from the **Date** table to the report and create another chart.
15.	Modify the chart to use the **Slicer** visualization.
16.	Drag the **Year** field from the **Date** table to the report and create a chart.
17.	Modify the chart to use the **Slicer** visualization.
18.	Rename the report sheet to **Sales Breakdown**.
19.	Click **Save**, to save the Power BI file.

You should have something similar to the following:
![Sales Visualization](https://github.com/joeygomes-avanade/PowerBI-Training/blob/master/sales_breakdown_visualizations.png)
 
# Exercise 3 - Relationship Report
You would like to know more about the relationship between total units and total sales by category and segment. You choose to analyze this using a scatter chart.
1.	Use the same file you have already open.
2.	Create a new report page by clicking **New Page** at the bottom of the report view.
3.	In **VISUALIZATIONS**, click **Scatter Chart**.
4.	Drag the **Total Sales**, **Total Units**, and **YTD Sales** fields from the **Sales** table to the chart.
5.	Drag the **Category** and **Segment** fields from the **Products** table to the chart.
6.	Drag the **Year** field from the **Date** table to the chart.
7.	Rename the report sheet to **Sales Relationship**.
8.	Ensure that the following fields are set in the visualization **Details**:
* Details: Category
* Legend: Segment
* X-Axis: Total Sales
* Y-Axis: Total Units
* Size: YTD Sales
* Play Axis: Year
9.	Click **Save**, to save the Power BI file.

You should have something similar to the following:
![Sales Visualization](https://github.com/joeygomes-avanade/PowerBI-Training/blob/master/sales_relationship_visualizations.png)
 
# Exercise 4 - Trend Report
Let's do some trend analysis. First, let's show a chart to compare **Total Sales** and **Total Units** throughout the years. And then let's show two more charts showing the **Total Sales** and **Total Units** variances throughout the years.
1.	Use the same file you have already open.
2.	Create a new report page by clicking the **New Page** icon at the bottom of the report view.
3.	Drag the Year field from the **Date** table to the report and create the first chart.
4.	Drag the **Total Sales** and **Total Units** fields from the Sales table to the Year chart.
5.	Modify the chart to use the **Line** and **Stacked Column Chart** visualization.
6.	Ensure that the **Year** is shown as the **Shared Axis**, **Total Sales** is shown as the **Column** values, and **Total Units** is shown as the **Line** values of the visualization Details.
7.	Create a second chart based on the **Waterfall Chart** visualization.
8.	Drag the **Sales Var** field from the **Sales** table to the Sales Var chart.
9.	Drag the **Year** field from the **Date** table to the **Sales Var** chart.
10.	Create a third chart, also based on the **Waterfall Chart** visualization.
11.	Drag the **Total Units Var** field from the **Sales** table to the **Total Units** Var chart.
12.	Drag the **Year** field from the **Date** table to the **Total Units Var** chart.
13.	Click the Elipse button on both the **Sales Var** and **Total Units Var** charts and sort by **Year** ascending.
14.	Add a **Text Box** to the report and enter **Yearly Trend** as the text.
15.	Rename the report sheet to **Yearly Trend**.
16.	Click **Save**, to save the **Power BI file**.

You should have something similar to the following:
![Sales Visualization](https://github.com/joeygomes-avanade/PowerBI-Training/blob/master/sales_yearly_trend_visualizations.png)