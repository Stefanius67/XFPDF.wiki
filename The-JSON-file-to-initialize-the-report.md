Nearly all properties, that define the appearance and format of the data report can be defined in a JSON file and be passed with the `initGrid()` method.

Here is an example of such a definition file, that contains all posible settings. The file must not contain all available settings - missing properties are initialized with a default value.

It is recommendet to call the initGrid() method immediatly after creating a XPDF instance (or in the constructor of a class extending XPDF).

> **Note:**  
> Don't copy the code below since the JSON-Format **doesn't support the comments** i have used to explain the entries!  
> You can use the `xfpdf-sample.json` file from the root of this repository as template for your own definition instead.

```js
{
    //-----------------------------------------------------------------------
    // all font definitions MUST contain 
    // - font: "Times", "Arial", "Courier", "Symbol" or any userdefined font
    // - style: "" -> regular, "B" -> bold, "I" -> italic, "U" -> underline ... or any combination
    // - size: fontsize in PT
    //-----------------------------------------------------------------------

    // the font used for the top line in the pageheader
    "fontHeader" :    { "name" : "Times", "style" : "B",  "size" : 14 },
    // the font used for the subline in the pageheader (subject)
    "fontSubject" :   { "name" : "Times", "style" : "BI", "size" :  9 },
    // the font used in the pagefooter
    "fontFooter" :    { "name" : "Arial", "style" : "I",  "size" :  8 },
    // the font used in the colheaders of the table
    "fontColHeader" : { "name" : "Arial", "style" : "B",  "size" : 10 },
    // the font used in the subheader, carryover, subtotals and totals lines in the table
    "fontSubHeader" : { "name" : "Arial", "style" : "",   "size" : 10 },
    // the font used in all other datarows in the table
    "fontRows" :      { "name" : "Arial", "style" : "",   "size" :  9 },

    // height of the tablerows in mm	
    "fltLineHeight" : 6.0,

    //-----------------------------------------------------------------------
    // all subsequent color values have to be specified in CSS color notation
    // !!! DO NOT use CSS color constants !!!
    //-----------------------------------------------------------------------

    // the textcolor used for the pageheader and subject
    "strHeaderTextColor" : "#000000",
    // the drawcolor used for the double underline of the page header
    "strHeaderDrawColor" : "#404040",
	
    // the textcolor used for the pagefooter
    "strFooterTextColor" : "#000000",
    // the drawcolor used for the overline of the pagefooter
    "strFooterDrawColor" : "#404040",
	
    // the textcolor used for the coll header cells
    "strColHeaderTextColor" : "#fff",
    // the fillcolor used for the coll header cells background
    "strColHeaderFillColor" : "#4F5B93",
	
    // the textcolor used for the subheader, carryover, subtotals and totals
    "strSubHeaderTextColor" : "#000000",
    // the fillcolor used for the subheader, carryover, subtotals and totals background
    "strSubHeaderFillColor" : "#AAD",
	
    // the textcolor used for the data cells
    "strRowTextColor" : "#000000",
    // the drawcolor for all table borders
    "strRowDrawColor" : "#404040",
    // the fillcolor used for the data cells background of each 2'nd row, if stripped is activated
    "strRowFillColor" : "#CCF",
	
    "bStripped" : true,
    "border" : 1,
	
    "bCalcTotals" : false,
    "bPageTotals" : false,
    "bCarryOver" : false,
    "strTotals" : "",
    "strPageTotals" : "",
    "strCarryOver" : "",
	
    "strCharset" : "UTF-8",
    "strLocale" : "de_DE.utf8, de_DE",
    "strFormatDT" : "dd.MM.yyyy / HH:mm",
    "strFormatD" : "EEE, dd.MM.yyyy",
    "strFormatT" : "HH:mm",
    "iNumberDecimals" : 2,
    "strNumberPrefix" : null,
    "strNumberSuffix" : "%"
}
```