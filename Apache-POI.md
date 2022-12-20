# HOW TO READ AND WRITE EXCEL

# **Apache POI**

Apache POI (Poor Obfuscation Implementation) is a Java API for reading and writing Microsoft Documents in both formats .xls and .xlsx. It contains classes and interfaces. The Apache POI library provides two implementations for reading excel files:

**HSSF (Horrible SpreadSheet Format) Implementation**: It denotes an API that is working with Excel 2003 or earlier versions.

**XSSF (XML SpreadSheet Format) Implementation**: It denotes an API that is working with Excel 2007 or later versions.

**Data driven testing**: It means we run testcase or execute testcase with multiple set of data.

**## Interfaces**

* **Workbook:** It represents an Excel Workbook. It is an interface implement by HSSFWorkbook and XSSFWorkbook.
* **Sheet**: It is an interface that represents an Excel worksheet. A sheet is a central structure of a workbook, which represents a grid of cells. The Sheet interface extends java.lang.Iterable.
* **Row**: It is also an interface that represents the row of the spreadsheet. The Row interface extends java.lang.Iterable. There are two concrete classes: HSSFRow and XSSFRow.
* **Cell**: It is an interface. It is a high-level representation of a cell in a row of the spreadsheet. HSSFCell and XSSFCell implement Cell interface.


**### XLSX Classes**

*  **XSSFWorkbook**: It is a class representing the XLSX file.
* **XSSFSheet:** It is a class representing the sheet in an XLSX file.
* **XSSFRow:** It is a class representing a row in the sheet of XLSX file.
* **XSSFCell:** It is a class representing a cell in a row of XLSX file.