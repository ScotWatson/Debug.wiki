# Introduction
This class provides logging capabilities. It holds two main logs: a cumulative log & a rolling log. The cumulative log holds the warning, recovery, and error log entries. The rolling log only holds 10 seconds of debug logs. When an error is logged, a copy of the rolling log is frozen. These frozen logs can be accessed later to attempt to debug the error. All log entries are time/date stamped automatically.

# constructor
## Arguments
- Supports empty argument list

# function debug
Adds a debug message to the rolling log.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "message"
- message (required): (String) the debug message to be added to the log
## Return Value
undefined

# function warning
Adds a warning message to the cumulative log.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "message"
- message (required): (String) the debug message to be added to the log
## Return Value
undefined

# function recovery
Adds a recovery message to the cumulative log.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "error"
- error (required): (Exception) the error that the function has just recovered from
## Return Value
undefined

# function error
Adds an error message to the cumulative log and freezes a copy of the rolling log.
## Arguments
- Does not support empty argument list
- Supports single argument list: same as "error"
- error (required): (Exception) the irrecoverable error that the function has encountered
## Return Value
undefined

# get frozenLogs
Returns an Array of all of the frozen debug logs
