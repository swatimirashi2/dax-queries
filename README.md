# DAX Function Cheat Sheet

This README provides a comprehensive guide to commonly used DAX functions.

---

## 1. Aggregation Functions

| Function             | Syntax                                                  | Example                                                         |
| -------------------- | ------------------------------------------------------- | --------------------------------------------------------------- |
| SUM                  | `SUM(<Column>)`                                         | `SUM(FactSales[SalesAmount])`                                   |
| SUMX                 | `SUMX(<Table>, <Expression>)`                           | `SUMX(FactSales, FactSales[Quantity]*FactSales[UnitPrice])`     |
| COUNT                | `COUNT(<Column>)`                                       | `COUNT(FactSales[OrderQuantity])`                               |
| COUNTA               | `COUNTA(<Column>)`                                      | `COUNTA(FactSales[CustomerName])`                               |
| COUNTX               | `COUNTX(<Table>, <Expression>)`                         | `COUNTX(FactSales, FactSales[OrderQuantity])`                   |
| COUNTAX              | `COUNTAX(<Table>, <Expression>)`                        | `COUNTAX(FactSales, FactSales[CustomerName])`                   |
| AVERAGE              | `AVERAGE(<Column>)`                                     | `AVERAGE(FactSales[SalesAmount])`                               |
| AVERAGEA             | `AVERAGEA(<Column>)`                                    | `AVERAGEA(FactSales[IsReturned])`                               |
| AVERAGEX             | `AVERAGEX(<Table>, <Expression>)`                       | `AVERAGEX(FactSales, FactSales[Quantity]*FactSales[UnitPrice])` |
| MAX / MAXA / MAXX    | `MAX(<Column>)` etc.                                    | `MAX(FactSales[SalesAmount])`                                   |
| MIN / MINA / MINX    | Similar to MAX functions                                | `MIN(FactSales[SalesAmount])`                                   |
| DISTINCTCOUNT        | `DISTINCTCOUNT(<Column>)`                               | `DISTINCTCOUNT(FactSales[CustomerID])`                          |
| DISTINCTCOUNTNOBLANK | `DISTINCTCOUNTNOBLANK(<Column>)`                        | `DISTINCTCOUNTNOBLANK(FactSales[CustomerID])`                   |
| COUNTBLANK           | `COUNTBLANK(<Column>)`                                  | `COUNTBLANK(FactSales[CustomerEmail])`                          |
| COUNTROWS            | `COUNTROWS(<Table>)`                                    | `COUNTROWS(FactSales)`                                          |
| PRODUCT / PRODUCTX   | `PRODUCT(<Column>)` / `PRODUCTX(<Table>, <Expression>)` | `PRODUCTX(FactSales, FactSales[Quantity])`                      |

---

## 2. Date & Time Functions

| Function                               | Syntax                                             | Example                                            |
| -------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| CALENDAR                               | `CALENDAR(<StartDate>, <EndDate>)`                 | `CALENDAR(DATE(2023,1,1), DATE(2023,12,31))`       |
| CALENDARAUTO                           | `CALENDARAUTO([FiscalYearEndMonth])`               | `CALENDARAUTO()`                                   |
| DATE                                   | `DATE(<Year>, <Month>, <Day>)`                     | `DATE(2023,5,1)`                                   |
| DATEDIFF                               | `DATEDIFF(<StartDate>, <EndDate>, <Interval>)`     | `DATEDIFF(Sales[OrderDate], Sales[ShipDate], DAY)` |
| DAY / MONTH / YEAR                     | `DAY(<Date>)` etc.                                 | `DAY(Sales[OrderDate])`                            |
| HOUR / MINUTE / SECOND                 | `HOUR(<Time>)` etc.                                | `HOUR(Sales[OrderTime])`                           |
| EDATE                                  | `EDATE(<StartDate>, <Months>)`                     | `EDATE(Sales[OrderDate], 3)`                       |
| EOMONTH                                | `EOMONTH(<StartDate>, <Months>)`                   | `EOMONTH(Sales[OrderDate], 0)`                     |
| NOW / TODAY                            | `NOW()` / `TODAY()`                                | `NOW()`                                            |
| QUARTER / WEEKDAY / WEEKNUM / YEARFRAC | `QUARTER(<Date>)` etc.                             | `QUARTER(Sales[OrderDate])`                        |
| TIME / TIMEVALUE                       | `TIME(Hour, Minute, Second)` / `TIMEVALUE(<Text>)` | `TIME(14,30,0)`                                    |
| UTCNOW / UTCTODAY                      | `UTCNOW()` / `UTCTODAY()`                          | `UTCNOW()`                                         |

---

## 3. Time Intelligence Functions

