# JAVA MOCK EXAMINATION PAPERS
## COMSM0086 — Programming in Java
### University of Bristol — School of Computer Science

---

# JAVA MINI MOCK 1

**UNIVERSITY OF BRISTOL**
**School of Computer Science**

**Unit:** COMSM0086 Programming in Java
**Duration:** 45 minutes
**Total Questions:** 25 (Multiple Choice)
**Instructions:** Each question has exactly ONE correct answer from options (a)–(e). No partial credit. No penalty for wrong answers. Circle or mark your chosen answer on the answer sheet.

---

**1.** What is the output of the following code?

```java
public class Main {
    public static void main(String[] args) {
        int x = 5;
        System.out.println(x++);
        System.out.println(++x);
    }
}
```

a) 5 then 6

b) 5 then 7

c) 6 then 7

d) 6 then 8

e) 5 then 8


---

**2.** Which of the following is a valid entry point for a Java application?

a) `public void main(String[] args)`

b) `static void main(String args)`

c) `public static void main(String[] args)`

d) `public static int main(String[] args)`

e) `public main(String[] args)`


---

**3.** What does the JVM execute?

a) `.java` source files directly

b) Machine code compiled by `javac`

c) Bytecode stored in `.class` files

d) XML configuration descriptors

e) Assembly language instructions


---

**4.** What is the output of the following?

```java
String s = "Hello";
s = s + " World";
System.out.println(s.length());
```

a) 5

b) 10

c) 11

d) 12

e) 6


---

**5.** Which keyword prevents a method from being overridden in a subclass?

a) `static`

b) `abstract`

c) `private`

d) `final`

e) `sealed`


---

**6.** Consider the following class hierarchy:

```java
class Animal {
    public String sound() { return "..."; }
}
class Dog extends Animal {
    public String sound() { return "Woof"; }
}
```

What is printed by:

```java
Animal a = new Dog();
System.out.println(a.sound());
```

a) `...`

b) `Woof`

c) Compilation error

d) Runtime exception

e) `null`


---

**7.** Which access modifier makes a field accessible only within its own class?

a) `public`

b) `protected`

c) `default` (no modifier)

d) `private`

e) `internal`


---

**8.** What is printed?

```java
int[] arr = {10, 20, 30, 40, 50};
System.out.println(arr[arr.length - 2]);
```

a) 30

b) 40

c) 50

d) 20

e) 10


---

**9.** Which statement about constructors is correct?

a) A constructor must have a return type of `void`

b) A constructor name must differ from the class name

c) A class can have only one constructor

d) Constructors can be overloaded

e) Constructors are inherited by subclasses


---

**10.** What happens when the following code runs?

```java
String a = "Java";
String b = "Java";
System.out.println(a == b);
System.out.println(a.equals(b));
```

a) `false` then `false`

b) `true` then `false`

c) `false` then `true`

d) `true` then `true`

e) Compilation error


---

**11.** Which of the following correctly declares an `ArrayList` of `String` in modern Java?

a) `ArrayList list = new ArrayList<String>();`

b) `List<String> list = new ArrayList<String>();`

c) `List<String> list = new ArrayList<>();`

d) Both b and c are correct

e) `ArrayList<String> list = new List<>();`


---

**12.** What is the output?

```java
int x = 10;
int y = 3;
System.out.println(x % y);
System.out.println(x >> 1);
```

a) 1 then 5

b) 3 then 5

c) 1 then 4

d) 3 then 4

e) 0 then 5


---

**13.** Which of the following is an unchecked exception?

a) `IOException`

b) `SQLException`

c) `NullPointerException`

d) `FileNotFoundException`

e) `ClassNotFoundException`


---

**14.** What is the correct way to handle a checked exception?

a) Ignore it — the JVM handles it automatically

b) Use a `try-catch` block or declare it with `throws` in the method signature

c) Use only `throw` to re-throw it

d) Wrap it in an `if` statement

e) Checked exceptions cannot be handled in Java


---

**15.** Consider:

```java
class Shape {
    public double area() { return 0.0; }
}
class Circle extends Shape {
    double r;
    Circle(double r) { this.r = r; }
    public double area() { return Math.PI * r * r; }
}
```

What is the output of:

```java
Shape s = new Circle(1.0);
System.out.println(s.area() > 3.0);
```

a) `false`

b) `true`

c) Compilation error

d) `0.0`

e) Runtime exception


---

**16.** In the MVC pattern as applied to the OXO game, which component is responsible for handling user input?

a) Model

b) View

c) Controller

d) Interface

e) Observer


---

**17.** What is printed?

```java
for (int i = 0; i < 5; i++) {
    if (i == 3) break;
    System.out.print(i + " ");
}
```

a) `0 1 2 3 4`

b) `0 1 2 3`

c) `0 1 2`

