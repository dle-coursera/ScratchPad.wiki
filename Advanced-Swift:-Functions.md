## Functions 

1. Functions are first class objects. Can be passed around just like any other object. Passed into other functions (higher order functions), assigned to variables.

2. Functions can capture variables that exist outside of their local scope.

3. Create functions with either func keyword, or with { }

**Named function**

```
func doubler(i: Int) -> Int { 
	return i * 2 
}
```

**Anonymous functions**
```
let doubler = { (i: Int) -> Int in 
	return i*2 
}
```

**Tips and Tricks**

Don't need to assign function to a variable

```[1, 2, 3].map( { (i: Int) -> Int in return i * 2 } ) ```

Compiler infers type

```[1, 2, 3].map( { i in return i * 2 } )```

Single line closure expression, don't need return

```[1, 2, 3].map( { i in i * 2 } )```

Short hard for arguments

```[1, 2, 3].map( { $0 * 2 } )```

Trailing closure syntax

```[1, 2, 3].map() { $0 * 2 }```

Function has no arugments. Leave off parenthesis after function name

```[1, 2, 3].map { $0 * 2 }```

##Flexibility through Functions

Example of flexibility 

```var myArray = [3, 1, 2]```

a) `myArray.sort()` // [1, 2, 3]

b) `myArray.sort(>)` // [3, 2, 1]

c) 
```
let animals = ["elephant", "zebra", "dog"]
animals.sort { lhs, rhs in
               let l = lhs.characters.reverse()
	       let r = rhs.characters.reverse()
	       return l.lexicographicalCompare(r)
	     }
```

## Curried Functions

A sequence of functions that takes in a single argument and returns another function

**Before**

```
func isMultipleOf(n: Int, i: Int) -> Bool {
   return i%n == 0
}

let nums = 1...10
let evens = nums.filter { isMultipleOf(n: 2, i: $0) }
```

**After**

```
func isMultipleOf(n: Int) -> Int -> Bool {
   return { i in i%n == 0 }
}

let evens = nums.filter(isMultipleOf(n: 2))
```

## Functions as Delegates

Define a protocol, the delegate implements that protocol and it registers itself as the delegate so that it gets callback.

```
protocol Observable {
   mutating func register(observer: Observer)
}
```

```
protocol Observer {
   func receive(event: Any)
}
```

```
struct EventGenerator: Observable {
   var observers: [Observer] = []
   
   mutating func register(observer: Observer) {
      observers.append(observer)
   }

   func fireEvents(event: Any) {
      for observer in observers {
         observer.receive(event)
      }
   }
}
```


