# Literals, Values, Variables, and Types

* A _literal_ (or literal data) is data that appears directly in the source code, e.g. the number 42, the character B, and the text "Hello, World"
* A _value_ is an immutable, typed storage unit. A value can be assigned data when it is defined, but can never be reassigned
* A _variable_ is a mutable, typed storage unit.  A variable can be assigned data when it is defined and can be reassigned data at any time
* A _type_ is the kind of data you are working with, a definition or classification of data.  All data in Scala corresponds to a specific type, and all Scala types are defined as classes with methods that operate on the data.

```scala
  val x:Int = 42
  println(x)
  // x = 2 throws a reassignment to val error.  vals are immutable

  val x2 = 42
  // specifying the type is optional.  The compiler figures out the type from type inference
  // val x3: String = 42 won't


  //some types

  val aBoolean: Boolean = true
  val aChar:Char = 'x'
  val anInt:Int = x
  val aShort: Short = 1;   // Short.MaxValue is the biggest short
  val aLong: Long = 1000L  // use the L to tell the compiler you want a Long not an Int
  val aDouble: Double = 2.0
  val aFloat: Float = 2.0f // use the f to tell the compiler you want a Float not a Double

  // variables
  var aVariable: Int = 5

  aVariable = 6 // here we are able to reassign data to a variable via a side-effect

```

![Values, Variables, Types](https://github.com/ryandavidhartman/ScalaSchool/blob/master/imgs/rtjvmValuesVariablesTypes.png)