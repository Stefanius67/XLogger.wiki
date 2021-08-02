# XLogger


### Namespace: \Psr\Log

#### Classes

| Class | Description |
|---    |---          |
| [AbstractLogger](./Class-AbstractLogger) | This is a simple Logger implementation that other Loggers can inherit from.|
| [InvalidArgumentException](./Class-InvalidArgumentException) | |
| [LogLevel](./Class-LogLevel) | Describes log levels.|
| [NullLogger](./Class-NullLogger) | This Logger can be used to avoid conditional log calls.|


#### Traits

| Trait | Description |
|---    |---          |
| [LoggerAwareTrait](./Trait-LoggerAwareTrait) | Basic Implementation of LoggerAwareInterface.|
| [LoggerTrait](./Trait-LoggerTrait) | This is a simple Logger trait that classes unable to extend AbstractLogger<br />(because they extend another class, etc) can include.|



#### Interfaces

| Interface | Description |
|---    |---          |
| [LoggerAwareInterface](./Interface-LoggerAwareInterface) | Describes a logger-aware instance.|
| [LoggerInterface](./Interface-LoggerInterface) | Describes a logger instance.|



### Namespace: \SKien\XLogger

#### Classes

| Class | Description |
|---    |---          |
| [ChromePHPLogger](./Class-ChromePHPLogger) | PSR-3 compliant logger for Output to the console of the Chrome browser.|
| [FileLogger](./Class-FileLogger) | PSR-3 compliant logger for Output to plain text file (.log, .csv, .txt)|
| [FirePHPLogger](./Class-FirePHPLogger) | PSR-3 compliant logger for Output to the FirePHP console of the browser.|
| [XLogger](./Class-XLogger) | abstract class for several types of logger.|
| [XMLLogger](./Class-XMLLogger) | PSR-3 compliant logger for Output to XML file.|




