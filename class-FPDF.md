<a name="fpdf"></a>
Full name:     **\OPlathey\FPDF\FPDF**    

---

****








## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |This is the class constructor.|
| [acceptPageBreak](#acceptpagebreak) |Whenever a page break condition is met, the method is called, and the break is issued or not depending on the returned value.|
| [addFont](#addfont) |Imports a TrueType, OpenType or Type1 font and makes it available.|
| [addLink](#addlink) |Creates a new internal link and returns its identifier.|
| [addPage](#addpage) |Adds a new page to the document.|
| [aliasNbPages](#aliasnbpages) |Defines an alias for the total number of pages. It will be substituted as the document is closed.|
| [bookmark](#bookmark) |Set bookmark at current position.|
| [cell](#cell) |Prints a cell (rectangular area) with optional borders, background color and character string.|
| [close](#close) |Terminates the PDF document.|
| [error](#error) |This method is automatically called in case of a fatal error.|
| [footer](#footer) |This method is used to render the page footer.|
| [getPageHeight](#getpageheight) |Get current page height.|
| [getPageWidth](#getpagewidth) |Get current page width.|
| [getStringWidth](#getstringwidth) |Returns the length of a string in user unit for current Font.|
| [getX](#getx) |Get current x position.|
| [getY](#gety) |Get current Y position.|
| [header](#header) |This method is used to render the page header.|
| [image](#image) |Puts an image.|
| [line](#line) |Draws a line between two points.|
| [link](#link) |Puts a link on a rectangular area of the page.|
| [ln](#ln) |Performs a line break.|
| [multiCell](#multicell) |This method allows printing text with line breaks.|
| [output](#output) |Send the document to a given destination: browser, file or string.|
| [pageNo](#pageno) |Returns the current page number.|
| [rect](#rect) |Outputs a rectangle.|
| [setAuthor](#setauthor) |Defines the author of the document.|
| [setAutoPageBreak](#setautopagebreak) |Enables or disables the automatic page breaking mode.|
| [setCompression](#setcompression) |Activates or deactivates page compression.|
| [setCreator](#setcreator) |Defines the creator of the document. This is typically the name of the application that generates the PDF.|
| [setDisplayMode](#setdisplaymode) |Defines the way the document is to be displayed by the viewer.|
| [setDrawColor](#setdrawcolor) |Defines the color used for all drawing operations (lines, rectangles and cell borders).|
| [setFillColor](#setfillcolor) |Defines the color used for all filling operations (filled rectangles and cell backgrounds).|
| [setFont](#setfont) |Sets the font used to print character strings.|
| [setFontSize](#setfontsize) |Defines the size of the current font.|
| [setKeywords](#setkeywords) |Associates keywords with the document, generally in the form 'keyword1 keyword2 ...'.|
| [setLeftMargin](#setleftmargin) |Defines the left margin.|
| [setLineWidth](#setlinewidth) |Defines the line width.|
| [setLink](#setlink) |Defines the page and position a link points to.|
| [setMargins](#setmargins) |Defines the left, top and right margins.|
| [setRightMargin](#setrightmargin) |Defines the right margin.|
| [setSubject](#setsubject) |Defines the subject of the document.|
| [setTextColor](#settextcolor) |Defines the color used for text.|
| [setTitle](#settitle) |Defines the title of the document.|
| [setTopMargin](#settopmargin) |Defines the top margin.|
| [setX](#setx) |Set new X position.|
| [setXY](#setxy) |Set new X and Y position.|
| [setY](#sety) |Set new Y position and optionally moves the current X-position back to the left margin.|
| [text](#text) |Prints a character string.|
| [write](#write) |This method prints text from the current position.|

## Methods

### __construct
This is the class constructor.
```php
public FPDF::__construct(string $orientation = 'P', string $unit = 'mm', string|array $size = 'A4')
```
It allows to set up the page size, the orientation and the unit of measure used
in all methods (except for font sizes).

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `orientation` | **string** | Default page orientation. &lt;br/&gt;<br />Possible values are (case insensitive): &lt;ul&gt;<br />&lt;li&gt;   &#039;P&#039; or &#039;Portrait&#039; &lt;/li&gt;<br />&lt;li&gt;   &#039;L&#039; or &#039;Landscape&#039; &lt;/li&gt;&lt;/ul&gt;<br />Default value is &#039;P&#039;. &lt;br/&gt; |
| `unit` | **string** | User unit.  &lt;br/&gt;<br />Possible values are: &lt;ul&gt;<br />&lt;li&gt;   &#039;pt&#039;: point,  &lt;/li&gt;<br />&lt;li&gt;   &#039;mm&#039;: millimeter,  &lt;/li&gt;<br />&lt;li&gt;   &#039;cm&#039;: centimeter,  &lt;/li&gt;<br />&lt;li&gt;   &#039;in&#039;: inch &lt;/li&gt;&lt;/ul&gt;<br />A point equals 1/72 of inch, that is to say about 0.35 mm (an inch being 2.54 cm). &lt;br/&gt;<br />This is a very common unit in typography; font sizes are expressed in that unit. &lt;br/&gt;<br />Default value is &#039;mm&#039;. &lt;br/&gt; |
| `size` | **string &#124; array** | The size used for pages. &lt;br/&gt;<br />It can be either one of the following values (case insensitive): &lt;ul&gt;<br />&lt;li&gt; &#039;A3&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;A4&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;A5&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;Letter&#039; &lt;/li&gt;<br />&lt;li&gt; &#039;Legal&#039; &lt;/li&gt;&lt;/ul&gt;<br />or an array containing the width and the height (expressed in the unit given by unit). &lt;br/&gt;<br />Default value is &#039;A4&#039;. |


[[go to top]](#fpdf)

---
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
[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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



[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

---
### close
Terminates the PDF document.
```php
public FPDF::close() : void

```
It is not necessary to call this method explicitly because Output() does it
automatically. If the document contains no page, AddPage() is called to prevent
from getting an invalid document.



[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

---
### footer
This method is used to render the page footer.
```php
public FPDF::footer() : void

```
It is automatically called by AddPage() and Close() and should not be called
directly by the application. The implementation in FPDF is empty, so you have to
subclass it and override the method if you want a specific processing.



[[go to top]](#fpdf)

---
### getPageHeight
Get current page height.
```php
public FPDF::getPageHeight() : float

```



**Return Type:** *float*



[[go to top]](#fpdf)

---
### getPageWidth
Get current page width.
```php
public FPDF::getPageWidth() : float

```



**Return Type:** *float*



[[go to top]](#fpdf)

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



[[go to top]](#fpdf)

---
### getX
Get current x position.
```php
public FPDF::getX() : float

```



**Return Type:** *float*



[[go to top]](#fpdf)

---
### getY
Get current Y position.
```php
public FPDF::getY() : float

```



**Return Type:** *float*



[[go to top]](#fpdf)

---
### header
This method is used to render the page header.
```php
public FPDF::header() : void

```
It is automatically called by AddPage() and should not be called directly by the
application. The implementation in FPDF is empty, so you have to subclass it and
override the method if you want a specific processing.



[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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



[[go to top]](#fpdf)

---
### pageNo
Returns the current page number.
```php
public FPDF::pageNo() : int

```



**Return Type:** *int*



[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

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


[[go to top]](#fpdf)

---

