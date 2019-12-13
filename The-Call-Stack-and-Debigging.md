# Call Stack
* A mechanism for an interpreter to keep track of its place in a script that calls multiple functions
    * adds a called function to the stack and carries out the function
        * functions called by that function are added further up and is ran when they are reached
    * when functions are finished then it is taken off the stack
    * stack overflow if the stack takes up more space than assigned.
    * primarily used for function invocation
    * synchronous
    * single-threaded (one thing at a time)
    * creates a stack from that occupies a temporary memory
    * Last In, First Out data structure
# Debugging
## Type of Errors
### Reference errors
* using a variable that is not declared
### Syntax Errors
* cannot be parsed in terms of syntax
### Range Errors
* manipulating an object with an invalid length
### Type Errors
* types that are being used or accessed are incompatible
## To Debug
* use console.log
