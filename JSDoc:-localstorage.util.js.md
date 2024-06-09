## Functions

<dl>
<dt><a href="#updateTasks">updateTasks(entry, tasks, entryDate)</a></dt>
<dd><p>Updates the tasks of the entry, saves the updated entry to local storage.</p>
</dd>
<dt><a href="#getEntry">getEntry(entryDate)</a> ⇒ <code>Object</code></dt>
<dd><p>Retrieves existing entry data for the current date from local storage,
or initializes a new entry object with default values if no data is found.</p>
</dd>
<dt><a href="#updateEntry">updateEntry(entryDate, entry)</a></dt>
<dd><p>Updates the entry data for the current entry date in local storage.</p>
</dd>
<dt><a href="#clearEntryData">clearEntryData(entryDate)</a></dt>
<dd><p>Clears the entry data for the current entry date in local storage.</p>
</dd>
<dt><a href="#entryIsEmpty">entryIsEmpty(entry)</a> ⇒ <code>boolean</code></dt>
<dd><p>Checks if an entry is empty (no stored content).</p>
</dd>
<dt><a href="#addProject">addProject(project)</a></dt>
<dd><p>Adds a project to local storage.</p>
</dd>
<dt><a href="#updateProjects">updateProjects(projects)</a></dt>
<dd><p>Updates the projects in local storage.</p>
</dd>
</dl>

<a name="updateTasks"></a>

## updateTasks(entry, tasks, entryDate)
Updates the tasks of the entry, saves the updated entry to local storage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| entry | <code>Object</code> | The entry object to update. |
| tasks | <code>Array</code> | The array of tasks to assign to the entry. |
| entryDate | <code>string</code> | The date of the entry to update. |

<a name="getEntry"></a>

## getEntry(entryDate) ⇒ <code>Object</code>
Retrieves existing entry data for the current date from local storage,
or initializes a new entry object with default values if no data is found.

**Kind**: global function  
**Returns**: <code>Object</code> - The entry object containing date, text entry, tasks, and sentiment.  

| Param | Type | Description |
| --- | --- | --- |
| entryDate | <code>string</code> | The date of the entry to retrieve. |

<a name="updateEntry"></a>

## updateEntry(entryDate, entry)
Updates the entry data for the current entry date in local storage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| entryDate | <code>string</code> | The date of the entry to update. |
| entry | <code>Object</code> | The entry object to update. |

<a name="clearEntryData"></a>

## clearEntryData(entryDate)
Clears the entry data for the current entry date in local storage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| entryDate | <code>string</code> | The date of the entry to clear. |

<a name="entryIsEmpty"></a>

## entryIsEmpty(entry) ⇒ <code>boolean</code>
Checks if an entry is empty (no stored content).

**Kind**: global function  
**Returns**: <code>boolean</code> - True if the entry is empty; otherwise, false.  

| Param | Type | Description |
| --- | --- | --- |
| entry | <code>object</code> | The entry object to check. |

<a name="addProject"></a>

## addProject(project)
Adds a project to local storage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| project | <code>Object</code> | The project object to be added. |

<a name="addProject..projects"></a>

### addProject~projects : <code>Array.&lt;Object&gt;</code>
projects - Array of project objects stored in local storage.

**Kind**: inner constant of [<code>addProject</code>](#addProject)  
<a name="updateProjects"></a>

## updateProjects(projects)
Updates the projects in local storage.

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| projects | <code>Array.&lt;Object&gt;</code> | The updated array of project objects. |