d) `1 2 3`

e) `0 1 2 3 `


---

**18.** Which of the following correctly describes the relationship between a superclass and subclass?

a) A subclass IS-A superclass

b) A superclass IS-A subclass

c) A subclass HAS-A superclass

d) They share the same memory address

e) Subclasses cannot override superclass methods


---

**19.** What is the output?

```java
int a = 6;
int b = 3;
System.out.println(a & b);
System.out.println(a | b);
```

a) 2 then 7

b) 2 then 6

c) 3 then 7

d) 0 then 7

e) 6 then 7


---

**20.** Which keyword is used to explicitly call a superclass constructor?

a) `this()`

b) `super()`

c) `parent()`

d) `base()`

e) `extends()`


---

**21.** What does `@Override` do in Java?

a) Forces the JVM to always use the overriding method

b) Is a compiler annotation that checks the method actually overrides a superclass method

c) Marks a method as overloaded

d) Prevents the method from being called polymorphically

e) Has no effect; it is purely documentation


---

**22.** What is the output?

```java
String s = "Programming";
System.out.println(s.substring(0, 4));
System.out.println(s.charAt(3));
```

a) `Prog` then `g`

b) `Prog` then `g`

c) `Prog` then `g`

d) `Prog` then `r`

e) `Prog` then `o`


---

**23.** In Java, what is the default value of an uninitialized `int` field in a class?

a) `null`

b) `undefined`

c) `-1`

d) `0`

e) Compilation error


---

**24.** Which interface must a class implement to be used in a for-each loop?

a) `Iterator<E>`

b) `Iterable<E>`

c) `Collection<E>`

d) `Enumerable<E>`

e) `Loopable<E>`


---

**25.** What is printed?

```java
enum Season { SPRING, SUMMER, AUTUMN, WINTER }
Season s = Season.AUTUMN;
System.out.println(s.ordinal());
System.out.println(s.name());
```

a) 2 then `AUTUMN`

b) 3 then `AUTUMN`

c) 2 then `autumn`

d) 1 then `SUMMER`

e) 3 then `autumn`


---
---

# JAVA MINI MOCK 2

**UNIVERSITY OF BRISTOL**
**School of Computer Science**

**Unit:** COMSM0086 Programming in Java
**Duration:** 45 minutes
**Total Questions:** 26 (Multiple Choice)
**Instructions:** Each question has exactly ONE correct answer from options (a)–(e). No partial credit. No penalty for wrong answers. Circle or mark your chosen answer on the answer sheet.

---

**1.** What is the output of the following code?

```java
public class Test {
    static int count = 0;
    public Test() { count++; }
    public static void main(String[] args) {
        Test t1 = new Test();
        Test t2 = new Test();
        Test t3 = new Test();
        System.out.println(Test.count);
    }
}
```

a) 0

b) 1

c) 2

d) 3

e) Compilation error


---

**2.** Which of the following statements about interfaces in Java is correct?

a) An interface can contain instance variable fields with values

b) A class can implement multiple interfaces

c) An interface can extend a class

d) Interface methods must always be `abstract`

e) A class implementing an interface need not implement all its methods


---

**3.** What is the output?

```java
int x = 2;
x *= 3 + 1;
System.out.println(x);
```

a) 7

b) 8

c) 10

d) 12

e) 14


---

**4.** Which of the following correctly describes an abstract class?

a) It cannot have any constructors

b) It can be instantiated directly

c) It can have both abstract and concrete methods

d) All its methods must be abstract

e) It cannot extend another class


---

**5.** What happens when you attempt to cast an object to an incompatible type?

```java
Animal a = new Dog();
Cat c = (Cat) a;
```

a) Compilation error

b) `NullPointerException`

c) `ClassCastException` at runtime

d) The object is silently converted to `Cat`

e) `IllegalArgumentException`


---

**6.** Which collection type allows key-value pair storage?

a) `ArrayList<E>`

b) `LinkedList<E>`

c) `HashMap<K,V>`

d) `TreeSet<E>`

e) `Stack<E>`


---

**7.** What is printed?

```java
List<Integer> nums = new ArrayList<>();
nums.add(1); nums.add(2); nums.add(3);
int sum = 0;
for (int n : nums) sum += n;
System.out.println(sum);
```

a) 0

b) 1

c) 3

d) 6

e) 123


---

**8.** In the OXO game MVC, what does the Model store?

a) The visual rendering of the board

b) The game logic and current state (board contents, players, win threshold)

c) The user's keyboard input

d) The network connection details

e) The animation frames


---

**9.** What is the output?

```java
try {
    int[] arr = new int[3];
    arr[5] = 10;
    System.out.println("Done");
} catch (ArrayIndexOutOfBoundsException e) {
    System.out.println("Caught");
} finally {
    System.out.println("Finally");
}
```

