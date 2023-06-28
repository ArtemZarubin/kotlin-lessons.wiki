# Lesson 1: Hello, World!

Welcome to the Kotlin course! In this lesson, we will get familiar with the basics of the language and write a simple "Hello, World!" program.

## Program Code

```kotlin
fun HelloWorld() {
    // Lesson #1. Hello World
    println("Hello, World!")  // Simple example of a "Hello, World!" program

    /* Recommended to declare all variables as read-only (val) by default.
    Declare mutable variables (var) only if necessary.*/

    val numberOfArms: Int = 2   // I have 2 arms
    val numberOfLegs: Int = 2   // And also 2 legs
    var myAge: Int = 16 // Surprise! I'm 16 y.o. (Maybe)
    myAge = 19  // I'm getting older =( P.S. This is my real age

    val friends: Int = 3
    println("I have $friends real friends!")
    // There are my real friends
    println("But I also have ${friends + 3} good friends.")
    // There are my usual friends
}
```
## Code Explanation
At the beginning of the program, we print the message "Hello, World!" using the **println()** function.

Next, we declare several variables:

- **numberOfArms** and **numberOfLegs** are of type **Int** and store the number of arms and legs respectively.
- **myAge** is a mutable variable (**var**), and we assign it the value 16, and then update it to 19.
- **friends** is a value that describes the number of real friends.
We print messages to the console using string interpolation. We use the friends variable and perform the calculation friends + 3 to get the total number of friends.

## Output
In this lesson, we learned the basics of the Kotlin language and wrote a simple "Hello, World!" program. We learned about the recommendations for declaring variables and used string interpolation to display messages on the console.

Congratulations on successfully running your first Kotlin program!

# Lesson 2: Basic Types and Variable Declarations
In Kotlin, every variable and data structure has a data type, which is important for determining the operations that can be performed on them. Kotlin supports type inference, where the compiler can automatically infer the data type based on the assigned value.

## Basic Types
Kotlin provides several basic types for different kinds of data:

- Integers: **Byte**, **Short**, **Int**, **Long**
- Unsigned Integers: **UByte**, **UShort**, **UInt**, **ULong**
- Floating-point Numbers: **Float**, **Double**
- Booleans: **Boolean**
- Characters: **Char**
- Strings: **String**
For more detailed information about basic types and their properties, refer to the [Kotlin documentation on Basic Types](https://kotlinlang.org/docs/basic-types.html).

## Variable Declarations
Variables can be declared and initialized in Kotlin. If a variable is declared without initialization, its type must be specified using the **:** operator.

```kotlin
// Variable declared without initialization
val d: Int
// Variable initialized
d = 3

// Variable explicitly typed and initialized
val e: String = "hello"
```
Variables must be initialized before the first read, but Kotlin allows for initialization at a later stage.

## Augmented Assignment Operators
Kotlin provides augmented assignment operators (**+=**, **-=**, ***=**, **/=**, **%=**) for performing arithmetic operations and updating the variable in-place.

```kotlin
var players = 5

// Some players leave the game
players = 3

players = players + 1 // Example of addition: 4
players += 5          // Example of addition: 9
players -= 2          // Example of subtraction: 7
players *= 3          // Example of multiplication: 21
players /= 7          // Example of division: 3
```
## Variable Usage
Variables can be used in string interpolation using the **$** symbol:

```kotlin
println("Number of players: $players") // Number of players: 3
println("Integer: $woInit") // Integer: 7620
println("My name is $myNameIs") // My name is Artem Zarubin
```
Now you have a basic understanding of basic types, variable declarations, and augmented assignment operators in Kotlin!

# Lesson 3: Collections
When programming in Kotlin, it's often necessary to group data into structures for efficient processing. Kotlin provides several collection types for this purpose: Lists, Sets, and Maps.

## Lists
Lists are ordered collections of items. They can be either read-only or mutable. To create a read-only list, use the **listOf()** function. For a mutable list, use **mutableListOf()**. Kotlin can infer the type of items stored in the list, but you can also explicitly declare the type.

```kotlin
// Read-only list
val readOnlyShapes = listOf("triangle", "square", "circle")

// Mutable list with explicit type declaration
val shapes: MutableList<String> = mutableListOf("triangle", "square", "circle")
```
You can access items in a list using the indexed access operator **[]**. Lists provide useful functions such as **first()**, **last()**, and **count()** for retrieving elements and determining the size of the list. You can also check if an item is in a list using the **in** operator.

To add or remove items from a mutable list, you can use the **add()** and **remove()** functions, respectively.

## Sets
Sets are unique unordered collections of items. They can also be either read-only or mutable. To create a read-only set, use the **setOf()** function, and for a mutable set, use **mutableSetOf()**. Kotlin can infer the item types, but explicit type declaration is also possible.

```kotlin
// Read-only set
val readOnlyFruit = setOf("apple", "banana", "cherry")

// Mutable set with explicit type declaration
val fruit: MutableSet<String> = mutableSetOf("apple", "banana", "cherry")
```
Since sets only contain unique elements, duplicate items are automatically dropped. You can check the presence of an item in a set using the **in** operator. Adding or removing items from a mutable set can be done using the **add()** and **remove()** functions.

## Maps
Maps are sets of key-value pairs, where keys are unique and map to only one value. Similar to lists and sets, maps can be read-only or mutable. To create a read-only map, use the mapOf() function, and for a mutable map, use mutableMapOf(). You can explicitly declare the types of keys and values.

```kotlin
// Read-only map
val readOnlyAccountBalances = mapOf(1 to 100, 2 to 100, 3 to 100)

// Mutable map with explicit type declaration
val accountBalances: MutableMap<Int, Int> = mutableMapOf(1 to 100, 2 to 100, 3 to 100)
```
Accessing values in a map is done using the indexed access operator **[]** with the corresponding key. Maps provide functions such as **count()**, **put()**, **remove()**, and **containsKey()** for counting items, adding or removing key-value pairs, and checking the presence of a key. The **keys** and **values** properties allow you to obtain collections of keys and values, respectively.

## Conclusion
In this lesson, you learned about collections in Kotlin, including Lists, Sets, and Maps. You explored how to create and manipulate these collection types, access their elements, and perform common operations. Collections are powerful tools for managing and processing data in your Kotlin programs.