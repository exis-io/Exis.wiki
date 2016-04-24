In today’s world, everything talks through API’s. This is great for developers, but one thing this quickly leads to is validation issues between languages. For example, your Swift client sends an `Int` and `String` to a Node.js backend. In order to validate you received the proper arguments in the backend, or for the client to easily consume the return value, you must add a lot of custom code. Thankfully we have a solution to this called Cumin.

Cumin (like the spice) is a library I wrote while working on [Exis](http://t.exis.io/click/blog-cumin-1?ref=https%3A%2F%2Fexis.io), so far we have support in Go, Swift, Python, Java, and Javascript. This post is an overview of its implementation in Swift. Exis is a BaaS platform that combines the scalability and deployment ease of Heroku with built-in authentication, datastore, and permissions - all built on a real-time network layer. Get started with Exis [here](http://t.exis.io/click/blog-cumin-1?ref=https%3A%2F%2Fexis.io%2Fgetting-started).

### Let’s get started

Let’s say you have some boring server API call that returns a JSON like this (1): 

```
[
    18, 
    "Joe"
]
```

And an iOS ViewController that accepts an `Int` and a `String` (2): 

```swift
class UsersController: UIViewController {
    ...

    func loadedUser(age: Int, name: String) {
        ...
    }
}
```

If we want the API server return values to directly call the `loadedUser()` function, how can we do it? Somewhere you *must* validate the return values, this is an incredibly repetitive task that we wanted to eliminate as much as possible.

Here's a modified example of an API call pulled from a production app I wrote before Cumin. (3)

```swift
// Make some random network call that returns JSON
networkOperation("/user", parameters: nil,
            
    success: { ( operation: Operation?, responseObject: AnyObject? ) in
        // Make sure we have a json array
        guard let json = responseObject as? [AnyObject] else {
            print("Didn't get a json array!")
            return
        }

        if json.length != 2 {
            print("Dont have the right length of array! Got \(json.length), expected 2")
            return 
        }

        // Make sure we have the right types
        guard let age = json[0] as? Int else {
            print("Invalid type for argument 1: got \(json[0].dynamicType), expected Int")
            return
        }

        guard let name = json[0] as? Int else {
            print("Invalid type for argument 1: got \(json[0].dynamicType), expected String")
            return
        }

        controller.loadedUser(age, name)
    },
            
    failure:  { ( operation: Operation?, error: NSError? ) -> Void in
        print(error)
    }
)

```

There's a lot of validation and deserialization. Now, granted, your favorite networking library may have less validation code, but the point stands: it’s still there, and it’s still boring.

So what can we do? Using Exis, we can eliminate this boilerplate code completely. Cumin makes one key observation: given the handler function that’s supposed to receive some transformed JSON (`loadUser` in this case,) we usually have all the information we need to completely get rid of the code block above. We can't get rid of snippets (2) and (3), but those are going to be there regardless of any API calls. At compile and runtime we *know* the results of a successful call should end up in `loadedUser` and that it takes an `Int` and a `String`.

In other words, I want to write code like this:

```swift
// Make some random network call that returns JSON
networkOperation("/users", parameters: nil, success: controller.loadedUser,      
    failure:  { ( operation: Operation?, error: NSError? ) -> Void in
        print(error)
    }
)
```

Instead of making a success block whose only purpose is validation, I want the networking library to look at `controller.loadedUser`, and validate automatically. There are two steps here: figure out what parameters the handler requires, and deserialize the JSON appropriately. 

## What’s the type?

Let’s start with validation. How does the library figure out what we need, or the number of objects and the types of each object? Can we even get at this information? 

Naive solution: can we print out the information? 

```swift
var handler = { (age: Int, name: String) in  

}

print(handler) // => Function
```

Guess not. Reflection is a set of features and tools in modern programming languages that allow you to inspect and potentially modify type information at runtime. Swift reflection is not 100%, but it’s worth a shot. 

```swift
var handler = { (age: Int, name: String) in  

}

let mirror = Mirror(reflecting: handler)
print(mirror.subjectType) // => (Int, String) -> ()
```

Hey, progress! The good news is Swift can tell `handler` accepts `Int` and `String` and returns `Void` (signified by the '()'). The bad news is `subjectType` shown like this is a String; useful for printing information about the type, less useful for actually getting the class itself. But hold on, `mirror.subjectType` only shows up as a string when you print it. It’s not actually a string, it’s an `Any.Type`. So... done? 

Not so fast. The type of `handler` is a function that takes a string and returns nothing. We can't actually get at the parameter types. We have an `Any.Type` that’s actually a `(Int, String) -> ()`. A cast will work, but short of trying all combinations of parameter types and return values it’s going to be hard to get what we need. 

```swift
var handler = { (age: Int, name: String) }
var handler2 = { (age: Int, name: String) }

let type1 = Mirror(reflecting: handler).subjectType // => (Int, String) -> ()
let type2 = Mirror(reflecting: handler2).subjectType // => (Int, String) -> ()

print(type1 == type 2) // => true

// Could cast it, but that doens't help-- have to know what we're casting to!
let realType = type1 as! ((Int, String) -> ()).Type
```

Short of first-class support for reflecting functions this is as far as the Mirror train goes. It’s hard to not get stuck in a position where we have to exhaustively try all possible function types:

```swift
// This is an "Any" to hide the real type information
var handler: Any = { (name: String) }

if let t = mirror.subjectType as? Int -> () {

} else if let t = mirror.subjectType as? Bool -> () {

} else if let t = mirror.subjectType as? String -> () {

} else if let t = mirror.subjectType as? Double -> () {

}
...

```

This is ugly, isn't going to perform well, and isn't going to scale- the possible combinations of types is just way too large. Can we reduce the number of types we're looking for? 

## The Generic Shotgun

Let’s throw some generics at the problem and capture type information when we first get the handler. 

```swift
var handler = { (age: Int, name: String) in 

}

// This guy accepts handlers and captures their type information
func cuminicate<A, B>(fn: (A, B) -> ()) {
    print(A.self, B.self)
}

cuminicate(handler) // => Int, String
```

`cuminicate` replaces the functionality of that big if statement above completely. We can immediately read the types for all handlers that accept two argument and can cover all our bases by overloading the method for more or less parameters:

```swift
// The correct overloaded cuminicate is automatically called based on the number of parameters in the handler
func cuminicate<A>(fn: (A) -> ()) { 
    print("1")
}

func cuminicate<A, B>(fn: (A, B) -> ()) { 
    print("2")
}

cuminicate({ (name: String) in }) // => 1
cuminicate({ (age: Int, name: String) in }) // => 2
```

If your immediate reaction to this is "Eww," you're not alone. Something smells here. Type information is already stored in the generics, so the key requirement is satisfied. Scalability got a lot better but hasn't gone away. We could write overloaded `cuminicates` up to 20 generics, but what happens when a user wants their handler to accept 21 variables? We just keep cranking out overloads? Lastly, `cuminicate`s are going to have to call each other with less and less generics or there's going to be a lot of redundant code. 

If `cuminicate` has a really short implementation, is it ok to just spam out 20 generic methods? The correct method is automatically assigned at compile time, so there's no performance hit to doing this other than increasing the size of the library (minimally!) Yes, a user that tries to use a handler with 21 parameters is going to have a bad time, but I'll argue they're already having a bad time if their method signatures are that extensive. 

As the title of this section hints this is the solution I ended up settling with. The final swift implementation includes a little python script that spams out each combination of overloaded methods. 

## Extend all the things

The generic shotgun, or overloading our receivers for the number of parameters for each handler, is a lot more palatable if each implementation is short. How do we do the automatic serialization concisely?

This part of the implementation depends on what Cumin is going to interact with. As an example let’s just wrap the networking call above: 

```swift
// A function from our imaginary networking library
func networkOperation(url: String, parameters: [AnyObject], success: (Operation?, AnyObject?) -> (), failure: (Operation?, NSError?) -> ()) { ... }

...

// Here's what it looks like to call the function
networkOperation("/users", parameters: nil, 
    success: { ( operation: Operation?, responseObject: AnyObject? ) in
        // do stuff with the response
    },    
    failure:nil)
```

Failure cases are left as an exercise for the reader. 

As usual, let’s try a naive approach to deserialization first:

```swift
func cuminicate<A>(url: String, params: [AnyObject], fn: (A) -> ()) { 

    networkOperation(url, parameters: params, 
        success: { ( operation: Operation?, responseObject: AnyObject? ) in
            // Still have to make sure we got a json back, but we want an array now
            guard let json = responseObject as? [AnyObject] else {
                print("Didn't get a json!")
                return
            }

            // The handler expects 2 parameters, so make sure the json only has 2 elements
            if json.count != 2 {
                return
            }

            // These end up in the final function
            var firstArgument: A? 
            var secondArgument: B? 

            // Check each object... 
            for jsonObject in json {

                // ... and compare its type against the expected type
                if A.self == String.self {
                    if let converted = jsonObject as? String {
                        // Success! We wanted a string and got one!
                        firstArgument = converted as! A
                    } else {
                        // Wanted a string, but got something else :(
                    }
                } 
                else if A.self == Int.self {
                    if let converted = jsonObject as? Int {
                        // Success! We wanted a string and got one!
                        firstArgument = converted as! A
                    } else {
                        // Wanted a string, but got something else :(
                    }
                }
                // Repeat for all json types and again for the generic types...
                ...
                else {
                    print("Have a type thats not supported! \(A.self)")
                }

            }

            // Check to make sure all arguments were assigned
            guard let first, second = firstArgument, secondArgument else { return }

            // Invoke the real handler!
            fn(first, second)
        },    
        failure: nil)
}
```

Note that `cuminicate` now takes a url and parameters to pass through to the networking call. 

This is long and messy. We're searching through types again by comparing `A.self`, which is going to work just as well as it did above: badly. What’s worse is by accepting any type with the generic `A` the handler isn't going to realize the type isn't supported until runtime! It would be nice to let developers know what’s going to work and what isn't at compile time. Finally it looks like this isn't going to be bootstrap-able easily: `cuminicate<A, B>` isn't going to be able to call `cuminicate<A>` easily, it’s going to have to reimplement a lot of code.

We're going to handle type conversion through *extensions*. An extension in swift is like a mixin in other languages-- it allows developers to inject functionality into existing classes and types. Let’s declare a new protocol that all "supported" types will implement.

```swift
protocol Cuminicable {}
```

`cuminicate` should only take function handlers that have supported types. This is done through a generic constraint.

```swift
func cuminicate<A: Cuminicable>(fn: (A) -> ())
```

Generics are still in play with `A`, but the colon and protocol act as a constraint on the valid types for the generic. Only types that implement `Cuminicable` are allowed to fill the shoes of `A`.

To declare which types are "supported" we'll declare a few types implement `Cuminicable`

```swift
extension String: Cuminicable {}
extension Int: Cuminicable {}
```

To test it we just have type an invocation of `cuminicate`.

```swift
var valid = { (name: String) in }
var invalid = { (age: Int64) in }

cuminicate("", [], valid) // ok!
cuminicate("", [], invalid) // compiler error! Int64 does not implement Cuminicable!
```

Handlers that have parameters that *haven’t* been extended with Cuminicable will fail their type checks. What about the the type conversion? Just like the generic shotgun, we'd like to rely on the captured generic types instead of having to compare types. Easiest way to do this is to drop serialization methods into Cuminicable. 

```swift
protocol Cuminicable {
    func deserialize(from: Any) -> Any
}
```

Each extension has to implement `deserialize` as needed. 

```swift
extension String: Cuminicable {
    // Note that we have to return Any here, can't return a string directly or use "Self" in a raw protocol
    func deserialize(from: Any) -> Any {
        if let converted = from as? String {
            return converted
        }

        // We didn't get a string back!
        // Handling the failure cases is left as an exercise for the reader. Returning nil or throwing an error are both good solutions
        return from
    }
}
```

Like the shotgun this seems indelicate. Again, this is how Cumin is ultimately implemented. The motto I went with was: ugly for me, clean for the user. `cuminicate` just got a lot cleaner, but we haven't dealt with scaling. Having to fill a thousand lines with `cuminicate` overloads is a deal-breaker.

## I take my curry spicy

Function currying is, simply, a way to manipulate function evaluation especially when it comes to the number of parameters. This is where Cumin gets its name. We're going to use function currying to shrink down `cuminicate` to only one line so the generic shotgun doesn't feel quite so dirty. 

Lets check out a simple example before we start currying everything. In order to consolidate the implementation of `networkOperation` we have to consolidate its inputs and outputs: incoming types and handler functions. 

If each handler function takes the appropriate number of arguments, or the arguments it actually wants, then the code for invoking each of them has to be written separately:

```swift
func cuminicate<A>(url: String, params: [AnyObject], fn: (A) -> ()) {
    ... 
    fn(firstArgument)
}

func cuminicate<A, B>(url: String, params: [AnyObject], fn: (A, B) -> ()) {
    ... 
    fn(firstArgument, secondArgument)
}
```

We can't get rid of this invocation, but we can move it out of `networkOperation` with a little currying. 

```swift
func cuminicate<A>(url: String, params: [AnyObject], fn: (A) -> ()) {
    let curriedHandler = { {args: [Any]} in return fn(args[0] as! A)}
    ... 
    curriedHandler([firstArgument])
}

func cuminicate<A, B>(url: String, params: [AnyObject], fn: (A, B) -> ()) {
    let curriedHandler = { {args: [Any]} in return fn(args[0] as! A, args[1] as! B)}
    ... 
    curriedHandler([firstArgument, secondArgument])
}
```

If you didn't catch the change, look again. Its subtle! In python this is known as a *splat* operation and in javascript it’s an *apply*. `curriedHandler` doesn't seem to do much, but it fundamentally changes how we invoke our handler by accepting an array instead of positional arguments. All `curriedHandler`s take the same argument: an array of `Any`.

On to fixing our type problem. We can turn the positional captured types into a list and spin off `networkOperation` into its own function, but there’s a better way. `curriedHandler` works with each argument individually: 

```swift
// acting on "args[0]" and "A", then B, then so on means we're already 
// implicitly iterating over each type. Can we avoid doing it again?
let curriedHandler = { {args: [Any]} in return fn(args[0] as! A, args[1] as! B)}
```

Network operation is already doing this as part of its conversion process: 

```swift
for jsonObject in jsonArray 
```

So let’s skip the middleman and bring the two together.

```swift
// Takes a json array and asks each type to deserialize its respective json
let curriedHandler = { {args: [Any]} in return fn(A.deserialize(args[0]) as! A, B.deserialize(args[1]) as! B)}}
```

This new handler packages up the deserialization and parsing in one step, which finally lets us spin off `networkOperation`.

```swift
// New wrapper function. Called from every overloaded "cuminicate" method
// Checks the incoming JSON array against the expected number of arguments and then calls the handler with the json array 
func startOperation(url: String, params: [AnyObject], expected: Int, handler: ([Any]) -> ()) {
    networkOperation(url, parameters: params, 
        success: { ( operation: Operation?, responseObject: AnyObject? ) in
            guard let jsonArray = responseObject as? [[String: AnyObject else {
                print("Didn't get a json!")
                return
            }

            if jsonArray.count != expected {
                return
            }

            handler(jsonArray)
        },    
        failure: nil)
}
```

This new method still takes a url and params, but it now needs to get passed the expected number of arguments as an `Int` since it can be called from any `cuminicate`. Here's what they look like: 

```swift
func cuminicate<A>(url: String, params: [AnyObject], fn: (A) -> ()) {
    startOperation(url, params: params, expected: 1, fn: { (args: [Any] in return fn(A.deserialize(args[0]) as! A})
}

func cuminicate<A, B>(url: String, params: [AnyObject], fn: (A, B) -> ()) {
    startOperation(url, params: params, expected: 2, hander: { (args: [Any] in return fn(A.deserialize(args[0]) as! A, B.deserialize(args[1]) as! B})
}

...

```

Where did all that code go? Deserialization, validation, and conversion are all implemented in each types `Cuminicable` extensions. `networkOperation` still has to check the length and type of the incoming JSON array to make sure inputs are ok, but that’s really all it has to do. 

## A Review

Let’s take it all from the top. From the perspective of the app developer using cumin, here's our new call: 

```swift
cuminicate("/users", parameters: [], fn: loadedUser)
```

Note that the call is glued directly to the final handler, `loadedUser` instead of wrapping it in a closure that handles validation and serialization. Because `loadedUser` takes a `String` and an `Int`, the correct overload for `cuminicate` is automatically invoked: 

```swift
func cuminicate<A, B>(url: String, params: [AnyObject], fn: (A, B) -> ()) {
    startOperation(url, params: params, expected: 2, hander: { (args: [Any] in return fn(A.deserialize(args[0]) as! A, B.deserialize(args[1]) as! B})
}
```

Let’s swap out the generics to make things clearer:

```swift
// url is "/users" and params is empty. "fn" is our method "loadedUser"
func cuminicate<Int, String>(url: String, params: [AnyObject], fn: (Int, String) -> ()) {
    startOperation(url, params: params, expected: 2, hander: { (args: [Any] in return fn(Int.deserialize(args[0]) as! Int, String.deserialize(args[1]) as! String})
}
```

`cuminicate` immediately invokes `startOperation` which invokes `networkOperation`. When the call comes back and the JSON checks pass the curried handler is finally invoked with this line in `networkOperation`:

```swift
handler(jsonArray)
```

Let’s expand the curried method to double check what’s going on: 

```swift
// Contents of "cuminicate" function
startOperation(url, 
    params: params, 
    expected: 2, 
    handler: { (args: [Any] in return fn(Int.deserialize(args[0]) as! Int, String.deserialize(args[1]) as! String})
```

Remember: `loadedUser` is passed in as `fn` to `cuminicate`. Here's the last parameter expanded with the names switched:

```swift
handler: { (args: [Any] in 
    return loadedUser(
            Int.deserialize(args[0]) as! Int,
            String.deserialize(args[1]) as! String
        )
}
```

One more example. Here's the JSON returned from some imaginary server endpoint `data`:

```
[
    false, 
    "billiam",
    14.5432346
]
```

The handler method: 

```swift
func showData(stale: Bool, name: String, confidenceRating: Double) { ... }
```

And finally the networking call: 

```swift
cuminicate("/data", params: [], fn: showData)
```

## That’s All

Cumin automates serialization and validation based on inspecting the types of given handlers. Reflection is the ideal way to track expected type information, but because Swift doesn't have complete function reflection it can't get the job done. In languages where reflection is a first-class citizen, like Go, the implementation is much cleaner. I've also written versions of Cumin for Python and Javascript. Implementation logic is much cleaner in these languages, but since static type information doesn’t exist the developer has to include some extra information to leverage the type enforcement. 

This is a very topical description of Cumin: we didn't discuss error handling, validation failures, model serialization, accepting `AnyObject` to receive raw JSON, or collections; all of which the final version of Cumin implements. This is a very fundamental overview-- look for these other topics in future posts!

Here is a few quick snippets in other languages:

Python:

```python
# the "want" decorator passes requested type information 
# Function currying in swift works a lot like decorators in python!
@want(int, str)
def loadUser(age, name):
    pass

cuminicate("/user", [], loadUser)
```

Javascript:

```
var loadUser = function(age, name) {
    ...
}

// "want" is another function curry! Note the type information passed separate from the function
cuminicate("/users", [], want(loadUser, Number, String))
```

Cumin is currently implemented internally for Exis and is not yet available as a standalone library, but we hope to quickly change that. Exis is coming out of beta and we are looking for developers to try it out, sign up for a free account [here](http://t.exis.io/click/blog-cumin-1?ref=https%3A%2F%2Fexis.io%2Fregister).

