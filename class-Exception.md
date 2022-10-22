# Introduction
This class is provided to allow the wrapping of error information into an object to be thrown up the call stack.

# constructor
## Arguments
- Does not support empty argument list
- functionName (optional): (String) the name of the function that is re-throwing the error
- description (optional): (String) a description of the error
- info (optional): (Simple Object) information to be carried with the error to support error recovery
- cause (optional): (Exception) the error from the called function that cause this error

# get functionName
Returns the given function name, if any.

# get description
Returns the given description, if any.

# get info
Returns the given information object, if any.

# get cause
Returns the given cause, if any.

# function toString
## Arguments
- Supports empty argument list
## Return Value
Returns the error converted to a string.
