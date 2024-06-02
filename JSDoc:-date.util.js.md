## Functions

<dl>
<dt><a href="#getCurrentDate">getCurrentDate()</a> ⇒ <code>string</code></dt>
<dd><p>Gets the current date in the format &quot;Month Day, Year&quot;.</p>
</dd>
<dt><a href="#formatDateToMonthDayYear">formatDateToMonthDayYear(year, month, day)</a> ⇒ <code>string</code></dt>
<dd><p>Formats a given date to a string representation in the format Month Day, Year.</p>
</dd>
<dt><a href="#getMonthYear">getMonthYear(month, year)</a> ⇒ <code>string</code></dt>
<dd><p>Formats a given month and year to a string representation in the format Month Year.</p>
</dd>
<dt><a href="#formatDateToYYYYMMDD">formatDateToYYYYMMDD(dateString)</a> ⇒ <code>string</code></dt>
<dd><p>Formats a date string to &quot;YYYYMMDD&quot;.</p>
</dd>
<dt><a href="#isCurrentDate">isCurrentDate(year, month, day)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if the specified date is the current date.</p>
</dd>
<dt><a href="#isCurrentMonth">isCurrentMonth(year, month)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if the specified year and month are the current year and month.</p>
</dd>
<dt><a href="#isInFuture">isInFuture(year, month, day)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if a given date is in the future compared to the current date.</p>
</dd>
</dl>

<a name="getCurrentDate"></a>

## getCurrentDate() ⇒ <code>string</code>
Gets the current date in the format "Month Day, Year".

**Kind**: global function  
**Returns**: <code>string</code> - The current date formatted as "Month Day, Year".  
<a name="formatDateToMonthDayYear"></a>

## formatDateToMonthDayYear(year, month, day) ⇒ <code>string</code>
Formats a given date to a string representation in the format Month Day, Year.

**Kind**: global function  
**Returns**: <code>string</code> - The formatted date string.  

| Param | Type | Description |
| --- | --- | --- |
| year | <code>number</code> | The year. |
| month | <code>number</code> | The month (0-indexed). |
| day | <code>number</code> | The day of the month. |

<a name="getMonthYear"></a>

## getMonthYear(month, year) ⇒ <code>string</code>
Formats a given month and year to a string representation in the format Month Year.

**Kind**: global function  
**Returns**: <code>string</code> - The formatted month and year string.  

| Param | Type | Description |
| --- | --- | --- |
| month | <code>number</code> | The month (0-indexed). |
| year | <code>number</code> | The year. |

<a name="formatDateToYYYYMMDD"></a>

## formatDateToYYYYMMDD(dateString) ⇒ <code>string</code>
Formats a date string to "YYYYMMDD".

**Kind**: global function  
**Returns**: <code>string</code> - The formatted date string in "YYYYMMDD" format.  

| Param | Type | Description |
| --- | --- | --- |
| dateString | <code>string</code> | The date string to format. |

<a name="isCurrentDate"></a>

## isCurrentDate(year, month, day) ⇒ <code>boolean</code>
Checks if the specified date is the current date.

**Kind**: global function  
**Returns**: <code>boolean</code> - True if the specified date is the current date; otherwise, false.  

| Param | Type | Description |
| --- | --- | --- |
| year | <code>number</code> | The year to check. |
| month | <code>number</code> | The month to check (0-indexed). |
| day | <code>number</code> | The day of the month to check. |

<a name="isCurrentMonth"></a>

## isCurrentMonth(year, month) ⇒ <code>boolean</code>
Checks if the specified year and month are the current year and month.

**Kind**: global function  
**Returns**: <code>boolean</code> - True if the specified year and month are the current year and month; otherwise, false.  

| Param | Type | Description |
| --- | --- | --- |
| year | <code>number</code> | The year to check. |
| month | <code>number</code> | The month to check (0-indexed). |

<a name="isInFuture"></a>

## isInFuture(year, month, day) ⇒ <code>boolean</code>
Checks if a given date is in the future compared to the current date.

**Kind**: global function  
**Returns**: <code>boolean</code> - True if the date is in the future; otherwise, false.  

| Param | Type | Description |
| --- | --- | --- |
| year | <code>number</code> | The year. |
| month | <code>number</code> | The month (0-indexed). |
| day | <code>number</code> | The day of the month. |

