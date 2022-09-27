Nearly all properties, that define the appearance and format of the data report can be defined in a JSON file and be passed with the `initGrid()` method.

Here is an example of such a definition file, that contains all posible settings. The file must not contain all available settings - missing properties are initialized with a default value.

It is recommendet to call the initGrid() method immediatly after creating a XPDF instance (or in the constructor of a class extending XPDF).

```json
{
    "fontHeader" :    { "name" : "Times", "style" : "B",  "size" : 14 },
    "fontSubject" :   { "name" : "Times", "style" : "BI", "size" :  9 },
    "fontFooter" :    { "name" : "Arial", "style" : "I",  "size" :  8 },
    "fontColHeader" : { "name" : "Arial", "style" : "B",  "size" : 10 },
    "fontSubHeader" : { "name" : "Arial", "style" : "",   "size" : 10 },
    "fontRows" :      { "name" : "Arial", "style" : "",   "size" :  9 },
	
    "fltLineHeight" : 6.0,
	
    "strHeaderTextColor" : "#000000",
    "strHeaderDrawColor" : "#404040",
	
    "strFooterTextColor" : "#000000",
    "strFooterDrawColor" : "#404040",
	
    "strColHeaderTextColor" : "#fff",
    "strColHeaderFillColor" : "#4F5B93",
	
    "strSubHeaderTextColor" : "#000000",
    "strSubHeaderFillColor" : "#AAD",
	
    "strRowTextColor" : "#000000",
    "strRowDrawColor" : "#404040",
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