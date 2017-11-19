# Logger
Logging is done using an npm package called Winston.
A custom logger has been created for the backend app using Winston, it's module name is called logger.

## Logging levels
Winston and logger uses levels to identify what type of information a log contains.

Logging levels in winston and logger conform to the severity ordering specified by RFC5424: severity of all levels is assumed to be numerically ascending from most important to least important.

* serverError: 0
* error: 1
* warn: 2
* info: 3
* verbose: 4
* debug: 5
* silly: 6 

## Logging
Add the following line in the top of your code (depends on your relative path)

`var logger = require('./logger');`

Now you can log different levels by using for example

`logger.log('info',"my info level log message");`

`logger.log('error',"my error level log message");`