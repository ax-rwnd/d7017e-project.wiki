# Logger
Logging is done using an npm package called Winston.
A custom logger has been created for the backend app using Winston, it's module name is called logger.

## Logging levels
Winston and logger uses levels to identify what type of information a log contains.

Logging levels in winston and logger conform to the severity ordering specified by RFC5424: severity of all levels is assumed to be numerically ascending from most important to least important.

*   error: 0
*   warn: 1
*   info: 2
*   verbose: 3
*   debug: 4
*   silly: 5

## Logging
add the following line in the top of your code
     var logger = require('./logger');

Now you can log different levels by using for example
     logger.log('info',"my info level log message");
     logger.log('error',"my error level log message");