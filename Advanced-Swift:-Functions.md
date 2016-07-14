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
Erasing Types Using Closures

Instead of storing a specific type of observers in the array of observers, store a closure instead

```
struct StringEventGenerator: Observable {
	var observers: [String -> ()] = []
	
	typealias Event = String


}
```

Replacing Protocol Callbacks with Functions


```
struct StringEventGenerator: Observable {
	var observers: [String -> ()] = []
	
	mutating func register(observer: String -> ()) {
		observers.append(observer)
	}

	func fireEvents(event: String) {
		for observer in observers {
			observer(event)
		}
	}
}
```

## inout Parameters

Pass-by-value-and-copy-back

Discuss the following
```
func inc(inout i: Int) -> () -> Int {
	return { i += 1; return i }
}
```

```
var x = 0
let fx = inc(&x)
print(fx()) // prints 1
print(x) // remains 0”
```

## Computed Properties and Subscripts

Two kinds of methods

1. Computed properties
* Looks like regular property, but doesn't use any memory to store data

2. Subscripts
* A method with unusual defining and calling convetions.

```
lazy var size: Int? = {
	// Do stuff
	return size
}()
```

```
var data: NSData {
   get {
      return ...
   }

   set {
      // Do stuff
   }
}
```

## Overloading Subscripts

Example 

```
let fibs = [0, 1, 1, 2, 3, 5]
let first = fibs[0] // 0
fibs[1..<3]
```

Can add subscripting to own types and extend existing types

```
extension CollectionType {
  subscript (safe index: Index) -> Generator.Element? {
     return indices.contains(index) ? self[index] : nil
  }
}
```

```
let array = [1, 2, 3]

for index in -20...20 {
  if let item = array[safe: index] {
      print(item)
  }
}
```

Subscripts can also take more than one parameter

```
extension Dictionary {
	subscript(key: Key, or defaultValue: Value) -> Value {
		get {
			return self[key] ?? defaultValue
		}
		set(newValue) {
			self[key] = newValue
		}
	}
}
```

## Autoclosure

Automatically create a closue around an argument

```
func and(l: Bool, @autoclosure _ r: () -> Bool) -> Bool {
   guard l else { return false }
   return r()
}
```

```
if and(!evens.isEmpty, evens[0] > 10) {
   // Perform some work
}
```

## The noescape Annotation

Closure will not be referenced outside the scope of the function. 
No need for weak or unowned annotations.

Ex. `map` takes in `@noescape transform: (Self.Generator.Element) throws -> T`

By default, all parameters annotated as `@autoclosure` are automatically also `@noescape`