a) `Done` then `Finally`

b) `Caught`

c) `Caught` then `Finally`

d) `Finally`

e) `Done`


---

**10.** Which is the correct way to declare a static method that returns the number of instances created?

a) `public int getCount() { return count; }`

b) `public static int getCount() { return count; }`

c) `static public void getCount() { return count; }`

d) `public final int getCount() { return count; }`

e) `abstract static int getCount();`


---

**11.** What is the output?

```java
String s = "Hello World";
System.out.println(s.contains("World"));
System.out.println(s.indexOf("o"));
```

a) `true` then 4

b) `true` then 7

c) `false` then 4

d) `true` then 4

e) `false` then 7


---

**12.** Which statement about the `finally` block is correct?

a) It only executes when no exception is thrown

b) It only executes when an exception is thrown

c) It always executes, whether or not an exception is thrown

d) It executes before the `try` block

e) It replaces the `catch` block


---

**13.** What is printed?

```java
class Counter {
    static int n = 0;
    static { n = 10; }
    Counter() { n++; }
}
public class Main {
    public static void main(String[] args) {
        System.out.println(Counter.n);
        new Counter();
        System.out.println(Counter.n);
    }
}
```

a) 0 then 1

b) 10 then 11

c) 0 then 10

d) 10 then 10

e) 1 then 11


---

**14.** What is the key difference between `Iterator<E>` and `Iterable<E>`?

a) They are identical

b) `Iterable<E>` has a `hasNext()` method; `Iterator<E>` has `iterator()`

c) `Iterable<E>` has `iterator()` which returns an `Iterator<E>`; `Iterator<E>` has `hasNext()` and `next()`

d) `Iterator<E>` is used in for-each loops; `Iterable<E>` is used in while loops

e) `Iterable<E>` extends `Iterator<E>`


---

**15.** What does Single Dynamic Dispatch mean in Java?

a) A method is selected at compile time based on the declared type

b) A method is selected at runtime based on the actual type of the object the method is called on

c) A method is selected based on both the receiver and argument types at runtime

d) Only one method can be dispatched per JVM call

e) Static methods are dispatched dynamically


---

**16.** What is printed?

```java
int a = 0b1010;  // binary 10
int b = 0b1100;  // binary 12
System.out.println(a & b);
System.out.println(a | b);
```

a) 8 then 14

b) 2 then 14

c) 10 then 12

d) 8 then 12

e) 2 then 12


---

**17.** Which exception would be thrown by the following code?

```java
String s = null;
System.out.println(s.length());
```

a) `IllegalStateException`

b) `ArrayIndexOutOfBoundsException`

c) `ClassCastException`

d) `NullPointerException`

e) `StringIndexOutOfBoundsException`


---

**18.** What does `ConcurrentModificationException` indicate?

a) Two threads accessed the same variable

b) A collection was modified while being iterated using an iterator (fail-fast)

c) The collection exceeded its maximum capacity

d) A deadlock occurred in a multithreaded application

e) An illegal cast was performed during iteration


---

**19.** In the Visitor pattern, what is the purpose of the `accept(Visitor v)` method in an element class?

a) To create a new visitor object

b) To call `v.visit(this)`, enabling double dispatch

c) To iterate through all elements

d) To override the visitor's behavior

e) To check if the visitor is compatible with the element


---

**20.** What is the output?

```java
enum Day { MON, TUE, WED, THU, FRI, SAT, SUN }
System.out.println(Day.WED.ordinal());
System.out.println(Day.values().length);
```

a) 2 then 6

b) 3 then 7

c) 2 then 7

d) 3 then 6

e) 1 then 7


---

**21.** What does the `instanceof` operator do?

a) Checks if an object is exactly of the specified type (no subclasses)

b) Checks if an object is an instance of the specified type or any of its subtypes

c) Casts an object to the specified type

d) Returns the class name of an object

e) Creates a new instance of the specified type


---

**22.** What is printed by the following code?

```java
public class Main {
    public static void increment(int x) {
        x = x + 10;
    }
    public static void main(String[] args) {
        int val = 5;
        increment(val);
        System.out.println(val);
    }
}
```

a) 15

b) 5

c) 10

d) 0

e) Compilation error


---

**23.** In Java's exception hierarchy, which of the following is a direct subclass of `Throwable`?

a) `RuntimeException`

b) `Exception`

c) `NullPointerException`

d) `IOException`

e) Both b and c


---

**24.** What must a class implement to provide a custom iterator via the for-each loop?

a) `Cloneable`

b) `Serializable`

c) `Comparable<T>`

d) `Iterable<T>`

e) `Iterator<T>`


---

**25.** What is the output?

```java
class Foo {
    int x;
    Foo(int x) { this.x = x; }
}
public class Main {
    public static void modify(Foo f) {
        f.x = 99;
    }
    public static void main(String[] args) {
        Foo obj = new Foo(1);
        modify(obj);
        System.out.println(obj.x);
    }
}
```