| Function                                                     | Syntax                                                                     | Example                                                                   |
| ------------------------------------------------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| TOTALMTD / TOTALQTD / TOTALYTD                               | `TOTALMTD(<Expression>, <DatesColumn>)`                                    | `TOTALYTD(SUM(FactSales[SalesAmount]), Dates[Date])`                      |
| PREVIOUSDAY / PREVIOUSMONTH / PREVIOUSQUARTER / PREVIOUSYEAR | `PREVIOUSMONTH(<DatesColumn>)`                                             | `SUMX(PREVIOUSYEAR(Dates[Date]), FactSales[SalesAmount])`                 |
| SAMEPERIODLASTYEAR                                           | `SAMEPERIODLASTYEAR(<DatesColumn>)`                                        | `CALCULATE(SUM(FactSales[SalesAmount]), SAMEPERIODLASTYEAR(Dates[Date]))` |
| PARALLELPERIOD                                               | `PARALLELPERIOD(<DatesColumn>, <NumberOfIntervals>, <Interval>)`           | `PARALLELPERIOD(Dates[Date], -1, MONTH)`                                  |
| DATESMTD / DATESQTD / DATESYTD                               | `DATESMTD(<DatesColumn>)`                                                  | `DATESYTD(Dates[Date])`                                                   |
| DATESINPERIOD                                                | `DATESINPERIOD(<DatesColumn>, <EndDate>, <NumberOfIntervals>, <Interval>)` | `DATESINPERIOD(Dates[Date], TODAY(), -90, DAY)`                           |
| DATESBETWEEN                                                 | `DATESBETWEEN(<DatesColumn>, <StartDate>, <EndDate>)`                      | `DATESBETWEEN(Dates[Date], DATE(2023,1,1), DATE(2023,3,31))`              |
| DATEADD                                                      | `DATEADD(<DatesColumn>, <Number>, <Interval>)`                             | `DATEADD(Dates[Date], -1, YEAR)`                                          |
| STARTOFMONTH / STARTOFQUARTER / STARTOFYEAR                  | `STARTOFMONTH(<DatesColumn>)`                                              | `STARTOFYEAR(Dates[Date])`                                                |

---

## 4. Filter Functions

| Function        | Syntax                                                             | Example                                                                         |
| --------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------- |
| CALCULATE       | `CALCULATE(<Expression>, <Filter1>, <Filter2>...)`                 | `CALCULATE(SUM(FactSales[SalesAmount]), FactSales[Region]="West")`              |
| FILTER          | `FILTER(<Table>, <Condition>)`                                     | `FILTER(FactSales, FactSales[Quantity]>10)`                                     |
| ALL / ALLEXCEPT | `ALL(<TableOrColumn>)` / `ALLEXCEPT(<Table>, <Column1>,...)`       | `ALL(FactSales)`                                                                |
| KEEPFILTERS     | `CALCULATE(<Expression>, KEEPFILTERS(<Filter>))`                   | `CALCULATE(SUM(FactSales[SalesAmount]), KEEPFILTERS(FactSales[Region]="West"))` |
| SELECTEDVALUE   | `SELECTEDVALUE(<Column>, [AlternateResult])`                       | `SELECTEDVALUE(DimProduct[Category], "All")`                                    |
| LOOKUPVALUE     | `LOOKUPVALUE(<ResultColumn>, <SearchColumn1>, <SearchValue1>,...)` | `LOOKUPVALUE(DimCustomer[Country], DimCustomer[CustomerID], 123)`               |

---

## 5. Logical Functions

| Function       | Syntax                                                         | Example                                                                     |
| -------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------- |
| IF             | `IF(<Condition>, <ResultIfTrue>, <ResultIfFalse>)`             | `IF(FactSales[Quantity]>10, "High", "Low")`                                 |
| AND / OR / NOT | `AND(<Cond1>,<Cond2>)` / `OR(<Cond1>,<Cond2>)` / `NOT(<Cond>)` | `IF(AND(FactSales[Qty]>10, FactSales[Amount]>1000), "Big Order", "Normal")` |
| SWITCH         | `SWITCH(<Expression>, <Value1>, <Result1>, ..., <ElseResult>)` | `SWITCH(FactSales[Region], "West", 1, "East", 2, 0)`                        |
| TRUE / FALSE   | `TRUE()` / `FALSE()`                                           | `IF(TRUE(), "Yes", "No")`                                                   |

---

## 6. Relationship Functions

| Function        | Syntax                                           | Example                                                                                     |
| --------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------- |
| RELATED         | `RELATED(<Column>)`                              | `RELATED(DimCustomer[Country])`                                                             |
| RELATEDTABLE    | `RELATEDTABLE(<Table>)`                          | `COUNTROWS(RELATEDTABLE(FactSales))`                                                        |
| CROSSFILTER     | `CROSSFILTER(<Column1>, <Column2>, <Direction>)` | `CROSSFILTER(DimCustomer[CustomerID], FactSales[CustomerID], Both)`                         |
| USERELATIONSHIP | `USERELATIONSHIP(<Column1>, <Column2>)`          | `CALCULATE(SUM(FactSales[SalesAmount]), USERELATIONSHIP(Dates[Date], FactSales[ShipDate]))` |

---

## 7. Text Functions

| Function      | Syntax                                                               | Example                                                      |
| ------------- | -------------------------------------------------------------------- | ------------------------------------------------------------ |
| CONCATENATE   | `CONCATENATE(<Text1>, <Text2>)`                                      | `CONCATENATE(DimCustomer[FirstName], DimCustomer[LastName])` |
| LEFT / RIGHT  | `LEFT(<Text>, <NumChars>)` / `RIGHT(<Text>, <NumChars>)`             | `LEFT(DimCustomer[Name], 5)`                                 |
| LOWER / UPPER | `LOWER(<Text>)` / `UPPER(<Text>)`                                    | `UPPER(DimCustomer[Name])`                                   |
| SEARCH        | `SEARCH(<FindText>, <WithinText>, [StartPosition], [NotFoundValue])` | `SEARCH("A", DimCustomer[Name], 1, 0)`                       |
