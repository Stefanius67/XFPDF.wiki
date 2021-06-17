<a name="xpdf"></a>
Full name:     **\SKien\XFPDF\XPDF**    
Parent class:    **[\OPlathey\FPDF\FPDF](./class-FPDF)**  

---

**Extension of FPDF-Class to generate tables/datagrid with: <ul>
<li> Page Header/Footer including Logo </li>
<li> Colheaders </li>
<li> Totals, Subtotals, Pagetotals and Carry over </li>
<li> Use defined fonts, colors and stripped datarows </li>
<li> Specify print format with JSOn template file </li></ul>**

#### History
- *2020-04-21*   Integrated extension to set bookmarks from O.Plathey
- *2020-04-21*   Added new functions to set internal links within the datagrid
- *2020-11-18*   Moved XPDFFont into a separate file to correspond to PSR-0 / PSR-4 (one file per class)
- *2020-11-18*   Set namespace to fit PSR-4 recommendations for autoloading.
- *2020-11-18*   Added missing PHP 7.4 type hints / docBlock changes
- *2020-11-21*   Support of image columns
- *2020-11-23*   Added separate font for subject in page header (2'nd line)
- *2020-11-23*   customizeable Height of the header logo




## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="col_row_nr">`COL_ROW_NR`|predifined Col-ID for automated row number|
|<a name="bottom_margin">`BOTTOM_MARGIN`|Bottom margin for trigger of the auto pagebreak|
|<a name="flag_totals">`FLAG_TOTALS`|totals info|
|<a name="flag_totals_calc">`FLAG_TOTALS_CALC`|calc total for column|
|<a name="flag_totals_text">`FLAG_TOTALS_TEXT`|print text in totals row|
|<a name="flag_totals_empty">`FLAG_TOTALS_EMPTY`|leave empty in totals row|
|<a name="flag_int_link">`FLAG_INT_LINK`|create internal link|
|<a name="flag_format">`FLAG_FORMAT`|special format for the cell|
|<a name="flag_cur_symbol">`FLAG_CUR_SYMBOL`|format cell as currency with symbol|
|<a name="flag_cur_plain">`FLAG_CUR_PLAIN`|format cell as currency without symbol|
|<a name="flag_date">`FLAG_DATE`|format cell as date/time|
|<a name="flag_time">`FLAG_TIME`|format cell as date/time|
|<a name="flag_date_time">`FLAG_DATE_TIME`|format cell as date/time|
|<a name="flag_number">`FLAG_NUMBER`|format cell as number|
|<a name="flag_image">`FLAG_IMAGE`|cell containes image|
|<a name="flag_no_zero">`FLAG_NO_ZERO`|suppress zero values|
|<a name="totals">`TOTALS`|crate totals row on the end of report|
|<a name="page_totals">`PAGE_TOTALS`|create totals row on each pagebreak|
|<a name="carry_over">`CARRY_OVER`|create carry over on the beginning of each new page|
|<a name="sub_totals">`SUB_TOTALS`|create|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |class constructor.|
| [acceptPageBreak](#acceptpagebreak) |Whenever a page break condition is met, the method is called, and the break is issued or not depending on the returned value.|
| [addCol](#addcol) |Add Column to the Grid.|
| [addFont](#addfont) |Imports a TrueType, OpenType or Type1 font and makes it available.|
| [addLink](#addlink) |Creates a new internal link and returns its identifier.|
| [addPage](#addpage) |Adds a new page to the document.|
| [aliasNbPages](#aliasnbpages) |Defines an alias for the total number of pages. It will be substituted as the document is closed.|
| [bookmark](#bookmark) |Set bookmark at current position.|
| [cell](#cell) |Prints a cell (rectangular area) with optional borders, background color and character string.|
| [close](#close) |Terminates the PDF document.|
| [createPDF](#createpdf) |Last step: create the document.|
| [enableTotals](#enabletotals) |Enables automatic calclation of totals.|
| [endGrid](#endgrid) |Mark the end of the grid.|
| [endGroup](#endgroup) |End group and print subtotals row.|
| [error](#error) |This method is automatically called in case of a fatal error.|
| [footer](#footer) |Print pagefooter.|
| [getPageHeight](#getpageheight) |Get current page height.|
| [getPageWidth](#getpagewidth) |Get current page width.|
| [getStringWidth](#getstringwidth) |Returns the length of a string in user unit for current Font.|
| [getTextHeight](#gettextheight) |Get the height of the current font in user units.|
| [getX](#getx) |Get current x position.|
| [getY](#gety) |Get current Y position.|
| [header](#header) |Print pageheader / logo / colheaders.|
| [image](#image) |Puts an image.|
| [initGrid](#initgrid) |Initialisation of grid. <ul> <li> fonts </li> <li> colors </li> <li> totals/subtotals/carry over text </li> <li> charset </li> <li> formating </li></ul> See xfpdf-sample.json for more information about this file.|
| [line](#line) |Draws a line between two points.|
| [link](#link) |Puts a link on a rectangular area of the page.|
| [ln](#ln) |Performs a line break.|
| [multiCell](#multicell) |This method allows printing text with line breaks.|
| [output](#output) |Send the document to a given destination: browser, file or string.|
| [pageNo](#pageno) |Returns the current page number.|
| [prepare](#prepare) |Have to be called once before datarows be added to the document.|
| [rect](#rect) |Outputs a rectangle.|
| [resetCols](#resetcols) |reset coldefinitions|
| [row](#row) |Build row.|
| [selectDrawColor](#selectdrawcolor) |Set color for drawing.|
| [selectFillColor](#selectfillcolor) |Set fillcolor.|
| [selectFont](#selectfont) |Selects given font.|
| [selectTextColor](#selecttextcolor) |Set color for text.|
| [setAuthor](#setauthor) |Defines the author of the document.|
| [setAutoPageBreak](#setautopagebreak) |Enables or disables the automatic page breaking mode.|
| [setCharset](#setcharset) |Set charset.|
| [setColHeaderColors](#setcolheadercolors) |Set colors for text and drawing in the colheader.|
| [setColHeaderFont](#setcolheaderfont) |Set font for col headers.|
| [setColImageInfo](#setcolimageinfo) |Set infos for image col.|
| [setCompression](#setcompression) |Activates or deactivates page compression.|
| [setCreator](#setcreator) |Defines the creator of the document. This is typically the name of the application that generates the PDF.|
| [setDateFormat](#setdateformat) |Set the Date Format to use.|
| [setDateTimeFormat](#setdatetimeformat) |Set the DateTime Format to use.|
| [setDisplayMode](#setdisplaymode) |Defines the way the document is to be displayed by the viewer.|
| [setDrawColor](#setdrawcolor) |Defines the color used for all drawing operations (lines, rectangles and cell borders).|
| [setFillColor](#setfillcolor) |Defines the color used for all filling operations (filled rectangles and cell backgrounds).|
| [setFont](#setfont) |Sets the font used to print character strings.|
| [setFontSize](#setfontsize) |Defines the size of the current font.|
| [setFooterColors](#setfootercolors) |Set colors for text and drawing in the pagefooter.|
| [setFooterFont](#setfooterfont) |Set font for page footer.|
| [setHeaderColors](#setheadercolors) |Set colors for text and drawing in the pageheader.|
| [setHeaderFont](#setheaderfont) |Set font for page header.|
| [setInfo](#setinfo) |Set information for document to create.|
| [setKeywords](#setkeywords) |Associates keywords with the document, generally in the form 'keyword1 keyword2 ...'.|
| [setLeftMargin](#setleftmargin) |Defines the left margin.|
| [setLineHeight](#setlineheight) |Set lineheight.|
| [setLineWidth](#setlinewidth) |Defines the line width.|
| [setLink](#setlink) |Defines the page and position a link points to.|
| [setLocale](#setlocale) |Set locale for formating.|
| [setLogo](#setlogo) |Set logo printed in the document header.|
| [setLogoHeight](#setlogoheight) |Set height of the logo in the document header.|
| [setMargins](#setmargins) |Defines the left, top and right margins.|
| [setNumberFormat](#setnumberformat) |Set format for numbers.|
| [setPageFooter](#setpagefooter) |Set the pagefooter of the document.|
| [setPageHeader](#setpageheader) |Set the pageheader of the document.|
| [setPageSubject](#setpagesubject) |Set the subject in the pageheader of the document.|
| [setRightMargin](#setrightmargin) |Defines the right margin.|
| [setRowColors](#setrowcolors) |Set colors for text and drawing in the grid.|
| [setRowFont](#setrowfont) |Set font for data rows.|
| [setSubHeaderFont](#setsubheaderfont) |Set font for sub headers.|
| [setSubject](#setsubject) |Defines the subject of the document.|
| [setSubjectFont](#setsubjectfont) |Set font for subject in the page header.|
| [setTextColor](#settextcolor) |Defines the color used for text.|
| [setTimeFormat](#settimeformat) |Set the Time Format to use.|
| [setTitle](#settitle) |Defines the title of the document.|
| [setTopMargin](#settopmargin) |Defines the top margin.|
| [setTotalsText](#settotalstext) |Set text for totals, subtotals and carry over row.|
| [setX](#setx) |Set new X position.|
| [setXY](#setxy) |Set new X and Y position.|
| [setY](#sety) |Set new Y position and optionally moves the current X-position back to the left margin.|
| [startGroup](#startgroup) |Starts group for new subtotals.|
| [text](#text) |Prints a character string.|
| [write](#write) |This method prints text from the current position.|

## Methods

### __construct
class constructor.
```php
public XPDF::__construct(string $orientation = 'P', string $unit = 'mm', string|array $size = 'A4')
```
allows to set up the page size, the orientation and the unit of measure used in all methods (except for font sizes).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `orientation` | **string** |  |
| `unit` | **string** |  |
| `size` | **string &#124; array** |  |


**See Also:**
* [\OPlathey\FPDF\FPDF::__construct()](class-FPDF#__construct)  

[[go to top]](#xpdf)

---
### addCol
Add Column to the Grid.
```php
public XPDF::addCol(string $strColHeader, float $fltWidth, string $strAlign, string $strField, int $wFlags) : int

```
String is directly mapped to field in datarow, number is requested through Col() method

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strColHeader` | **string** | title text in the header, if equal -1, colspan of previous col ist increased |
| `fltWidth` | **float** | width in mm (if -1, col is enhanced so table uses on full page width) |
| `strAlign` | **string** | alignment of datacol &#039;L&#039;, &#039;C&#039; or &#039;R&#039; - headerer cells allways centered |
| `strField` | **string** | data-field or Column ID. |
| `wFlags` | **int** | Flags to define behaviour for column |

**Return Type:** *int*

Index of the inserted col

[[go to top]](#xpdf)

---
### createPDF
Last step: create the document.
```php
public XPDF::createPDF(string $strFilename = '') : void

```
If nor filename is given, the title set with SetInfo() or SetTitle()
method is used (or 'XFPDF.pdf' if no title set so far).
If the filename not ending with .pdf (case insensitive), the extension ist appended.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string** | Filename |


[[go to top]](#xpdf)

---
### enableTotals
Enables automatic calclation of totals.
```php
public XPDF::enableTotals(int $iTotals = self::TOTALS) : void

```
<ul>
<li> totals over all at end of grid  (self::TOTALS) </li>
<li> subtotals at end of each page (self::PAGE_TOTALS) </li>
<li> carry over at beginning of new page (self::CARRY_OVER) </li></ul>
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iTotals` | **int** | combination of |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### endGrid
Mark the end of the grid.
```php
public XPDF::endGrid() : void

```
If totals enabled, total row will be printed. <br/>



[[go to top]](#xpdf)

---
### endGroup
End group and print subtotals row.
```php
public XPDF::endGroup() : void

```




[[go to top]](#xpdf)

---
### footer
Print pagefooter.
```php
public XPDF::footer() : void

```
{@inheritDoc}



**See Also:**
* [\OPlathey\FPDF\FPDF::footer()](class-FPDF#footer)  

[[go to top]](#xpdf)

---
### getTextHeight
Get the height of the current font in user units.
```php
public XPDF::getTextHeight() : float

```



**Return Type:** *float*



[[go to top]](#xpdf)

---
### header
Print pageheader / logo / colheaders.
```php
public XPDF::header() : void

```
{@inheritDoc}



**See Also:**
* [\OPlathey\FPDF\FPDF::header()](class-FPDF#header)  

[[go to top]](#xpdf)

---
### initGrid
Initialisation of grid. <ul>
<li> fonts </li>
<li> colors </li>
<li> totals/subtotals/carry over text </li>
<li> charset </li>
<li> formating </li></ul>
See xfpdf-sample.json for more information about this file.
```php
public XPDF::initGrid(string $strFilename) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string** |  |


[[go to top]](#xpdf)

---
### prepare
Have to be called once before datarows be added to the document.
```php
public XPDF::prepare() : void

```




[[go to top]](#xpdf)

---
### resetCols
reset coldefinitions
```php
public XPDF::resetCols() : void

```




[[go to top]](#xpdf)

---
### row
Build row.
```php
public XPDF::row(array $row) : void

```
If fieldname specified in AddCol(), directly the value from the associative array is inserted
(in case of DATE-Field value is formated d.m.Y)
all other columns are requested through GetCol() - method

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `row` | **array** | current row as associative array (may comes from DB query) |


[[go to top]](#xpdf)

---
### selectDrawColor
Set color for drawing.
```php
public XPDF::selectDrawColor(string $strColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strColor` | **string** | color to select in HTML-Format #RRGGBB |


[[go to top]](#xpdf)

---
### selectFillColor
Set fillcolor.
```php
public XPDF::selectFillColor(string $strColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strColor` | **string** | color to select in HTML-Format #RRGGBB |


[[go to top]](#xpdf)

---
### selectFont
Selects given font.
```php
public XPDF::selectFont(\SKien\XFPDF\XPDFFont $font) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `font` | **\SKien\XFPDF\XPDFFont** |  |


[[go to top]](#xpdf)

---
### selectTextColor
Set color for text.
```php
public XPDF::selectTextColor(string $strColor) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strColor` | **string** | color to select in HTML-Format #RRGGBB |


[[go to top]](#xpdf)

---
### setCharset
Set charset.
```php
public XPDF::setCharset(string $strCharset) : void

```
for europe/germany should be set to 'windows-1252//TRANSLIT' to support
proper Euro-sign and umlauts. <br/>
<br/>
Can be controled through JSON-Format in InitGrid()

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strCharset` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

* http://www.php.net/manual/en/function.iconv.php - 
[[go to top]](#xpdf)

---
### setColHeaderColors
Set colors for text and drawing in the colheader.
```php
public XPDF::setColHeaderColors(string $strTextColor, string $strFillColor) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTextColor` | **string** |  |
| `strFillColor` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setColHeaderFont
Set font for col headers.
```php
public XPDF::setColHeaderFont(string $strFontname, string $strStyle, int $iSize) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFontname` | **string** |  |
| `strStyle` | **string** |  |
| `iSize` | **int** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setColImageInfo
Set infos for image col.
```php
public XPDF::setColImageInfo(int $iCol, float $fltTop, float $fltLeft, float $fltHeight = -1, float $fltWidth = -1) : void

```
Set the margin from the top left corner of the cell and the height/width of the image. <ul>
<li> If no height and width specified, the image is printed in its origin size </li>
<li> If only one of both is specified, the image is scaled and the aspect ratio is retained </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iCol` | **int** | index of the col (usually the return value of the AddCol() Method) |
| `fltTop` | **float** | top margin from row in user units |
| `fltLeft` | **float** | left margin from cell in user units |
| `fltHeight` | **float** | height of the image in user units |
| `fltWidth` | **float** | width of the image in user units |


[[go to top]](#xpdf)

---
### setDateFormat
Set the Date Format to use.
```php
public XPDF::setDateFormat(string $strFormatD) : void

```
Format string corresponds to strftime() function. <br/>
<br/>
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormatD` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

* http://www.php.net/manual/en/function.strftime.php - 
[[go to top]](#xpdf)

---
### setDateTimeFormat
Set the DateTime Format to use.
```php
public XPDF::setDateTimeFormat(string $strFormatDT) : void

```
Format string corresponds to strftime() function. <br/>
<br/>
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormatDT` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

* http://www.php.net/manual/en/function.strftime.php - 
[[go to top]](#xpdf)

---
### setFooterColors
Set colors for text and drawing in the pagefooter.
```php
public XPDF::setFooterColors(string $strTextColor, string $strDrawColor) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTextColor` | **string** |  |
| `strDrawColor` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setFooterFont
Set font for page footer.
```php
public XPDF::setFooterFont(string $strFontname, string $strStyle, int $iSize) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFontname` | **string** |  |
| `strStyle` | **string** |  |
| `iSize` | **int** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setHeaderColors
Set colors for text and drawing in the pageheader.
```php
public XPDF::setHeaderColors(string $strTextColor, string $strDrawColor) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTextColor` | **string** |  |
| `strDrawColor` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setHeaderFont
Set font for page header.
```php
public XPDF::setHeaderFont(string $strFontname, string $strStyle, int $iSize) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFontname` | **string** |  |
| `strStyle` | **string** |  |
| `iSize` | **int** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setInfo
Set information for document to create.
```php
public XPDF::setInfo(string $strTitle, string $strSubject, string $strAuthor, string $strKeywords = '', bool $isUTF8 = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTitle` | **string** |  |
| `strSubject` | **string** |  |
| `strAuthor` | **string** |  |
| `strKeywords` | **string** |  |
| `isUTF8` | **bool** | Indicates if the strings encoded in ISO-8859-1 (false) or UTF-8 (true). (Default: false) |


[[go to top]](#xpdf)

---
### setLineHeight
Set lineheight.
```php
public XPDF::setLineHeight(float $fltLineHeight) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fltLineHeight` | **float** | lineheight in mm |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setLocale
Set locale for formating.
```php
public XPDF::setLocale(string $strLocale) : void

```
If $strLocale is an comma separated list each value is tried to be
set as new locale until success. <br/>
Example: <i>"de_DE.utf8, de_DE, de, DE"</i><br/>
<br/>
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLocale` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

* http://www.php.net/manual/en/function.setlocale.php - 
[[go to top]](#xpdf)

---
### setLogo
Set logo printed in the document header.
```php
public XPDF::setLogo(string $strLogo) : void

```
The logo is printed right-aligned in the header, and by default,  the logo will be
scaled to a height of 8mm. Another height can be set with XPDF::setLogoHeight(). <br/>
For convinience, the loge can be set directly within XPDF::setPageHeader().

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLogo` | **string** | image file to print. |


**See Also:**
* [\SKien\XFPDF\XPDF::setLogoHeight()](class-XPDF#setlogoheight)  
* [\SKien\XFPDF\XPDF::setPageHeader()](class-XPDF#setpageheader)  

[[go to top]](#xpdf)

---
### setLogoHeight
Set height of the logo in the document header.
```php
public XPDF::setLogoHeight(float $fltLogoHeight) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `fltLogoHeight` | **float** | height of the logo image |


[[go to top]](#xpdf)

---
### setNumberFormat
Set format for numbers.
```php
public XPDF::setNumberFormat(int $iDecimals, string $strPrefix = '', string $strSuffix = '') : void

```
Decimal point and thousands separator from locale settings is used if available. <br/>
<br/>
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iDecimals` | **int** |  |
| `strPrefix` | **string** |  |
| `strSuffix` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setPageFooter
Set the pagefooter of the document.
```php
public XPDF::setPageFooter(string $strFooter) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFooter` | **string** | The footer can consist of up to three sections delimitet by TAB &lt;b&gt;(&#039;\t&#039;)&lt;/b&gt;&lt;br/&gt;<br />     possible placeholders are &lt;ul&gt;<br />     &lt;li&gt; &#039;{D}&#039;  -&gt; current date (DD.MM.YYYY) &lt;/li&gt;<br />     &lt;li&gt; &#039;{T}&#039;  -&gt; current time (HH:ii) &lt;/li&gt;<br />     &lt;li&gt; &#039;{PN}&#039; -&gt; pagenumber &lt;/li&gt;<br />     &lt;li&gt; &#039;{NP}&#039; -&gt; total number of pages &lt;/li&gt;&lt;/ul&gt;<br />default footer is: &lt;b&gt;&#039;Page {PN}/{NP}\t{D}  {T}&#039; &lt;/b&gt; |


[[go to top]](#xpdf)

---
### setPageHeader
Set the pageheader of the document.
```php
public XPDF::setPageHeader(string $strTitle, string $strHeaderSubject = '', string $strLogo = '') : void

```
The title is printed in the left of the pageheader using the font set with XPDF:SetHeaderFont() <br/>
Optional the subject and/or the logo can be set.
Subject and logo can also be set using XPDF:SetSubject() and XPDF:SetLogo() <br/>
The page header is separated from the report by a double line.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTitle` | **string** | Title of the Report |
| `strHeaderSubject` | **string** | Subject of the Report |
| `strLogo` | **string** | Logo to print. |


**See Also:**
* [](class-)- XPDF:SetHeaderFont()  
* [](class-)- XPDF:SetSubject()  
* [](class-)- XPDF:SetLogo()  

[[go to top]](#xpdf)

---
### setPageSubject
Set the subject in the pageheader of the document.
```php
public XPDF::setPageSubject(string $strPageSubject) : void

```
The subject is printed in the left of the pageheader in the 2'nd line using the font set
with XPDF:SetSubjectFont() <br/>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPageSubject` | **string** |  |


**See Also:**
* [](class-)- XPDF:SetSubjectFont()  

[[go to top]](#xpdf)

---
### setRowColors
Set colors for text and drawing in the grid.
```php
public XPDF::setRowColors(string $strTextColor, string $strDrawColor, string $strFillColor, bool $bStripped = true) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTextColor` | **string** |  |
| `strDrawColor` | **string** |  |
| `strFillColor` | **string** |  |
| `bStripped` | **bool** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setRowFont
Set font for data rows.
```php
public XPDF::setRowFont(string $strFontname, string $strStyle, int $iSize) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFontname` | **string** |  |
| `strStyle` | **string** |  |
| `iSize` | **int** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setSubHeaderFont
Set font for sub headers.
```php
public XPDF::setSubHeaderFont(string $strFontname, string $strStyle, int $iSize) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFontname` | **string** |  |
| `strStyle` | **string** |  |
| `iSize` | **int** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setSubjectFont
Set font for subject in the page header.
```php
public XPDF::setSubjectFont(string $strFontname, string $strStyle, int $iSize) : void

```
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFontname` | **string** |  |
| `strStyle` | **string** |  |
| `iSize` | **int** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### setTimeFormat
Set the Time Format to use.
```php
public XPDF::setTimeFormat(string $strFormatT) : void

```
Format string corresponds to strftime() function. <br/>
<br/>
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFormatT` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

* http://www.php.net/manual/en/function.strftime.php - 
[[go to top]](#xpdf)

---
### setTotalsText
Set text for totals, subtotals and carry over row.
```php
public XPDF::setTotalsText(string $strTotals, string $strPageTotals = '', string $strCarryOver = '') : void

```
Following placeholders will be replaced: <ul>
<li>  {PN} -> current page  </li>
<li>  {PN-1} -> previous page </li></ul>
<b>!! Can be controled/overwritten through JSON-Format in InitGrid() !!</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTotals` | **string** |  |
| `strPageTotals` | **string** |  |
| `strCarryOver` | **string** |  |


**See Also:**
* [\SKien\XFPDF\XPDF::initGrid()](class-XPDF#initgrid)  

[[go to top]](#xpdf)

---
### startGroup
Starts group for new subtotals.
```php
public XPDF::startGroup(string $strTotals, string $strHeader = null) : void

```
Reset calculated subtotals and print subheader if strHeader is set

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strTotals` | **string** |  |
| `strHeader` | **string** |  |


[[go to top]](#xpdf)

---


## Inherited methods

### acceptPageBreak
Whenever a page break condition is met, the method is called, and the break is
issued or not depending on the returned value.
```php
public FPDF::acceptPageBreak() : bool

```
The default implementation returns a value according to the mode selected by
SetAutoPageBreak().
This method is called automatically and should not be called directly by the application.<br/>
<br/>
For usage in derived classes see example at http://www.fpdf.org/en/doc/acceptpagebreak.htm.


**Return Type:** *bool*



* http://www.fpdf.org/en/doc/acceptpagebreak.htm - 
[[go to top]](#xpdf)

---
### addFont
Imports a TrueType, OpenType or Type1 font and makes it available.
```php
public FPDF::addFont(string $family, string $style = '', string $file = '') : void

```
It is necessary to generate a font definition file first with the MakeFont utility.
The definition file (and the font file itself when embedding) must be present in
the font directory. If it is not found, the error "Could not include font definition file"
is raised.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `family` | **string** | Font family. The name can be chosen arbitrarily. If it is a standard family name, it will override the corresponding font. |
| `style` | **string** | Font style. &lt;br/&gt;<br />Possible values are (case insensitive): &lt;ul&gt;<br />&lt;li&gt; empty string: regular &lt;/li&gt;<br />&lt;li&gt; &#039;B&#039;: bold &lt;/li&gt;<br />&lt;li&gt; &#039;I&#039;: italic &lt;/li&gt;<br />&lt;li&gt; &#039;BI&#039; or &#039;IB&#039;: bold italic &lt;/li&gt;&lt;/ul&gt;<br />The default value is regular. &lt;br/&gt; |
| `file` | **string** | The font definition file. &lt;br/&gt;<br />By default, the name is built from the family and style, in lower case with no space. |


[[go to top]](#xpdf)

---
### addLink
Creates a new internal link and returns its identifier.
```php
public FPDF::addLink() : int

```
An internal link is a clickable area which directs to another place within the document.
The identifier can then be passed to Cell(), Write(), Image() or Link().
The destination is defined with SetLink().


**Return Type:** *int*



[[go to top]](#xpdf)

---
### addPage
Adds a new page to the document.
```php
public FPDF::addPage(string $orientation = '', string|array $size = '', int $rotation) : void

```
If a page is already present, the Footer() method is called first to output the
footer. Then the page is added, the current position set to the top-left corner
according to the left and top margins, and Header() is called to display the header.
The font which was set before calling is automatically restored. There is no need
to call SetFont() again if you want to continue with the same font. The same is
true for colors and line width.
The origin of the Y-position system is at the top-left corner and increasing
Y-positions go downwards.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `orientation` | **string** | Default page orientation. &lt;br/&gt;<br />Possible values are (case insensitive): &lt;ul&gt;<br />&lt;li&gt; &#039;P&#039; or &#039;Portrait&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;L&#039; or &#039;Landscape&#039; &lt;/li&gt;&lt;/ul&gt;<br />Default value is &#039;P&#039;. &lt;br/&gt; |
| `size` | **string &#124; array** | The size used for pages. &lt;br/&gt;<br />It can be either one of the following values (case insensitive): &lt;ul&gt;<br />&lt;li&gt; &#039;A3&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;A4&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;A5&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;Letter&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;Legal&#039; &lt;/li&gt;&lt;/ul&gt;<br />or an array containing the width and the height (expressed in the unit given by unit). &lt;br/&gt;<br />Default value is &#039;A4&#039;.  &lt;br/&gt; |
| `rotation` | **int** | Angle by which to rotate the page. &lt;br/&gt;<br />It must be a multiple of 90; positive values mean clockwise rotation. &lt;/br&gt;<br />The default value is 0. |


[[go to top]](#xpdf)

---
### aliasNbPages
Defines an alias for the total number of pages. It will be substituted as the document is closed.
```php
public FPDF::aliasNbPages(string $alias = '{nb}') : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `alias` | **string** | The alias. Default value: {nb}. |


[[go to top]](#xpdf)

---
### bookmark
Set bookmark at current position.
```php
public FPDF::bookmark(string $txt, bool $isUTF8 = false, int $level, int $y) : void

```
<b>from FPDF.org extension to create Bookmarks</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `txt` | **string** |  |
| `isUTF8` | **bool** |  |
| `level` | **int** |  |
| `y` | **int** |  |


[[go to top]](#xpdf)

---
### cell
Prints a cell (rectangular area) with optional borders, background color and character string.
```php
public FPDF::cell(float $w, float $h, string $txt = '', int|string $border, float $ln, string $align = '', bool $fill = false, string|int $link = '') : void

```
The upper-left corner of the cell corresponds to the current position. The text can be
aligned or centered. After the call, the current position moves to the right or to the next line.
It is possible to put a link on the text.
If automatic page breaking is enabled and the cell goes beyond the limit, a page break is done
before outputting.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `w` | **float** | Cell width. If 0, the cell extends up to the right margin. |
| `h` | **float** | Cell height. Default value: 0. |
| `txt` | **string** | String to print. Default value: empty string. |
| `border` | **int &#124; string** | Indicates if borders must be drawn around the cell. &lt;br/&gt;<br />The value can be either a number: &lt;ul&gt;<br />&lt;li&gt;0: no border &lt;/li&gt;<br />&lt;li&gt;1: frame &lt;/li&gt;&lt;/ul&gt;<br />or a string containing some or all of the following characters (in any order): &lt;ul&gt;<br />&lt;li&gt; &#039;L&#039;: left &lt;/li&gt;<br />&lt;li&gt; &#039;T&#039;: top &lt;/li&gt;<br />&lt;li&gt; &#039;R&#039;: right &lt;/li&gt;<br />&lt;li&gt; &#039;B&#039;: bottom &lt;/li&gt;&lt;/ul&gt;<br />Default value: 0. &lt;br/&gt; |
| `ln` | **float** | Indicates where the current position should go after the call. &lt;br/&gt;<br />Possible values are: &lt;ul&gt;<br />&lt;li&gt; 0: to the right &lt;/li&gt;<br />&lt;li&gt; 1: to the beginning of the next line &lt;/li&gt;<br />&lt;li&gt; 2: below &lt;/li&gt;&lt;/ul&gt;<br />Putting 1 is equivalent to putting 0 and calling Ln() just after. &lt;br/&gt;<br />Default value: 0. &lt;br/&gt; |
| `align` | **string** | Allows to center or align the text. &lt;br/&gt;<br />Possible values are: &lt;ul&gt;<br />&lt;li&gt; &#039;L&#039; or empty string: left align (default value) &lt;/li&gt;<br />&lt;li&gt; &#039;C&#039;: center &lt;/li&gt;<br />&lt;li&gt; &#039;R&#039;: right align &lt;/li&gt;&lt;/ul&gt; |
| `fill` | **bool** | Indicates if the cell background must be painted (true) or transparent (false). &lt;br/&gt;<br />If set to true, current FillColor is used for the background. &lt;br/&gt;<br />Default value: false. &lt;br/&gt; |
| `link` | **string &#124; int** | URL or identifier for internal link created by AddLink(). |


[[go to top]](#xpdf)

---
### close
Terminates the PDF document.
```php
public FPDF::close() : void

```
It is not necessary to call this method explicitly because Output() does it
automatically. If the document contains no page, AddPage() is called to prevent
from getting an invalid document.



[[go to top]](#xpdf)

---
### error
This method is automatically called in case of a fatal error.
```php
public FPDF::error(string $msg) : void

```
It simply throws an exception with the provided message.
An inherited class may override it to customize the error handling but
the method should never return, otherwise the resulting document would probably be invalid.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `msg` | **string** | The error message. |


[[go to top]](#xpdf)

---
### footer
This method is used to render the page footer.
```php
public FPDF::footer() : void

```
It is automatically called by AddPage() and Close() and should not be called
directly by the application. The implementation in FPDF is empty, so you have to
subclass it and override the method if you want a specific processing.



[[go to top]](#xpdf)

---
### getPageHeight
Get current page height.
```php
public FPDF::getPageHeight() : float

```



**Return Type:** *float*



[[go to top]](#xpdf)

---
### getPageWidth
Get current page width.
```php
public FPDF::getPageWidth() : float

```



**Return Type:** *float*



[[go to top]](#xpdf)

---
### getStringWidth
Returns the length of a string in user unit for current Font.
```php
public FPDF::getStringWidth(string $s) : float

```
A font must be selected.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `s` | **string** | The string whose length is to be computed. |

**Return Type:** *float*



[[go to top]](#xpdf)

---
### getX
Get current x position.
```php
public FPDF::getX() : float

```



**Return Type:** *float*



[[go to top]](#xpdf)

---
### getY
Get current Y position.
```php
public FPDF::getY() : float

```



**Return Type:** *float*



[[go to top]](#xpdf)

---
### header
This method is used to render the page header.
```php
public FPDF::header() : void

```
It is automatically called by AddPage() and should not be called directly by the
application. The implementation in FPDF is empty, so you have to subclass it and
override the method if you want a specific processing.



[[go to top]](#xpdf)

---
### image
Puts an image.
```php
public FPDF::image(string $file, float $x = null, float $y = null, float $w, float $h, string $type = '', string|int $link = '') : void

```
The size it will take on the page can be specified in different ways: <ul>
<li> explicit width and height (expressed in user unit or dpi) </li>
<li> one explicit dimension, the other being calculated automatically in order to keep the original proportions </li>
<li> no explicit dimension, in which case the image is put at 96 dpi </li></ul>
Supported formats are JPEG, PNG and GIF. <b>The GD extension is required for GIF.</b><br/>
For JPEGs, all flavors are allowed: <ul>
<li> gray scales </li>
<li> true colors (24 bits) </li>
<li> CMYK (32 bits) </li></ul>
For PNGs, are allowed: <ul>
<li> gray scales on at most 8 bits (256 levels) </li>
<li> indexed colors </li>
<li> true colors (24 bits) </li></ul>
For GIFs: in case of an animated GIF, only the first frame is displayed. <br/><br/>
Transparency is supported. <br/><br/>
The format can be specified explicitly or inferred from the file extension. <br/><br/>
It is possible to put a link on the image. <br/><br/>
<b>Remark:</b> if an image is used several times, only one copy is embedded in the file.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `file` | **string** | Path or URL of the image. |
| `x` | **float** | X-position of the upper-left corner. &lt;br/&gt; &lt;br/&gt;<br />If not specified or equal to null, the current X-position is used. &lt;br/&gt; |
| `y` | **float** | Y-position of the upper-left corner. &lt;br/&gt;<br />If not specified or equal to null, the current Y-position is used; &lt;br/&gt;<br />moreover, a page break is triggered first if necessary (in case automatic page breaking is enabled) and, &lt;br/&gt;<br />after the call, the current Y-position is moved to the bottom of the image. &lt;br/&gt; |
| `w` | **float** | Width of the image in the page. &lt;br/&gt;<br />There are three cases: &lt;ul&gt;<br />&lt;li&gt; If the value is positive, it represents the width in user unit &lt;/li&gt;<br />&lt;li&gt; If the value is negative, the absolute value represents the horizontal resolution in dpi &lt;/li&gt;<br />&lt;li&gt; If the value is not specified or equal to zero, it is automatically calculated &lt;/li&gt;&lt;ul&gt; |
| `h` | **float** | Height of the image in the page. &lt;br/&gt;<br />There are three cases: &lt;ul&gt;<br />&lt;li&gt; If the value is positive, it represents the height in user unit &lt;/li&gt;<br />&lt;li&gt; If the value is negative, the absolute value represents the vertical resolution in dpi &lt;/li&gt;<br />&lt;li&gt; If the value is not specified or equal to zero, it is automatically calculated &lt;/li&gt;&lt;ul&gt; |
| `type` | **string** | Image format. &lt;br/&gt;<br />Possible values are (case insensitive): &lt;ul&gt;<br />&lt;li&gt; JPG &lt;/li&gt;<br />&lt;li&gt; JPEG &lt;/li&gt;<br />&lt;li&gt; PNG &lt;/li&gt;<br />&lt;li&gt; GIF &lt;/li&gt;&lt;/ul&gt;<br />If not specified, the type is inferred from the file extension. &lt;br/&gt; |
| `link` | **string &#124; int** | URL or identifier for internal link created by AddLink(). |


[[go to top]](#xpdf)

---
### line
Draws a line between two points.
```php
public FPDF::line(float $x1, float $y1, float $x2, float $y2) : void

```
The X/Y-positions refer to the top left corner of the page.
Set margins are NOT taken into account.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x1` | **float** | X-position upper left corner |
| `y1` | **float** | Y-position upper left corner |
| `x2` | **float** | X-position lower right corner |
| `y2` | **float** | Y-position lower right corner |


[[go to top]](#xpdf)

---
### link
Puts a link on a rectangular area of the page.
```php
public FPDF::link(float $x, float $y, float $w, float $h, string|int $link) : void

```
Text or image links are generally put via Cell(), Write() or Image(), but this
method can be useful for instance to define a clickable area inside an image.
Target can be an external URL or an internal link ID created and specified by AddLink()/SetLink()

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float** | X-position |
| `y` | **float** | Y-position |
| `w` | **float** | Width |
| `h` | **float** | Height |
| `link` | **string &#124; int** | URL or link-ID |


[[go to top]](#xpdf)

---
### ln
Performs a line break.
```php
public FPDF::ln(float $h = null) : void

```
The current X-position goes back to the left margin and the Y-position increases by
the amount passed in parameter.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `h` | **float** | The height of the break. &lt;br/&gt;<br />By default, the value equals the height of the last printed cell. |


[[go to top]](#xpdf)

---
### multiCell
This method allows printing text with line breaks.
```php
public FPDF::multiCell(float $w, float $h, string $txt, int|string $border, string $align = 'J', bool $fill = false) : void

```
They can be automatic (as soon as the text reaches the right border of the cell) or
explicit (via the \n character).
As many cells as necessary are output, one below the other.
Text can be aligned, centered or justified. The cell block can be framed and the background painted.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `w` | **float** | Cell width. If 0, the cell extends up to the right margin. |
| `h` | **float** | Cell height. Default value: 0. |
| `txt` | **string** | String to print. Default value: empty string. |
| `border` | **int &#124; string** | Indicates if borders must be drawn around the cell. &lt;br/&gt;<br />The value can be either a number: &lt;ul&gt;<br />&lt;li&gt;0: no border &lt;/li&gt;<br />&lt;li&gt;1: frame &lt;/li&gt;&lt;/ul&gt;<br />or a string containing some or all of the following characters (in any order): &lt;ul&gt;<br />&lt;li&gt; &#039;L&#039;: left &lt;/li&gt;<br />&lt;li&gt; &#039;T&#039;: top &lt;/li&gt;<br />&lt;li&gt; &#039;R&#039;: right &lt;/li&gt;<br />&lt;li&gt; &#039;B&#039;: bottom &lt;/li&gt;&lt;/ul&gt;<br />Default value: 0. &lt;br/&gt; |
| `align` | **string** | Allows to center or align the text. &lt;br/&gt;<br />Possible values are: &lt;ul&gt;<br />&lt;li&gt; &#039;L&#039; or empty string: left align (default value) &lt;/li&gt;<br />&lt;li&gt; &#039;C&#039;: center &lt;/li&gt;<br />&lt;li&gt; &#039;R&#039;: right align &lt;/li&gt;&lt;/ul&gt; |
| `fill` | **bool** | Indicates if the cell background must be painted (true) or transparent (false). &lt;br/&gt;<br />If set to true, current FillColor is used for the background. &lt;br/&gt;<br />Default value: false. |


[[go to top]](#xpdf)

---
### output
Send the document to a given destination: browser, file or string.
```php
public FPDF::output(string $dest = '', string $name = '', bool $isUTF8 = false) : string

```
In the case of a browser, the PDF viewer may be used or a download may be forced.
The method first calls Close() if necessary to terminate the document.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `dest` | **string** | Destination where to send the document. &lt;br/&gt;<br />It can be one of the following: &lt;ul&gt;<br />&lt;li&gt; &#039;I&#039;: send the file inline to the browser. The PDF viewer is used if available. &lt;/li&gt;<br />&lt;li&gt; &#039;D&#039;: send to the browser and force a file download with the name given by name. &lt;/li&gt;<br />&lt;li&gt; &#039;F&#039;: save to a local file with the name given by name (may include a path). &lt;/li&gt;<br />&lt;li&gt; &#039;S&#039;: return the document as a string. &lt;/li&gt;&lt;/ul&gt;<br />The default value is I. &lt;br/&gt; |
| `name` | **string** | The name of the file. It is ignored in case of destination &#039;S&#039;. &lt;br/&gt;<br />The default value is doc.pdf. &lt;br/&gt; |
| `isUTF8` | **bool** | Indicates if name is encoded in ISO-8859-1 (false) or UTF-8 (true). &lt;br/&gt;<br />Only used for destinations I and D. &lt;br/&gt;<br />The default value is false. &lt;br/&gt; |

**Return Type:** *string*



[[go to top]](#xpdf)

---
### pageNo
Returns the current page number.
```php
public FPDF::pageNo() : int

```



**Return Type:** *int*



[[go to top]](#xpdf)

---
### rect
Outputs a rectangle.
```php
public FPDF::rect(float $x, float $y, float $w, float $h, string $style = '') : void

```
It can be drawn (border only), filled (with no border) or both.
The X/Y-position refer to the top left corner of the page.
Set margins are NOT taken into account.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float** | X-position upper left corner |
| `y` | **float** | Y-position upper left corner |
| `w` | **float** | Width |
| `h` | **float** | Height |
| `style` | **string** | Style of rendering. &lt;br/&gt;<br />Possible values are: &lt;ul&gt;<br />&lt;li&gt;   &#039;D&#039; or empty string: draw the shape. This is the default value. &lt;/li&gt;<br />&lt;li&gt;   &#039;F&#039;: fill. &lt;/li&gt;<br />&lt;li&gt;   &#039;DF&#039; or &#039;FD&#039;: draw the shape and fill. &lt;/li&gt;&lt;/ul&gt; |


[[go to top]](#xpdf)

---
### setAuthor
Defines the author of the document.
```php
public FPDF::setAuthor(string $author, bool $isUTF8 = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `author` | **string** |  |
| `isUTF8` | **bool** | Indicates if the string is encoded in ISO-8859-1 (false) or UTF-8 (true). Default value: false. |


[[go to top]](#xpdf)

---
### setAutoPageBreak
Enables or disables the automatic page breaking mode.
```php
public FPDF::setAutoPageBreak(bool $auto, float $margin) : void

```
When enabling, the second parameter is the distance from the bottom of the page
that defines the triggering limit.
By default, the mode is on and the margin is 2 cm.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `auto` | **bool** | indicating if mode should be on or off. |
| `margin` | **float** | Distance from the bottom of the page. |


[[go to top]](#xpdf)

---
### setCompression
Activates or deactivates page compression.
```php
public FPDF::setCompression(bool $compress) : void

```
When activated, the internal representation of each page is compressed, which leads to
a compression ratio of about 2 for the resulting document.
Compression is on by default. <br/>
<br/>
<b>Note: the Zlib extension is required for this feature. If not present, compression will be turned off.</b>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `compress` | **bool** |  |


[[go to top]](#xpdf)

---
### setCreator
Defines the creator of the document. This is typically the name of the application that generates the PDF.
```php
public FPDF::setCreator(string $creator, bool $isUTF8 = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `creator` | **string** |  |
| `isUTF8` | **bool** | Indicates if the string is encoded in ISO-8859-1 (false) or UTF-8 (true). Default value: false. |


[[go to top]](#xpdf)

---
### setDisplayMode
Defines the way the document is to be displayed by the viewer.
```php
public FPDF::setDisplayMode(string|float $zoom, string $layout = 'default') : void

```
The zoom level can be set: <br/>
pages can be displayed <ul>
<li> entirely on screen </li>
<li> occupy the full width of the window </li>
<li> use real size </li>
<li> be scaled by a specific zooming factor </li>
<li> or use viewer default (configured in the Preferences menu of Adobe Reader). </li></ul>
The page layout can be specified too: <ul>
<li> single at once </li>
<li> continuous display </li>
<li> two columns </li>
<li> or viewer default. </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `zoom` | **string &#124; float** | The zoom to use. &lt;br/&gt;<br />It can be one of the following string values: &lt;ul&gt;<br />&lt;li&gt; &#039;fullpage&#039;: displays the entire page on screen &lt;/li&gt;<br />&lt;li&gt; &#039;fullwidth&#039;: uses maximum width of window &lt;/li&gt;<br />&lt;li&gt; &#039;real&#039;: uses real size (equivalent to 100% zoom) &lt;/li&gt;<br />&lt;li&gt; &#039;default&#039;: uses viewer default mode &lt;/li&gt;<br />&lt;li&gt; or a number indicating the zooming factor to use. &lt;/li&gt;&lt;/ul&gt; |
| `layout` | **string** | The page layout. Possible values are: &lt;ul&gt;<br />&lt;li&gt; &#039;single&#039;: displays one page at once &lt;/li&gt;<br />&lt;li&gt; &#039;continuous&#039;: displays pages continuously &lt;/li&gt;<br />&lt;li&gt; &#039;two&#039;: displays two pages on two columns &lt;/li&gt;<br />&lt;li&gt; &#039;defaul&#039;t: uses viewer default mode &lt;/li&gt;&lt;/ul&gt;<br />Default value is default. |


[[go to top]](#xpdf)

---
### setDrawColor
Defines the color used for all drawing operations (lines, rectangles and cell borders).
```php
public FPDF::setDrawColor(int $r, int $g = null, int $b = null) : void

```
It can be expressed in RGB components or gray scale. The method can be called before
the first page is created and the value is retained from page to page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `r` | **int** | If g and b are given, red component; if not, indicates the gray level. Value between 0 and 255. |
| `g` | **int** | Green component (between 0 and 255). |
| `b` | **int** | Blue component (between 0 and 255). |


[[go to top]](#xpdf)

---
### setFillColor
Defines the color used for all filling operations (filled rectangles and cell backgrounds).
```php
public FPDF::setFillColor(int $r, int $g = null, int $b = null) : void

```
It can be expressed in RGB components or gray scale. The method can be called before the
first page is created and the value is retained from page to page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `r` | **int** | If g and b are given, red component; if not, indicates the gray level. Value between 0 and 255. |
| `g` | **int** | Green component (between 0 and 255). |
| `b` | **int** | Blue component (between 0 and 255). |


[[go to top]](#xpdf)

---
### setFont
Sets the font used to print character strings.
```php
public FPDF::setFont(string $family, string $style = '', float $size) : void

```
It is mandatory to call this method at least once before printing text or the
resulting document would not be valid.
The font can be either a standard one or a font added via the AddFont() method.
Standard fonts use the Windows encoding cp1252 (Western Europe).
The method can be called before the first page is created and the font is kept from page to page.
If you just wish to change the current font size, it is simpler to call SetFontSize().<br/>

<b>Note:</b><br/>
the font definition files must be accessible.
They are searched successively in: <ul>
<li> The directory defined by the FPDF_FONTPATH constant (if this constant is defined) </li>
<li> The 'font' directory located in the same directory as fpdf.php (if it exists) </li>
<li> The directories accessible through include() </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `family` | **string** | Family font. &lt;br/&gt;<br />It can be either a name defined by AddFont() or one of the standard families (case insensitive): &lt;ul&gt;<br />&lt;li&gt; &#039;Courier&#039; (fixed-width) &lt;/li&gt;<br />&lt;li&gt; &#039;Helvetica&#039; or &#039;Arial&#039; (synonymous; sans serif) &lt;/li&gt;<br />&lt;li&gt; &#039;Times&#039; (serif) &lt;/li&gt;<br />&lt;li&gt; &#039;Symbol&#039; (symbolic) &lt;/li&gt;<br />&lt;li&gt; &#039;ZapfDingbats&#039; (symbolic)&lt;/li&gt;&lt;/ul&gt;<br />It is also possible to pass an empty string. In that case, the current family is kept.&lt;br/&gt; |
| `style` | **string** | Font style. &lt;br&gt;<br />ossible values are (case insensitive): &lt;ul&gt;<br />&lt;li&gt; empty string: regular &lt;/li&gt;<br />&lt;li&gt; &#039;B&#039;: bold &lt;/li&gt;<br />&lt;li&gt; &#039;I&#039;: italic &lt;/li&gt;<br />&lt;li&gt; &#039;U&#039;: underline &lt;/li&gt;<br />&lt;li&gt; or any combination. &lt;/li&gt;&lt;/ul&gt;<br />The default value is regular. Bold and italic styles do not apply to Symbol and ZapfDingbats.&lt;br/&gt; |
| `size` | **float** | Font size in points. &lt;br/&gt;<br />The default value is the current size. &lt;br/&gt;<br />If no size has been specified since the beginning of the document, the value taken is 12. |


[[go to top]](#xpdf)

---
### setFontSize
Defines the size of the current font.
```php
public FPDF::setFontSize(float $size) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `size` | **float** | The size (in points). |


[[go to top]](#xpdf)

---
### setKeywords
Associates keywords with the document, generally in the form 'keyword1 keyword2 ...'.
```php
public FPDF::setKeywords(string $keywords, bool $isUTF8 = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `keywords` | **string** |  |
| `isUTF8` | **bool** | Indicates if the string is encoded in ISO-8859-1 (false) or UTF-8 (true). Default value: false. |


[[go to top]](#xpdf)

---
### setLeftMargin
Defines the left margin.
```php
public FPDF::setLeftMargin(float $margin) : void

```
The method can be called before creating the first page.
If the current X-position gets out of page, it is brought back to the margin.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `margin` | **float** | Left margin. |


[[go to top]](#xpdf)

---
### setLineWidth
Defines the line width.
```php
public FPDF::setLineWidth(float $width) : void

```
By default, the value equals 0.2 mm. The method can be called before the first
page is created and the value is retained from page to page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `width` | **float** |  |


[[go to top]](#xpdf)

---
### setLink
Defines the page and position a link points to.
```php
public FPDF::setLink(int $link, float $y, int $page = -1) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `link` | **int** | The link identifier created by AddLink(). |
| `y` | **float** | Y-position of target position; -1 indicates the current position. The default value is 0 (top of page). |
| `page` | **int** | Number of target page; -1 indicates the current page. This is the default value. |


[[go to top]](#xpdf)

---
### setMargins
Defines the left, top and right margins.
```php
public FPDF::setMargins(float $left, float $top, float $right = null) : void

```
By default, they equal 1 cm. Call this method to change them.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `left` | **float** | Left margin. |
| `top` | **float** | Top margin. |
| `right` | **float** | Right margin. Default value is the left one. |


[[go to top]](#xpdf)

---
### setRightMargin
Defines the right margin.
```php
public FPDF::setRightMargin(float $margin) : void

```
The method can be called before creating the first page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `margin` | **float** |  |


[[go to top]](#xpdf)

---
### setSubject
Defines the subject of the document.
```php
public FPDF::setSubject(string $subject, bool $isUTF8 = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `subject` | **string** |  |
| `isUTF8` | **bool** | Indicates if the string is encoded in ISO-8859-1 (false) or UTF-8 (true). Default value: false. |


[[go to top]](#xpdf)

---
### setTextColor
Defines the color used for text.
```php
public FPDF::setTextColor(int $r, int $g = null, int $b = null) : void

```
It can be expressed in RGB components or gray scale. The method can be called before the
first page is created and the value is retained from page to page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `r` | **int** | If g and b are given, red component; if not, indicates the gray level. Value between 0 and 255. |
| `g` | **int** | Green component (between 0 and 255). |
| `b` | **int** | Blue component (between 0 and 255). |


[[go to top]](#xpdf)

---
### setTitle
Defines the title of the document.
```php
public FPDF::setTitle(string $title, bool $isUTF8 = false) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `title` | **string** | The title. |
| `isUTF8` | **bool** | Indicates if the string is encoded in ISO-8859-1 (false) or UTF-8 (true). Default value: false. |


[[go to top]](#xpdf)

---
### setTopMargin
Defines the top margin.
```php
public FPDF::setTopMargin(float $margin) : void

```
The method can be called before creating the first page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `margin` | **float** |  |


[[go to top]](#xpdf)

---
### setX
Set new X position.
```php
public FPDF::setX(float $x) : void

```
If the passed value is negative, it is relative to the right of the page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float** |  |


[[go to top]](#xpdf)

---
### setXY
Set new X and Y position.
```php
public FPDF::setXY(float $x, float $y) : void

```
If the passed values are negative, they are relative respectively to the right and bottom of the page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float** |  |
| `y` | **float** |  |


[[go to top]](#xpdf)

---
### setY
Set new Y position and optionally moves the current X-position back to the left margin.
```php
public FPDF::setY(float $y, bool $resetX = true) : void

```
If the passed value is negative, it is relative to the bottom of the page.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `y` | **float** |  |
| `resetX` | **bool** |  |


[[go to top]](#xpdf)

---
### text
Prints a character string.
```php
public FPDF::text(float $x, float $y, string $txt) : void

```
The origin is on the left of the first character, on the baseline.
This method allows to place a string precisely on the page, but it is usually
easier to use Cell(), MultiCell() or Write() which are the standard methods
to print text.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `x` | **float** | X-position |
| `y` | **float** | Y-position |
| `txt` | **string** | String to print. |


[[go to top]](#xpdf)

---
### write
This method prints text from the current position.
```php
public FPDF::write(float $h, string $txt, string|int $link = '') : void

```
When the right margin is reached (or the \n character is met) a line break occurs
and text continues from the left margin. Upon method exit, the current position
is left just at the end of the text.
It is possible to put a link on the text.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `h` | **float** | Line height. |
| `txt` | **string** | String to print. |
| `link` | **string &#124; int** | URL or identifier for internal link created by AddLink(). |


[[go to top]](#xpdf)

---