a) 1

b) 0

c) 99

d) Compilation error

e) Runtime exception


---

**26.** When a DB server command is successful, it returns a response beginning with:

a) `SUCCESS:`

b) `RESULT:`

c) `[OK]`

d) `OK:`

e) `[SUCCESS]`


---
---

# JAVA PRACTICE PAPER

**UNIVERSITY OF BRISTOL**
**School of Computer Science**

**Unit:** COMSM0086 Programming in Java
**Duration:** 90 minutes
**Total Questions:** 50 (Multiple Choice)
**Instructions:** Each question has exactly ONE correct answer from options (a)–(e). No partial credit. No penalty for wrong answers. Circle or mark your chosen answer on the answer sheet.

---

**1.** What is the output?

```java
public class Main {
    public static void main(String[] args) {
        int i = 0;
        while (i < 3) {
            System.out.print(i++ + " ");
        }
    }
}
```

a) `1 2 3`

b) `0 1 2`

c) `0 1 2 3`

d) `1 2 3 `

e) Infinite loop


---

**2.** Which of the following correctly describes Java's "Write Once, Run Anywhere" feature?

a) Java source files run directly without compilation

b) `javac` produces platform-specific machine code for each OS

c) `javac` compiles source to bytecode, which the JVM interprets/compiles on any platform

d) The JIT compiler produces portable bytecode

e) Java programs only run on Windows


---

**3.** Which OOP principle is described as "the ability of different objects to respond to the same message in different ways"?

a) Encapsulation

b) Abstraction

c) Inheritance

d) Polymorphism

e) Composition


---

**4.** What is the output?

```java
int x = 10;
System.out.println(x >> 2);
```

a) 40

b) 5

c) 2

d) 8

e) 2.5


---

**5.** Which of the following is a checked exception?

a) `NullPointerException`

b) `ArrayIndexOutOfBoundsException`

c) `IOException`

d) `StackOverflowError`

e) `ClassCastException`


---

**6.** What is printed?

```java
class Vehicle {
    String type() { return "Vehicle"; }
}
class Car extends Vehicle {
    String type() { return "Car"; }
}
class ElectricCar extends Car {
    String type() { return "ElectricCar"; }
}
Vehicle v = new ElectricCar();
System.out.println(v.type());
```

a) `Vehicle`

b) `Car`

c) `ElectricCar`

d) Compilation error

e) `null`


---

**7.** Which of the following statements about `static` fields is correct?

a) Each instance of the class has its own copy of a static field

b) Static fields are only accessible from static methods

c) Static fields are shared among all instances of a class

d) Static fields cannot be initialized in a static block

e) Static fields must be `final`


---

**8.** What is the output?

```java
String s = "abcde";
System.out.println(s.substring(1, 3));
```

a) `abc`

b) `bc`

c) `bcd`

d) `ab`

e) `cd`


---

**9.** A class that cannot be instantiated and may contain abstract methods is called:

a) A final class

b) An interface

c) An abstract class

d) A sealed class

e) A static class


---

**10.** What is the output?

```java
List<String> words = new ArrayList<>();
words.add("Apple"); words.add("Banana"); words.add("Cherry");
words.remove(1);
System.out.println(words);
```

a) `[Apple, Cherry]`

b) `[Apple, Banana]`

c) `[Banana, Cherry]`

d) `[Apple, Banana, Cherry]`

e) `[]`


---

**11.** Which keyword is used to throw an exception manually?

a) `throws`

b) `raise`

c) `throw`

d) `except`

e) `signal`


---

**12.** What is the output?

```java
int a = 5, b = 5;
System.out.println(a++ == b++);
System.out.println(a == b);
```

a) `false` then `true`

b) `true` then `true`

c) `true` then `false`

d) `false` then `false`

e) Compilation error


---

**13.** In the Iterator pattern, which method checks if more elements exist?

a) `next()`

b) `peek()`

c) `hasNext()`

d) `hasMore()`

e) `isEnd()`


---

**14.** Which statement is true about Java arrays?

a) Arrays in Java grow automatically when full

b) An array's length is accessed via `array.length()`

c) Arrays can only hold primitive types

d) The length of an array is fixed at creation time

e) Arrays are passed by reference, so reassigning the parameter changes the caller's variable


---

**15.** What is the output?

```java
enum Color { RED, GREEN, BLUE }
Color c = Color.valueOf("GREEN");
System.out.println(c.ordinal());
```

a) 0

b) 1

c) 2

d) 3

e) Compilation error


---

**16.** Which design pattern separates data access logic from the user interface in the OXO game?

a) Singleton

b) Factory

c) Observer

d) MVC (Model-View-Controller)

e) Strategy


