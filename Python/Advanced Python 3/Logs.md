### Intro
We can create logs on python by importing `logging` module. With this module we can:
- Identify the *date and time* of a custom or error message
	- `logging` module provides a formatting option to include **dated timestamps** for logged messages.
- *Format logs* to make debugging easier
	- `logging` provides several options for formatting *what info is included* in the message and *how the information appears*.
- Set *severity level*s for the logs
	- several severity levels: *notset*, *debug*, *info*, *warning*, *error*, and *critical*.
- Output the logs to *various streams*
	- logs can be saved to a file, saved file can be *indexed* and made searchable by other applications.
For example, the following code creates a log if wrong credentials were entered:
```
import logging  
logger = logging.getLogger(__name__)  
def attempt_login(username, password):  
  logger.info("Attempting to validate the entered credentials!")  
  if not verify_credentials(username, password):  
    logger.error(“Invalid credentials for username: {username}!”.format(username=username))
```



### Creating a Logger
1. First we need to import the `logging` module:
```
import logging
```

2. We have to create a *logger object* using `getLogger(name)` method. `name` is *optional*. If no `name` was given, the `root` logger is returned. It is recommend to use buit-in `__name__` property. (it returns *current module's* name).
```
logger = logging.getLogger(__name__)
```

3. Next we have to set where we want out *logger* to go. We `StreamHandler` class. It will handle where out messages will output. This class takes an *optional* `stream` input. If we don't provide `stream`, then our logs will go to `sys.stderr` as the `stream` (`sys` needs to be imported for it and for `sys.stdout`).
```
import sys
stream_handler = logging.SreamHandler(sys.stdout)
```

4. Finally, we add out *handler  object to logger object*.
```
logger.addHandler(stream_handler)
```

## Log Levels
