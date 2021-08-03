<a name="xmllogger"></a>
Full name:     **\SKien\XLogger\XMLLogger**    
Parent class:    **[\SKien\XLogger\XLogger](./Class-XLogger)**  

---

**PSR-3 compliant logger for Output to XML file.**

This class creates a XML file that can be transformed with given xsl into HTML

#### Structure of the XML-File
```xml
 <log>
     <item>
         <timestamp>2020-07-21 18:22:58</timestamp>
         <user>SKien</user>
         <caller>/packages/XLogger/XLogTest.php (62)</caller>
         <level>ERROR</level>
         <message>bad conditions :-(</message>
     </item>
     <item>
         ...
     </item>
 </log>
```






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Init logging level and remote username (if set).|
| [addChildToDoc](#addchildtodoc) |create new DOMNode and append it to given parent|
| [alert](#alert) |Action must be taken immediately.|
| [critical](#critical) |Critical conditions.|
| [debug](#debug) |Detailed debug information.|
| [emergency](#emergency) |System is unusable.|
| [error](#error) |Runtime errors that do not require immediate action but should typically be logged and monitored.|
| [getFilename](#getfilename) |Get current filename (may be some placeholders are supplemented).|
| [getFullpath](#getfullpath) |Get full path of the logfile.|
| [info](#info) |Interesting events.|
| [log](#log) |Logs with an arbitrary level.|
| [notice](#notice) |Normal but significant events.|
| [reset](#reset) |we just create new XML document|
| [setFilename](#setfilename) |Set the filename for the logfile.|
| [setFullpath](#setfullpath) |Set the path and filename for the logfile.|
| [setLogLevel](#setloglevel) |Set the level from witch items should be logged.|
| [setOptions](#setoptions) |Set Options for logging.|
| [setPath](#setpath) |Set the path for the logfile.|
| [setUser](#setuser) |Set the username.|
| [setXSLFile](#setxslfile) |Set XSL file to transform the log to HTML.|
| [warning](#warning) |Exceptional occurrences that are not errors.|

## Methods

### __construct
Init logging level and remote username (if set).

```php
public XMLLogger::__construct(string $level = LogLevel::DEBUG)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **string** | the min. `LogLevel` to be logged |


**See Also:**
- [\SKien\XLogger\XLogger::setLogLevel()](Class-XLogger#setloglevel)

[[go to top]](#xmllogger)

---
### addChildToDoc
create new DOMNode and append it to given parent

```php
public XMLLogger::addChildToDoc(string $strName, string $strValue = '', \DOMElement $oParent = null) : \DOMElement

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strName` | **string** |  |
| `strValue` | **string** |  |
| `oParent` | **\DOMElement** |  |

**Return Type:** *\DOMElement*



[[go to top]](#xmllogger)

---
### log
Logs with an arbitrary level.

```php
public XMLLogger::log(string $level, mixed $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **string** |  |
| `message` | **mixed** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---
### reset
we just create new XML document

```php
public XMLLogger::reset() : void

```




[[go to top]](#xmllogger)

---
### setXSLFile
Set XSL file to transform the log to HTML.

```php
public XMLLogger::setXSLFile(string $strXSLFilen) : void

```
The specified XSL must be: <ul>
<li> located in the same directory as the log file </li>
<li> contain relative path to the log file </li>
<li> contain absolute path </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strXSLFilen` | **string** |  |


[[go to top]](#xmllogger)

---


## Inherited methods

### alert
Action must be taken immediately.

```php
public AbstractLogger::alert(string $message, array $context = array()) : void

```
Example: Entire website down, database unavailable, etc. This should
trigger the SMS alerts and wake you up.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---
### critical
Critical conditions.

```php
public AbstractLogger::critical(string $message, array $context = array()) : void

```
Example: Application component unavailable, unexpected exception.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---
### debug
Detailed debug information.

```php
public AbstractLogger::debug(string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---
### emergency
System is unusable.

```php
public AbstractLogger::emergency(string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---
### error
Runtime errors that do not require immediate action but should typically
be logged and monitored.

```php
public AbstractLogger::error(string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---
### getFilename
Get current filename (may be some placeholders are supplemented).

```php
public XLogger::getFilename() : string

```



**Return Type:** *string*



**See Also:**
- [\SKien\XLogger\XLogger::setFullpath()](Class-XLogger#setfullpath)

[[go to top]](#xmllogger)

---
### getFullpath
Get full path of the logfile.

```php
public XLogger::getFullpath() : string

```



**Return Type:** *string*



**See Also:**
- [\SKien\XLogger\XLogger::setFullpath()](Class-XLogger#setfullpath)

[[go to top]](#xmllogger)

---
### info
Interesting events.

```php
public AbstractLogger::info(string $message, array $context = array()) : void

```
Example: User logs in, SQL logs.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---
### notice
Normal but significant events.

```php
public AbstractLogger::notice(string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---
### setFilename
Set the filename for the logfile.

```php
public XLogger::setFilename(string $strFilename) : void

```
Some placeholders can be used for date/month/year/week.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFilename` | **string** |  |


**See Also:**
- [\SKien\XLogger\XLogger::setFullpath()](Class-XLogger#setfullpath)

[[go to top]](#xmllogger)

---
### setFullpath
Set the path and filename for the logfile.

```php
public XLogger::setFullpath(string $strFullpath) : void

```
In order to be able to assign logfiles chronologically and / or to a user, it is
possible to use placeholders in the file name or path, which are replaced accordingly
before the file is created.
Following placeholders are supported:  <br/><ul>
<li> {date}   : will be replaced by current date (Format 'YYYY-MM-DD') </li>
<li> {month} : will be replaced by current month (Format 'YYYY-MM') </li>
<li> {year}   : will be replaced by current year (Format 'YYYY') </li>
<li> {week}   : will be replaced by current ISO-8601 week (Format 'YYYY_WW') </li>
<li> {name}   : will be replaced by the username </li></ul>

> Note: <br/>
> If you use the placeholder for the user name, this have to be set BEFORE the call of
  this method. In the username, all characters except A-Z, a-z, 0-9, '_' and '-' are
  filtered out (to always get a valid file name)!

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFullpath` | **string** |  |


[[go to top]](#xmllogger)

---
### setLogLevel
Set the level from witch items should be logged.

```php
public XLogger::setLogLevel(string $strLogLevel) : void

```
All entries with a lower level than the specified are ignored. <br/>
The relevance of the defined PSR-3 level from hight to low are: <br/><ul>
<li> EMERGENCY </li>
<li> ALERT </li>
<li> CRITICAL </li>
<li> ERROR </li>
<li> WARNING </li>
<li> NOTICE </li>
<li>INFO </li>
<li> DEBUG </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLogLevel` | **string** | the min. `LogLevel` to be logged |


[[go to top]](#xmllogger)

---
### setOptions
Set Options for logging.

```php
public XLogger::setOptions(int $iOptions) : void

```
Use any combination of: <ul>
<li> XLogger::LOG_IP :      include IP-adress in log item </li>
<li> XLogger::LOG_BT :      include backtrace 'filename (line)' in log item </li>
<li> XLogger::LOG_USER :    include user in log item </li>
<li> XLogger::LOG_UA :      include user-agent in log item </li></ul>

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iOptions` | **int** | any combination (bitwise or, '&#124;') of the flags described |


[[go to top]](#xmllogger)

---
### setPath
Set the path for the logfile.

```php
public XLogger::setPath(string $strPath) : void

```
Some placeholders can be used for date/month/year/week.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strPath` | **string** |  |


**See Also:**
- [\SKien\XLogger\XLogger::setFullpath()](Class-XLogger#setfullpath)

[[go to top]](#xmllogger)

---
### setUser
Set the username.

```php
public XLogger::setUser(string $strUser) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strUser` | **string** |  |


[[go to top]](#xmllogger)

---
### warning
Exceptional occurrences that are not errors.

```php
public AbstractLogger::warning(string $message, array $context = array()) : void

```
Example: Use of deprecated APIs, poor use of an API, undesirable things
that are not necessarily wrong.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#xmllogger)

---

