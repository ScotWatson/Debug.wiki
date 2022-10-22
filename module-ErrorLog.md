# Introduction
This module provides:
- class Exception for the purpose of bubbling errors
- class Log for the purpose of providing the programmer with useful debugging information

# function getLog
Returns the current Log.
## Arguments
- Supports empty argument list
## Return Value
(Log) the current Log

# function resetLog
Creates a new Log object and makes it the current log.
## Arguments
- Supports empty argument list
## Return Value
undefined

# function recoveredFrom
Adds a recovery entry to the current Log. To be used immediately after recovering from an error.
## Arguments
- Does not support empty argument list
- Supports single argument list
## Return Value
undefined

# function finalCatch
Adds an error entry to the current Log. To be used at the end of a catch on top level functions.
## Arguments
- Does not support empty argument list
- Supports single argument list
## Return Value
undefined

# function rethrow
Throws an Exception that wraps the given information. To be used at the end of a catch to re-throw errors that could not be recovered in the current function. As throwing an Exception is the purpose of this function, argument "support" does not have meaning.
## Arguments
- If an empty argument list is used, or if the argument passed is not a simple object, throws an generic Exception stating that invalid argument was passed to rethrow.
- functionName: (String) the name of the current function
  - Defaults to "", however it is highly recommended that this argument be provided.
- error: the information to be wrapped in an Exception and thrown
  - If not provided, throws a generic Exception stating that no error information was provided.
  - (String) the error is used as the description of the thrown Exception
  - (Simple Object) the error is used as the info object of the thrown Exception
  - (Exception) the error is used as the cause of the thrown Exception
  - (Error) the error is used as the info object of the thrown Exception
  - For any other type, throws a generic Exception stating that an internal logic error has occurred.
## Return Value
undefined
