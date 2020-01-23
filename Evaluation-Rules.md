## Evaluation Rules for variables

<!-- code -->
```scala
    def example = 2      // evaluated whenever called
    val example = 2      // evaluated immediately and one time only
    lazy val example = 2 // evaluated once but only when needed
```


## Evaluation Rules for function parameters

- Call by value: evaluates the function arguments before calling the function
- Call by name: evaluates the function first, and then evaluates the arguments if need be
- Variable numbers of args are also possible

<!-- code -->
```scala
    def square(x: Double)    // call by value
    def square(x: => Double) // call by name
    def myFct(bindings: Int*) = { ... } // bindings is a sequence of int, containing a varying # of arguments
```