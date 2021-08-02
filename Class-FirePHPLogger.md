<a name="firephplogger"></a>
Full name:     **\SKien\XLogger\FirePHPLogger**    
Parent class:    **[\SKien\XLogger\XLogger](./Class-XLogger)**  

---

**PSR-3 compliant logger for Output to the FirePHP console of the browser.**

This class does not use all of FirePHP's capabilities, but can be used
very flexibly due to the PSR-3 compatibility - also for logging existing
components into the browser console.

#### History
- *2020-07-15*   initial version
- *2020-08-02*   output context key(s) as info only in case message does't include placeholder for






## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |Create instance of the FirePHP (anyway implemented to use as singleton...) Add own class, file and dir to the ignore list of FirePHP so correct filename(line) of logger-call in the FirePHP outputwindow is displayed|
| [getFilename](#getfilename) |Get current filename (may be some placeholders are supplemented).|
| [getFullpath](#getfullpath) |Get full path of the logfile.|
| [log](#log) |Logs with an arbitrary level.|
| [logLevel](#loglevel) |Check, if item for requested level should be logged.|
| [reset](#reset) |to be implemented in extending classes|
| [setFilename](#setfilename) |Set the filename for the logfile.|
| [setFullpath](#setfullpath) |Set the path and filename for the logfile.|
| [setLogLevel](#setloglevel) |Set the level from witch items should be logged.|
| [setOptions](#setoptions) |Set Options for logging.|
| [setPath](#setpath) |Set the path for the logfile.|
| [setUser](#setuser) |Set the username.|

## Methods

### __construct
Create instance of the FirePHP (anyway implemented to use as singleton...)
Add own class, file and dir to the ignore list of FirePHP
so correct filename(line) of logger-call in the FirePHP outputwindow is displayed

```php
public FirePHPLogger::__construct(string $level = LogLevel::DEBUG)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **string** |  |


[[go to top]](#firephplogger)

---
### log
Logs with an arbitrary level.

```php
public FirePHPLogger::log(string $level, mixed $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **string** |  |
| `message` | **mixed** |  |
| `context` | **array** |  |


[[go to top]](#firephplogger)

---


## Inherited methods

### getFilename
Get current filename (may be some placeholders are supplemented).

```php
public XLogger::getFilename() : string

```



**Return Type:** *string*



[[go to top]](#firephplogger)

---
### getFullpath
Get full path of the logfile.

```php
public XLogger::getFullpath() : string

```



**Return Type:** *string*



[[go to top]](#firephplogger)

---
### logLevel
Check, if item for requested level should be logged.

```php
public XLogger::logLevel(string $level) : bool

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **string** |  |

**Return Type:** *bool*



[[go to top]](#firephplogger)

---
### reset
to be implemented in extending classes

```php
public XLogger::reset() : void

```




[[go to top]](#firephplogger)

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
- [\SKien\XLogger\XLogger::replacePathPlaceholder()](Class-XLogger#replacepathplaceholder)

[[go to top]](#firephplogger)

---
### setFullpath
Set the path and filename for the logfile.

```php
public XLogger::setFullpath(string $strFullpath) : void

```
Some placeholders can be used for date/month/year/week.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strFullpath` | **string** |  |


**See Also:**
- [\SKien\XLogger\XLogger::replacePathPlaceholder()](Class-XLogger#replacepathplaceholder)

[[go to top]](#firephplogger)

---
### setLogLevel
Set the level from witch items should be logged.

```php
public XLogger::setLogLevel(string $strLogLevel) : void

```
All entries with a lower level than the specified are ignored.
The relevance of the defined PSR-3 level from hight to low are:
EMERGENCY, ALERT, CRITICAL, ERROR, WARNING, NOTICE, INFO, DEBUG

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `strLogLevel` | **string** |  |


[[go to top]](#firephplogger)

---
### setOptions
Set Options for logging.

```php
public XLogger::setOptions(int $iOptions) : void

```
Use any combination of:
- XLogger::LOG_IP :      include IP-adress in log item
- XLogger::LOG_BT :      include backtrace 'filename (line)' in log item
- XLogger::LOG_USER :    include user in log item
- XLogger::LOG_UA :      include user-agent in log item

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `iOptions` | **int** |  |


[[go to top]](#firephplogger)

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
- [\SKien\XLogger\XLogger::replacePathPlaceholder()](Class-XLogger#replacepathplaceholder)

[[go to top]](#firephplogger)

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


[[go to top]](#firephplogger)

---