---

**17.** What is the output?

```java
int[] arr = new int[5];
arr[2] = 7;
for (int val : arr) {
    System.out.print(val + " ");
}
```

a) `0 0 7 0 0`

b) `7 0 0 0 0`

c) `0 7 0 0 0`

d) `null null 7 null null`

e) `0 0 0 7 0`


---

**18.** Which of the following best describes double dispatch?

a) Calling the same method twice on the same object

b) Method selection based on the types of both the receiver and one argument at runtime

c) Using two for loops to traverse a 2D array

d) Overloading a method with two parameters

e) Dispatching a method call to two different threads


---

**19.** What is the output?

```java
class Parent {
    Parent() { System.out.println("Parent"); }
}
class Child extends Parent {
    Child() { System.out.println("Child"); }
}
new Child();
```

a) `Child`

b) `Parent`

c) `Parent` then `Child`

d) `Child` then `Parent`

e) Compilation error


---

**20.** Which of the following is the correct signature of the `hasNext()` method in `Iterator<E>`?

a) `boolean hasNext(E element)`

b) `E hasNext()`

c) `boolean hasNext()`

d) `void hasNext()`

e) `int hasNext()`


---

**21.** What is the output?

```java
int x = 15;
System.out.println(x & 9);
System.out.println(x | 9);
```

a) 9 then 15

b) 8 then 14

c) 9 then 14

d) 1 then 15

e) 8 then 15


---

**22.** Which of the following correctly describes the Visitor pattern's `visit()` method?

a) It traverses the element tree automatically

b) It is defined in the element class and calls the visitor

c) It is defined in the concrete visitor and contains the operation logic for a specific element type

d) It replaces the element's own methods

e) It must return `void`


---

**23.** What is the output?

```java
String s1 = new String("test");
String s2 = new String("test");
System.out.println(s1 == s2);
System.out.println(s1.equals(s2));
```

a) `true` then `true`

b) `false` then `false`

c) `true` then `false`

d) `false` then `true`

e) Compilation error


---

**24.** In Java, a class declared as `abstract` can:

a) Be instantiated with `new`

b) Not have any constructors

c) Contain concrete (non-abstract) methods

d) Only extend other abstract classes

e) Not implement interfaces


---

**25.** What is the output?

```java
int sum = 0;
for (int i = 1; i <= 5; i++) {
    if (i % 2 == 0) continue;
    sum += i;
}
System.out.println(sum);
```

a) 15

b) 6

c) 9

d) 10

e) 12


---

**26.** Which method must be implemented by a class that implements `Iterable<T>`?

a) `hasNext()`

b) `next()`

c) `iterator()`

d) `forEach()`

e) `stream()`


---

**27.** What exception is thrown if you try to modify an `ArrayList` while iterating it with an `Iterator`?

a) `ModificationException`

b) `IllegalStateException`

c) `ConcurrentModificationException`

d) `UnsupportedOperationException`

e) `IndexOutOfBoundsException`


---

**28.** What is the output?

```java
class A {
    void greet(A other) { System.out.println("A meets A"); }
    void greet(B other) { System.out.println("A meets B"); }
}
class B extends A {
    void greet(A other) { System.out.println("B meets A"); }
    void greet(B other) { System.out.println("B meets B"); }
}
A x = new B();
A y = new A();
x.greet(y);
```

a) `A meets A`

b) `B meets A`

c) `A meets B`

d) `B meets B`

e) Compilation error


---

**29.** What does the `throws` keyword in a method signature indicate?

a) The method will definitely throw that exception

b) The method manually throws that exception using `throw`

c) The caller of the method must handle or declare that checked exception

d) The exception is suppressed inside the method

e) The exception type is caught inside the method


---

**30.** What is the output?

```java
int[] a = {1, 2, 3};
int[] b = a;
b[0] = 99;
System.out.println(a[0]);
```

a) 1

b) 99

c) 0

d) Compilation error

e) Runtime exception


---

**31.** Which of the following is NOT a valid way to iterate over a `List<String>` called `list`?

a) `for (String s : list)`

b) `list.forEach(s -> ...)`

c) Using `Iterator<String> it = list.iterator()`

d) `for (int i = 0; i < list.length; i++)`

e) `for (int i = 0; i < list.size(); i++)`


---

**32.** What is the output?

```java
class Box<T> {
    T value;
    Box(T v) { value = v; }
    T get() { return value; }
}
Box<Integer> b = new Box<>(42);
System.out.println(b.get() + 8);
```

a) `428`

b) `50`

c) Compilation error

d) `42`

e) `8`


---

**33.** In the Visitor pattern applied to a binary tree with `Fork` and `Leaf` nodes, what does `SumVisitor.visit(Leaf l)` typically do?

a) Return the number of leaves

