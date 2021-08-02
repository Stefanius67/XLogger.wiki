<a name="loggertrait"></a>
Full name:     **\Psr\Log\LoggerTrait**    

---

**This is a simple Logger trait that classes unable to extend AbstractLogger
(because they extend another class, etc) can include.**

It simply delegates all log-level-specific methods to the `log` method to
reduce boilerplate code that a simple Logger that does the same thing with
messages regardless of the error level has to implement.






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

### alert
Action must be taken immediately.

```php
public LoggerTrait::alert(string $message, array $context = array()) : void

```
Example: Entire website down, database unavailable, etc. This should
trigger the SMS alerts and wake you up.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---
### critical
Critical conditions.

```php
public LoggerTrait::critical(string $message, array $context = array()) : void

```
Example: Application component unavailable, unexpected exception.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---
### debug
Detailed debug information.

```php
public LoggerTrait::debug(string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---
### emergency
System is unusable.

```php
public LoggerTrait::emergency(string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---
### error
Runtime errors that do not require immediate action but should typically
be logged and monitored.

```php
public LoggerTrait::error(string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---
### info
Interesting events.

```php
public LoggerTrait::info(string $message, array $context = array()) : void

```
Example: User logs in, SQL logs.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---
### log
Logs with an arbitrary level.

```php
public LoggerTrait::log(mixed $level, string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `level` | **mixed** |  |
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---
### notice
Normal but significant events.

```php
public LoggerTrait::notice(string $message, array $context = array()) : void

```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---
### warning
Exceptional occurrences that are not errors.

```php
public LoggerTrait::warning(string $message, array $context = array()) : void

```
Example: Use of deprecated APIs, poor use of an API, undesirable things
that are not necessarily wrong.

**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `message` | **string** |  |
| `context` | **array** |  |


[[go to top]](#loggertrait)

---

