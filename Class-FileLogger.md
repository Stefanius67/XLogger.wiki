<a name="filelogger"></a>
Full name:     **\SKien\XLogger\FileLogger**    
Parent class:    **[\SKien\XLogger\XLogger](./Class-XLogger)**  

---

**PSR-3 compliant logger for Output to plain text file (.log, .csv, .txt)**

Each log item is represented by one single line containing the fields
separated by defined character.

Dependent on the file extension following field separator is used:
- `.log` :   TAB
- `.csv` :   semicolon (;)
- `.txt` :   colon (,)

CR/LF in message are replaced with Space to keep one item in a single line.
Field separator is replaced to keep the number of fields consistent.






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Init logging level and remote username (if set).|
| [__destruct](#__destruct) |close file if already opened.|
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
| [reset](#reset) |close file if open, reopen and truncate existing file|
| [setFilename](#setfilename) |Set the filename for the logfile.|
| [setFullpath](#setfullpath) |Set the path and filename for the logfile.|
| [setLogLevel](#setloglevel) |Set the level from witch items should be logged.|
| [setOptions](#setoptions) |Set Options for logging.|
| [setPath](#setpath) |Set the path for the logfile.|
| [setUser](#setuser) |Set the username.|
| [warning](#warning) |Exceptional occurrences that are not errors.|

## Methods

### __construct
Init logging level and remote username (if set).

```php
public FileLogger::__construct(string $level = LogLevel::DEBUG)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **string** | the min. `LogLevel` to be logged |


**See Also:**
- [\SKien\XLogger\XLogger::setLogLevel()](Class-XLogger#setloglevel)

[[go to top]](#filelogger)

---
### __destruct
close file if already opened.

```php
public FileLogger::__destruct()
```




[[go to top]](#filelogger)

---
### log
Logs with an arbitrary level.

```php
public FileLogger::log(string $level, mixed $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **string** |  |
| `message` | **mixed** |  |
| `context` | **array** |  |


[[go to top]](#filelogger)

---
### reset
close file if open, reopen and truncate existing file

```php
public FileLogger::reset() : void

```




[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

---
### getFilename
Get current filename (may be some placeholders are supplemented).

```php
public XLogger::getFilename() : string

```



**Return Type:** *string*



**See Also:**
- [\SKien\XLogger\XLogger::setFullpath()](Class-XLogger#setfullpath)

[[go to top]](#filelogger)

---
### getFullpath
Get full path of the logfile.

```php
public XLogger::getFullpath() : string

```



**Return Type:** *string*



**See Also:**
- [\SKien\XLogger\XLogger::setFullpath()](Class-XLogger#setfullpath)

[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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

[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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

[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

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


[[go to top]](#filelogger)

---