b) Return `l.value` (contributing the leaf's value to the sum)

c) Recurse into the leaf's children

d) Modify the leaf's value

e) Always return 0


---

**34.** What is the output?

```java
int x = 7;
String result = (x > 5) ? "big" : "small";
System.out.println(result);
```

a) `small`

b) `big`

c) `true`

d) `7`

e) Compilation error


---

**35.** Which of the following correctly describes how Java passes arguments to methods?

a) All arguments are passed by reference

b) Primitive types are passed by value; objects are passed by reference (the reference itself is passed by value)

c) Objects are passed by value (a full copy is made)

d) All arguments are passed by reference, allowing methods to reassign the caller's variable

e) Java uses pass-by-pointer like C


---

**36.** What is the output?

```java
abstract class Shape {
    abstract double area();
    void print() { System.out.println("Area: " + area()); }
}
class Square extends Shape {
    double side;
    Square(double s) { side = s; }
    double area() { return side * side; }
}
new Square(3).print();
```

a) `Area: 0.0`

b) `Area: 6.0`

c) `Area: 9.0`

d) Compilation error

e) `Area: 3.0`


---

**37.** Which collection preserves insertion order and allows duplicate elements?

a) `HashSet<E>`

b) `TreeSet<E>`

c) `HashMap<K,V>`

d) `ArrayList<E>`

e) `LinkedHashSet<E>`


---

**38.** What is printed?

```java
int count = 0;
for (int i = 0; i < 4; i++) {
    for (int j = i; j < 4; j++) {
        count++;
    }
}
System.out.println(count);
```

a) 16

b) 12

c) 10

d) 8

e) 6


---

**39.** What is the purpose of the `buffered` wrappers (`BufferedReader`, `BufferedWriter`) in Java I/O?

a) To encrypt file contents automatically

b) To perform byte-by-byte reading without any overhead

c) To improve performance by reducing the number of disk I/O operations via buffering

d) To parse structured data formats like JSON

e) To enable reading from network sockets only


---

**40.** What is the output?

```java
class Robot {
    void act(Robot other) { System.out.println("Robot-Robot"); }
}
class Carrier extends Robot {
    void act(Robot other) { System.out.println("Carrier-Robot"); }
    void act(Carrier other) { System.out.println("Carrier-Carrier"); }
}
Robot r = new Carrier();
Robot c = new Carrier();
r.act(c);
```

a) `Robot-Robot`

b) `Carrier-Robot`

c) `Carrier-Carrier`

d) Compilation error

e) `Robot-Carrier`


---

**41.** Which of the following about `enum` in Java is correct?

a) `enum` types cannot have methods

b) `enum` types cannot have fields

c) `enum` values are implicitly `public static final`

d) An `enum` can extend a class

e) `enum.ordinal()` starts at 1


---

**42.** What is printed?

```java
String[] fruits = {"apple", "banana", "cherry"};
for (String f : fruits) {
    if (f.startsWith("b")) {
        System.out.println(f.toUpperCase());
        break;
    }
}
```

a) `apple`

b) `BANANA`

c) `banana`

d) `CHERRY`

e) Nothing is printed


---

**43.** In the DB server project, which data format is used to persist table data to files?

a) JSON (comma-separated)

b) XML tags

c) Tab-separated values (TSV)

d) Binary serialization

e) CSV (comma-separated values)


---

**44.** What is the output?

```java
int a = 3;
int b = ++a * 2;
System.out.println(a);
System.out.println(b);
```

a) 3 then 6

b) 4 then 6

c) 4 then 8

d) 3 then 8

e) 4 then 7


---

**45.** What does `instanceof` return when called on a `null` reference?

a) `true`

b) `false`

c) `NullPointerException`

d) Compilation error

e) `undefined`


---

**46.** Which of the following is true about the `finally` block when a `return` statement is in the `try` block?

a) The `finally` block is skipped

b) The `finally` block executes before the method returns

c) The `finally` block executes after the method returns

d) A compilation error occurs

e) The return value is discarded


---

**47.** What is the output?

```java
import java.util.*;
Deque<Integer> deque = new ArrayDeque<>();
deque.push(1);
deque.push(2);
deque.push(3);
System.out.println(deque.pop());
System.out.println(deque.peek());
```

a) 1 then 2

b) 3 then 2

c) 1 then 1

d) 3 then 3

e) 2 then 1


---

**48.** Which annotation should be placed on a method to indicate it overrides a superclass method, causing a compile-time check?

a) `@Virtual`

b) `@Overload`

c) `@Override`

d) `@Polymorphic`

e) `@Inherit`


---

**49.** In the context of the OXO exception handling, which exception would be thrown when a cell that is already occupied is played?

a) `OXOException`

b) `InvalidIdentifierException`

c) `OutsideBoardException`

d) `CellAlreadyTakenException`

e) `IllegalMoveException`


