## Functions

<dl>
<dt><a href="#createRow">createRow()</a> ⇒ <code>HTMLDivElement</code></dt>
<dd><p>Creates a new HTML div element representing a calendar row.</p>
</dd>
<dt><a href="#createDay">createDay(year, month, day)</a> ⇒ <code>HTMLAnchorElement</code></dt>
<dd><p>Creates a new HTML link-button element representing a day with a link to the journal entry page.</p>
</dd>
<dt><a href="#changeMonth">changeMonth(offset)</a></dt>
<dd><p>Changes the current month by the specified offset and updates the current month and year.</p>
</dd>
<dt><a href="#renderCalendar">renderCalendar(month, year, datesContainer, monthYear)</a></dt>
<dd><p>Renders a calendar for the specified month and year.</p>
</dd>
<dt><a href="#entryIsEmpty">entryIsEmpty(entry)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if an entry is empty (no stored content).</p>
</dd>
</dl>

<a name="createRow"></a>

## createRow() ⇒ <code>HTMLDivElement</code>
Creates a new HTML div element representing a calendar row.

**Kind**: global function  
**Returns**: <code>HTMLDivElement</code> - The newly created row element.  
<a name="createDay"></a>

## createDay(year, month, day) ⇒ <code>HTMLAnchorElement</code>
Creates a new HTML link-button element representing a day with a link to the journal entry page.

**Kind**: global function  
**Returns**: <code>HTMLAnchorElement</code> - The link element containing the day button.  

| Param | Type | Description |
| --- | --- | --- |
| year | <code>number</code> | The year. |
| month | <code>number</code> | The month (0-indexed). |
| day | <code>number</code> | The day of the month. |

<a name="changeMonth"></a>

## changeMonth(offset)
Changes the current month by the specified offset and updates the current month and year.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| offset | <code>number</code> | The number of months to offset (positive or negative). |

<a name="renderCalendar"></a>

## renderCalendar(month, year, datesContainer, monthYear)
Renders a calendar for the specified month and year.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| month | <code>number</code> | The month (0-indexed). |
| year | <code>number</code> | The year. |
| datesContainer | <code>HTMLElement</code> | The container element to render the dates in. |
| monthYear | <code>HTMLElement</code> | The element to display the month and year. |

<a name="entryIsEmpty"></a>

## entryIsEmpty(entry) ⇒ <code>boolean</code>
Checks if an entry is empty (no stored content).

**Kind**: global function  
**Returns**: <code>boolean</code> - True if the entry is empty; otherwise, false.  

| Param | Type | Description |
| --- | --- | --- |
| entry | <code>object</code> | The entry object to check. |

