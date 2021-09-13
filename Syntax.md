# Syntax

## Overview
The Syntax for the Parallel Pattern DSL starts with the basic module. It is important that the complete code is enclosed by curly brackets and the filename in the beginning. We will refer to this block as module.

```
filename {
...
}
```

A module contains multiple elements that are either Variables, Constants or Functions. To execute the module a main function is necessary. Functions are further divided into sequential functions and parallel patterns.
## Module Inclusion
To include different modules one can utilize the keyword <b>include</b> followed by the path specification in quotation marks.

```
include "path/model"
```
  
Please make sure, that there are no name duplicates within functions, variables or constants across all included modules, since your code might not compile otherwise.

## Data Types

There is a set of predefined data types natively supported by the Parallel Pattern DSL.

### Lists

Lists are defined by enclosing data types in brackets []: <b>[</b><i> Type </i><b>]</b>

###  Primitive Types 

- <b>Double</b> : Double precision floating-point number
- <b>Float</b> : Singe precision floating-point number
- <b>Int</b> : 32 Bit Integer
- <b>Char</b> : Character
- <b>Bool</b> : Boolean (true, false)
- <b>String</b> : String
- <b>Int8</b> : 8 Bit Integer
- <b>Int16</b> : 16 Bit Integer
- <b>Int32</b> : 32 Bit Integer (alias for <b>Int./b>)
- <b>Int64</b> : 64 Bit Integer
- <b>UInt8</b> : 8 Bit unsigned Integer 
- <b>UInt16</b> : 16 Bit unsigned Integer 
- <b>UInt32</b> : 32 Bit unsigned Integer 
- <b>UInt64</b> : 64 Bit unsigned Integer 
- <b>Long</b> : 64 Bit Integer (alias for <b>Int64./b>)
- <b>Void</b> : Untyped 

### Examples

- <b>[Int]</b> : A list of 32 Bit Integers
- <b>[ [Int] ]</b> : A list of lists of 32 Bit Integers

## Variables
### Declaration
Variables are defined with the keyword <b>var</b>, followed by the <b>Type</b> of the variable and its <b>Name</b>.

```
var Type Name
```

### Instantiation
Optionally, it is possible set initial values for the Variable.

```
var Type Name = Expression
```

### Examples

```
var Int x1 = -42//x1 is a 32 Bit Integer initialized with the value -42
var Char x2 = 'a'//x2 is a Character initialized with the value 'a'
var String x3 = "test"//x3 is a String initialized with the value "test"
var [Int] x4 = [1, 2, 3]//x3 is a list of Integers containing the Integers 1, 2 and 3
```

Variables can also be initialized by functions and can be changed within functions.


## [Functions](/RWTH-HPC/PPL/wiki/Functions)
