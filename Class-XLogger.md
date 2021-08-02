<a name="xlogger"></a>
Full name:     **\SKien\XLogger\XLogger**    
*This is an **abstract** class that cannot be instantiated directly*   

---

**abstract class for several types of logger.**

Class implements the PSR-3 LoggerInferface through AbstractLogger.

#### History
- *2020-07-15*   initial version




## Constants

| Constant  | Description |
|:---       |:---  |
|<a name="log_ip">`LOG_IP`|include IP-adress in log item|
|<a name="log_bt">`LOG_BT`|include backtrace (caller) in log item|
|<a name="log_user">`LOG_USER`|include user in log item|
|<a name="log_ua">`LOG_UA`|include user-agent in log item|



## Overview
| Method | Description |
|:---  |:---         |
| [__construct](#__construct) |init filename, logging level and remote username (if set)|
| [getFilename](#getfilename) |Get current filename (may be some placeholders are supplemented).|
| [getFullpath](#getfullpath) |Get full path of the logfile.|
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
init filename, logging level and remote username (if set)

```php
public XLogger::__construct(string $level = LogLevel::DEBUG)
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **string** |  |


[[go to top]](#xlogger)

---
### getFilename
Get current filename (may be some placeholders are supplemented).

```php
public XLogger::getFilename() : string

```



**Return Type:** *string*



[[go to top]](#xlogger)

---
### getFullpath
Get full path of the logfile.

```php
public XLogger::getFullpath() : string

```



**Return Type:** *string*



[[go to top]](#xlogger)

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



[[go to top]](#xlogger)

---
### reset
to be implemented in extending classes

```php
public XLogger::reset() : void

```




[[go to top]](#xlogger)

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

[[go to top]](#xlogger)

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

[[go to top]](#xlogger)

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


[[go to top]](#xlogger)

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


[[go to top]](#xlogger)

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

[[go to top]](#xlogger)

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


[[go to top]](#xlogger)

---