---

**50.** What is the output?

```java
class Calc {
    static int add(int... nums) {
        int total = 0;
        for (int n : nums) total += n;
        return total;
    }
}
System.out.println(Calc.add(1, 2, 3));
System.out.println(Calc.add());
```

a) 6 then 0

b) 6 then 1

c) 123 then 0

d) Compilation error

e) 6 then `null`


---
---

# COMPLETE ANSWER KEY

---

## Mini Mock 1 — Answer Key (25 Questions)

| Q  | Answer | Notes |
|----|--------|-------|
| 1  | b      | `x++` returns 5 then increments to 6; `++x` pre-increments to 7 then returns 7 |
| 2  | c      | Standard Java main signature: `public static void main(String[] args)` |
| 3  | c      | JVM executes bytecode (`.class` files) |
| 4  | c      | `"Hello"` (5) + `" World"` (6) = `"Hello World"` (11 chars) |
| 5  | d      | `final` prevents overriding |
| 6  | b      | Single dynamic dispatch selects `Dog.sound()` at runtime |
| 7  | d      | `private` is the most restrictive access modifier |
| 8  | b      | `arr.length - 2` = `5 - 2` = 3; `arr[3]` = 40 |
| 9  | d      | Constructors can be overloaded (same name, different parameters) |
| 10 | d      | String literals from the pool: `==` is `true`; `equals()` is always `true` |
| 11 | d      | Both `new ArrayList<String>()` and `new ArrayList<>()` (diamond) are valid |
| 12 | a      | `10 % 3` = 1; `10 >> 1` = 5 |
| 13 | c      | `NullPointerException` is an unchecked (`RuntimeException`) |
| 14 | b      | Checked exceptions require `try-catch` or `throws` declaration |
| 15 | b      | π × 1² ≈ 3.14159 > 3.0, so `true` |
| 16 | c      | Controller handles user input in MVC |
| 17 | c      | Loop prints 0, 1, 2 then breaks when `i == 3` |
| 18 | a      | IS-A relationship: `Dog` IS-A `Animal` |
| 19 | a      | 6 = `0110`, 3 = `0011`; AND = `0010` = 2; OR = `0111` = 7 |
| 20 | b      | `super()` calls the superclass constructor |
| 21 | b      | `@Override` is a compile-time annotation verifying the override |
| 22 | b      | `substring(0,4)` = `"Prog"`; `charAt(3)` = `'g'` |
| 23 | d      | Default value of uninitialized `int` field is `0` |
| 24 | b      | `Iterable<E>` enables for-each; `Iterator<E>` provides `hasNext()`/`next()` |
| 25 | a      | `AUTUMN` has ordinal 2 (0-indexed: SPRING=0, SUMMER=1, AUTUMN=2); `name()` returns `"AUTUMN"` |

---

## Mini Mock 2 — Answer Key (26 Questions)

| Q  | Answer | Notes |
|----|--------|-------|
| 1  | d      | Static field `count` is shared; 3 constructors called → `count` = 3 |
| 2  | b      | A class can implement multiple interfaces |
| 3  | b      | `x *= 3 + 1` → `x = 2 * 4` = 8 (operator precedence: `+` before `*=`) |
| 4  | c      | Abstract class can have both abstract and concrete methods |
| 5  | c      | Incompatible cast throws `ClassCastException` at runtime |
| 6  | c      | `HashMap<K,V>` stores key-value pairs |
| 7  | d      | 1 + 2 + 3 = 6 |
| 8  | b      | The Model stores game state and logic |
| 9  | c      | Exception caught → "Caught"; `finally` always runs → "Finally" |
| 10 | b      | `public static int getCount()` is the correct signature |
| 11 | a      | `contains("World")` = `true`; `indexOf("o")` = 4 (first 'o') |
| 12 | c      | `finally` always executes regardless of exceptions |
| 13 | b      | Static block sets `n=10`; `Counter.n` prints 10; constructor increments to 11 |
| 14 | c      | `Iterable` has `iterator()`; `Iterator` has `hasNext()` and `next()` |
| 15 | b      | Single dynamic dispatch = runtime method selection based on receiver's actual type |
| 16 | a      | `1010 & 1100` = `1000` = 8; `1010 | 1100` = `1110` = 14 |
| 17 | d      | Calling any method on `null` throws `NullPointerException` |
| 18 | b      | Fail-fast iterators throw `ConcurrentModificationException` on structural modification |
| 19 | b      | `accept(v)` calls `v.visit(this)`, performing the second dispatch |
| 20 | c      | `WED` ordinal = 2; `Day.values().length` = 7 |
| 21 | b      | `instanceof` returns `true` for the type and all subtypes |
| 22 | b      | Primitives are pass-by-value; `val` in `main` is unchanged → 5 |
| 23 | b      | `Exception` and `Error` are both direct subclasses of `Throwable` |
| 24 | d      | Implementing `Iterable<T>` enables for-each loop support |
| 25 | c      | Object references are passed by value; the object's field `f.x` is mutated → 99 |
| 26 | c      | DB server success response begins with `[OK]` |

