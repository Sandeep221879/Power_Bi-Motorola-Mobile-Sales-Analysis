# DAX Measures and Calculated Columns

This document contains the DAX calculated columns and measures used in the Motorola Mobile Sales Analysis Power BI project.

## 1. Calculated Columns

### Custom_Date table

**Month_Num**
```dax
Month_Num = MONTH(Custom_Date[Date])
```

**Month_Year**
```dax
Month_Year = FORMAT(Custom_Date[Date],"MMM-YYYY")
```

**Year_Month_Sort**
```dax
Year_Month_Sort = YEAR(Custom_Date[Date])*100 + MONTH(Custom_Date[Date])
```

### Sales_Data table

**Day_number**
```dax
Day_number = WEEKDAY(Sales_Data[DATE],2)
```

## 2. Measures

**Growth_Card**
```dax
Growth_Card =
DIVIDE(
    [Total_Sales] - [Previous_Month_Sales],
    [Previous_Month_Sales],
    0
)
```

**Previous_Month_Sales**
```dax
Previous_Month_Sales =
CALCULATE([Total_Sales],PREVIOUSMONTH(Custom_Date[Date]))
```

**Sales_Growth%**
```dax
Sales_Growth% =
IF(
    ISINSCOPE(Custom_Date[Month_Year]),
    DIVIDE(
        [Total_Sales] - [Previous_Month_Sales],
        [Previous_Month_Sales]
    ),
    BLANK()
)
```

**Total_Quantity**
```dax
Total_Quantity = SUM((Sales_Data[Units Sold]))
```

**Total_Sales**
```dax
Total_Sales = SUMX(Sales_Data,Sales_Data[Units Sold]*Sales_Data[Price Per Unit])
```

**Transactions**
```dax
Transactions = COUNTROWS(Sales_Data)
```

**Average_UP**
```dax
Average_UP = AVERAGE(Sales_Data[Price Per Unit])
```

## 3. Summary

| Table / Category | Type | Count |
|---|---|---:|
| Custom_Date | Calculated columns | 3 |
| Sales_Data | Calculated columns | 1 |
| Measures | Measures | 7 |
| **Total** | **DAX items** | **11** |
