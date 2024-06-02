## Functions

<dl>
<dt><a href="#initEntry">initEntry()</a></dt>
<dd><p>Initializes the page for the day&#39;s journal entry.</p>
</dd>
<dt><a href="#changeDate">changeDate(offset, dateDisplay)</a></dt>
<dd><p>Changes the displayed date by a given offset.</p>
</dd>
<dt><a href="#displayTasks">displayTasks(taskContainer, taskModal)</a></dt>
<dd><p>Displays the tasks for the current entry date
and populates the task container with task items.</p>
</dd>
<dt><a href="#updateTasks">updateTasks(entry, tasks)</a></dt>
<dd><p>Updates the tasks of the entry, saves the updated entry to local storage.</p>
</dd>
<dt><a href="#getEntry">getEntry()</a> ⇒ <code>Object</code></dt>
<dd><p>Retrieves existing entry data for the current date from local storage,
or initializes a new entry object with default values if no data is found.</p>
</dd>
<dt><a href="#updateEntry">updateEntry(entry)</a></dt>
<dd><p>Updates the entry data for the current entry date in local storage.</p>
</dd>
<dt><a href="#clearEntryData">clearEntryData()</a></dt>
<dd><p>Clears the entry data for the current entry date in local storage.</p>
</dd>
</dl>

<a name="initEntry"></a>

## initEntry()
Initializes the page for the day's journal entry.

**Kind**: global function  

* [initEntry()](#initEntry)
    * [~displayDate()](#initEntry..displayDate)
    * [~updateDisplay()](#initEntry..updateDisplay)

<a name="initEntry..displayDate"></a>

### initEntry~displayDate()
Updates the page to display the entry for the display date in localStorage

**Kind**: inner method of [<code>initEntry</code>](#initEntry)  
<a name="initEntry..updateDisplay"></a>

### initEntry~updateDisplay()
Updates the page display for "Next Day" button, text entry, tasks, projects

**Kind**: inner method of [<code>initEntry</code>](#initEntry)  
<a name="changeDate"></a>

## changeDate(offset, dateDisplay)
Changes the displayed date by a given offset.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| offset | <code>number</code> | The number of days to shift the current date by. Positive values move the date forward, negative values move it backward. |
| dateDisplay | <code>HTMLElement</code> | The HTML element displaying the current date. |

<a name="displayTasks"></a>

## displayTasks(taskContainer, taskModal)
Displays the tasks for the current entry date
and populates the task container with task items.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| taskContainer | <code>HTMLElement</code> | The HTML element representing the container for displaying tasks. |
| taskModal | <code>HTMLElement</code> | The HTML element representing the modal for editing tasks. |

<a name="updateTasks"></a>

## updateTasks(entry, tasks)
Updates the tasks of the entry, saves the updated entry to local storage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| entry | <code>Object</code> | The entry object to update. |
| tasks | <code>Array</code> | The array of tasks to assign to the entry. |

<a name="getEntry"></a>

## getEntry() ⇒ <code>Object</code>
Retrieves existing entry data for the current date from local storage,
or initializes a new entry object with default values if no data is found.

**Kind**: global function  
**Returns**: <code>Object</code> - The entry object containing date, text entry, tasks, and sentiment.  
<a name="updateEntry"></a>

## updateEntry(entry)
Updates the entry data for the current entry date in local storage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| entry | <code>Object</code> | The entry object to update. |

<a name="clearEntryData"></a>

## clearEntryData()
Clears the entry data for the current entry date in local storage.

**Kind**: global function  
