## How to log in Python
Fists, we have a create a *Logger*:
```
import logging

logger = logging.getLogger(opt_name)  #if no name, then the name is root
```

>[!NOTE]
> `__name__` is recommended, as it will return the current module name, to avoid using the same name for different loggers

Second, we need to create a *Handler*, to let our logger know where the logs will go:
```
import sys

stream_handler = logging.StreamHandler(sys.stdout) #output will go to console
```
Finally, we have to add the *Handler* to the *Logger*:
```
logger.addHandler(stream_handler)
```

## Log Levels
Different log levels exist to indicate the severity of the log message. Each logging level is a constant within the `logging` module with an associated numeric value. The higher this numeric value, the higher the severity of the log message.

| Level    | Value |
| -------- | ----- |
| NOTSET   | 0     |
| DEBUG    | 10    |
| INFO     | 20    |
| WARNING  | 30    |
| ERROR    | 40    |
| CRITICAL | 50    |
We should use `logging.DEBUG` to provide detailed information that is useful for debugging the application. It has a numeric value of 10.

We should use `logging.INFO` for general operations where expected information or output is logged. It has a numeric value of 20.

We should use `logging.WARNING` to alert us to a current or impending, unexpected issue or error. This logging level does mean that the software or application will continue to run despite the warning message. It has a numeric value of 30.

We should use`logging.ERROR` to indicate serious problems that cause functionality within the software or application to break. It has a numeric value of 40.

We should use `logging.CRITICAL`for the most severe of [errors](https://www.codecademy.com/resources/docs/python/errors) and issues. These errors indicate that the software or application may stop running altogether. It has a numeric value of 50.

Finally, the `logging.NOTSET` logging level searches for the first non-NOTSET ancestor logger and inherits its logging level. If there is none, our output threshold will be zero.

## Logging errors and messages
There are different methods of logging our messages/errors depending on a severity level:
- `debug(msg)`: logs a message with level `DEBUG`
- `info(msg)`: logs a message with level `INFO`
- `warning(msg)`: logs a message with level `WARNING`
- `error(msg)`: logs a message with level `ERROR`
- `critical(msg)`: logs a message with level `CRITICAL`

## Setting the log level
We can set the log level to make all or some messages visible. For example, the following code sets that all messages with severity level `DEBUG` and higher are outputted:
```
logger.setLevel(logging.DEBUG)
```

If we are still in a development phase of our application and have to debug often, setting the log level to `DEBUG` is useful for obtaining helpful debugging log messages. Once our application is ready for deployment, we can easily set the log level to `WARNING` to filter out developer-friendly information like `DEBUG` and `INFO` messages.

## Log to a file
For logging to file we use `FileHandler`:
```
file_handler = logging.FileHandler(filename.log)
logger.addHandler(file_handler)
```

## Logging to a console *and* a file
We can create multiple log stream by creating multiple handlers and adding those handlers to the *logger* object.
```
logger.addHandler(file_handler)
logger.addHandler(stream_handler)
```

## Formatting the Logs
We can include *timestamps*, *module names*, *line number* and other information into  