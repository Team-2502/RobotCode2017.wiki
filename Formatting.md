# Formatting
Formatting is an important thing to do to keep all code organized. The Following format is what will be used.

## Naming Conventions
`private fields` (instance variables) & `protected variables` should be prefixed with `m\_` and the rest of the name should use camelCase (the first character after the prefix should be lowercase).  
`static final` variables should be named in all caps split by `\_` (underscore).  
`public fields`, `method variables`, `static variables` (class variable) and `final variables` (**not static final variables**) should use camelCase and not be prefixed with `m\_`.  

Classes should use CamelCase.  
Command classes should have their name prefixed with `Command`, command groups should have their name prefixed with `CommandG`.  
Subsystem Classes should have their name prefixed with `Subsystem`.  

## Spacing
There should not be a space between a call and the opening parentheses (e.g. a(), if(), else if(), switch(), etc).  
Tabs should be converted to 4 spaces, **Never use the Tab Character**.  

## Brackets
**Brackets will be below the line.**

## Line folding
Line folding is optional, generally it is preferred to not have line folding.  
1. Things that might be folded:
  * Arrays (can have their elements in any size grouping)
  * Implements or Extends
  * Parameters
  * Strings (if you do line wrap remember to close each line and open each line with a `"` and to use the `+` character between them)

## OI
To get the OI Instance use `com.team2502.robot2017.OI.getInstance();`  
For numbers of any port (Joystick, Button, Sensor, Talon, etc) use `com.team2502.robot2017.RobotMap`.

## Imports
The import order is:

1. java
2. javax
3. org
4. com
5. net

Avoid using `static` imports, it causes confusion when trying to read code and trying to identify a method call.