# Introduction
The "Types" module is provided to allow easy type checking of values. As such, these functions do not support the object literal syntax of passing arguments.

# function isObject
Returns true if the argument if an object; otherwise, returns false.
Note: Returns false on null. Making "typeof null" evaluate to "object" is generally considered a historical mistake.

# function isSimpleObject
Similar to isObject, but further restricts the condition to objects that directly derive from Object. This is meant to detect object literals.

# function isNumber
Returns true if the argument is a number; otherwise, returns false.
Note: Objects of type Number are also considered numbers. BigInts are not considered numbers.

# function isBigInt
Returns true if the argument is a bigint; otherwise, returns false.
Note: Objects of type BigInt are also considered bigints.

# function isBoolean(arg) {
Returns true if the argument is a boolean; otherwise, returns false.
Note: Objects of type Boolean are also considered booleans.

# function isString(arg) {
Returns true if the argument is a string; otherwise, returns false.
Note: Objects of type String are also considered strings.

# function isSymbol(arg) {
Returns true if the argument is a symbol; otherwise, returns false.
Note: Objects of type Symbol are also considered symbols.

# function isUndefined(arg) {
Returns true if the argument is the value undefined; otherwise, returns false.

# function isNull(arg) {
Returns true if the argument is the value null; otherwise, returns false.

# function isInvocable(arg) {
Returns true if the argument is able to be invoked; otherwise, returns false.

# function isInteger(arg) {
Returns true if the argument is an integer; otherwise, returns false.

# function isArray(arg) {
Returns true if the argument is an Array; otherwise, returns false.