---

## Practice Paper — Answer Key (50 Questions)

| Q  | Answer | Notes |
|----|--------|-------|
| 1  | b      | `i++` post-increment: prints 0, 1, 2 then loop ends |
| 2  | c      | `javac` → bytecode → JVM executes on any platform |
| 3  | d      | Polymorphism: same message, different behaviors |
| 4  | c      | `15 >> 2` = 3 (divide by 4, integer); Wait: `10 >> 2` = 2 (10/4=2 integer) |
| 5  | c      | `IOException` is a checked exception |
| 6  | c      | Most-derived type `ElectricCar` method is dispatched |
| 7  | c      | Static fields are class-level, shared by all instances |
| 8  | b      | `substring(1,3)` returns chars at index 1 and 2: `"bc"` |
| 9  | c      | Abstract class: cannot instantiate, may have abstract methods |
| 10 | a      | `remove(1)` removes index 1 ("Banana") → `[Apple, Cherry]` |
| 11 | c      | `throw` manually throws an exception |
| 12 | b      | Both `a++` and `b++` use post-increment: `5==5` is `true`; after: both are 6, `a==b` is `true` |
| 13 | c      | `hasNext()` checks for remaining elements |
| 14 | d      | Arrays have fixed length set at creation |
| 15 | b      | `GREEN` has ordinal 1 (RED=0, GREEN=1, BLUE=2) |
| 16 | d      | MVC separates data/logic from UI |
| 17 | a      | Default `int` array values are 0; index 2 = 7 |
| 18 | b      | Double dispatch: method selection based on both receiver and argument types at runtime |
| 19 | c      | Superclass constructor called first: `Parent` then `Child` |
| 20 | c      | `boolean hasNext()` is the correct signature |
| 21 | a      | 15=`1111`, 9=`1001`; AND=`1001`=9; OR=`1111`=15 |
| 22 | c      | `visit()` is in the concrete visitor and contains the operation logic |
| 23 | d      | `new String()` creates heap objects, `==` checks references → `false`; `equals()` checks content → `true` |
| 24 | c      | Abstract class can contain concrete methods |
| 25 | c      | Sum of odd numbers 1+3+5=9 |
| 26 | c      | `Iterable<T>` requires implementing `iterator()` |
| 27 | c      | `ConcurrentModificationException` (fail-fast iterator) |
| 28 | b      | `x` is `Carrier` at runtime → `Carrier.greet(A)` is called (argument `y` is declared `A`) → `B meets A` |
| 29 | c      | `throws` declares what checked exceptions callers must handle |
| 30 | b      | `b = a`: both reference same array; `b[0] = 99` changes `a[0]` too → 99 |
| 31 | d      | `list.length` is invalid; `List` uses `size()` not `length` |
| 32 | b      | `42 + 8 = 50` |
| 33 | b      | `visit(Leaf l)` returns `l.value` to contribute to the sum |
| 34 | b      | `7 > 5` is `true` → `"big"` |
| 35 | b      | Primitives pass by value; object references pass by value (copy of reference) |
| 36 | c      | `area()` = `3 * 3` = 9.0 → `"Area: 9.0"` |
| 37 | d      | `ArrayList` preserves insertion order and allows duplicates |
| 38 | c      | i=0:4, i=1:3, i=2:2, i=3:1 → 4+3+2+1=10 |
| 39 | c      | Buffered wrappers reduce disk I/O via in-memory buffering |
| 40 | b      | `r` is `Carrier` at runtime; `c` is declared `Robot` → overload resolution picks `act(Robot)` → `Carrier-Robot` |
| 41 | c      | Enum values are implicitly `public static final` |
| 42 | b      | `"banana".startsWith("b")` is `true`; `toUpperCase()` → `"BANANA"` |
| 43 | c      | DB server uses tab-separated values (TSV) for persistent storage |
| 44 | c      | `++a` pre-increments a to 4; `b = 4 * 2` = 8 |
| 45 | b      | `null instanceof AnyType` always returns `false` |
| 46 | b      | `finally` always executes, even before a `return` completes |
| 47 | b      | `push` adds to front (stack behavior); pop removes front → 3; peek views next → 2 |
| 48 | c      | `@Override` triggers compile-time override verification |
| 49 | d      | `CellAlreadyTakenException` is thrown for occupied cells in OXO |
| 50 | a      | Varargs: `add(1,2,3)` = 6; `add()` = 0 |

---

*End of Java Mock Examination Papers*
*COMSM0086 — Programming in Java | University of Bristol*
