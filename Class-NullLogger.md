<a name="nulllogger"></a>
Full name:     **\Psr\Log\NullLogger**    
Parent class:    **[\Psr\Log\AbstractLogger](./Class-AbstractLogger)**  

---

**This Logger can be used to avoid conditional log calls.**

Logging should always be optional, and if no logger is provided to your
library creating a NullLogger instance to have something to throw logs at
is a good way to avoid littering your code with `if ($this->logger) { }`
blocks.






## Overview
| Method | Description |
|:---  |:---         |
| [alert](#alert) |Action must be taken immediately.|
| [critical](#critical) |Critical conditions.|
| [debug](#debug) |Detailed debug information.|
| [emergency](#emergency) |System is unusable.|
| [error](#error) |Runtime errors that do not require immediate action but should typically be logged and monitored.|
| [info](#info) |Interesting events.|
| [log](#log) |Logs with an arbitrary level.|
| [notice](#notice) |Normal but significant events.|
| [warning](#warning) |Exceptional occurrences that are not errors.|

## Methods

### log
Logs with an arbitrary level.

```php
public NullLogger::log(mixed $level, string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **mixed** |  |
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#nulllogger)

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


[[go to top]](#nulllogger)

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


[[go to top]](#nulllogger)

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


[[go to top]](#nulllogger)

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


[[go to top]](#nulllogger)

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


[[go to top]](#nulllogger)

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


[[go to top]](#nulllogger)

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


[[go to top]](#nulllogger)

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


[[go to top]](#nulllogger)

---

