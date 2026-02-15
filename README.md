# Korea Trade Report (DAX Practice)

## Objective
A practice project focused on mastering **Power BI fundamentals** and **DAX (Data Analysis Expressions)** by visualizing Korea's import and export trends

## Dashboard Preview
![Dashboard Screenshot](Korea-Trade-Report-Dashboard.png)

## Key DAX Measures Applied
I practiced implementing business logic using the following DAX formulas:

* **Trade Balance**: Calculating the difference between total exports and imports.
    ```dax
    Balance = [Export] -[Import]
    ```
* **Country Selection**: Show the selected Country from Dropdown
    ```dax
    Selected Country = SELECTEDVALUE(Data[Country], "ALL")
    ```
* **Conditional Formatting**: Show the Balance using conditional format
    ```dax
     CF_Balance = IF([Balance] >= 0, "black", "#DC6F51")
    ```

## 💡 Learning Points
* Created interactive scatter plots to analyze trade relationships by country.
* Understand of the modeling
* Focused on experiencing Power BI tools.
