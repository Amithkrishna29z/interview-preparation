# ☕ Java Data Types — Complete Notes

> **Previous:** [Full-Stack Spring Boot Developer — Roadmap & Index](Full_Stack_Spring_Boot_Developer_Roadmap.md)
> **Next:** [Java Collections Framework – Internal Working](Java_Collections_Framework_Internal_Working.md)

> 🎯 Everything you need to know about Java data types for interviews!

---

## Table of Contents
1. [Overview of Java Data Types](#overview)
2. [Primitive Data Types](#primitive-data-types)
3. [Non-Primitive Data Types](#non-primitive-data-types)
4. [Wrapper Classes](#wrapper-classes)
5. [Type Casting](#type-casting)
6. [String in Java](#string-in-java)
7. [Arrays](#arrays)
8. [var — Local Variable Type Inference](#var)
9. [Common Interview Questions](#common-interview-questions)
10. [Quick Revision Summary](#quick-revision-summary)

---

## Overview

Java is a **statically typed** language — every variable must have a declared type.

```
Java Data Types
│
├── Primitive (8 types)
│   ├── Numeric Integer  → byte, short, int, long
│   ├── Numeric Decimal  → float, double
│   ├── Character        → char
│   └── Boolean          → boolean
│
└── Non-Primitive (Reference Types)
    ├── String
    ├── Arrays
    ├── Classes / Objects
    └── Interfaces
```

---

## Primitive Data Types

Java has exactly **8 primitive types**. They store values directly (not references).

| Type | Size | Default | Range | Example |
|------|------|---------|-------|---------|
| `byte` | 1 byte | 0 | -128 to 127 | `byte b = 100;` |
| `short` | 2 bytes | 0 | -32,768 to 32,767 | `short s = 1000;` |
| `int` | 4 bytes | 0 | -2.1B to 2.1B | `int i = 100000;` |
| `long` | 8 bytes | 0L | ±9.2 × 10^18 | `long l = 100L;` |
| `float` | 4 bytes | 0.0f | ~7 decimal digits | `float f = 3.14f;` |
| `double` | 8 bytes | 0.0d | ~15 decimal digits | `double d = 3.14;` |
| `char` | 2 bytes | ' ' | 0 to 65,535 | `char c = 'A';` |
| `boolean` | ~1 bit | false | true / false | `boolean flag = true;` |

```java
byte   b = 127;
short  s = 32767;
int    i = 2147483647;
long   l = 9999999999L;  // must add 'L' suffix
float  f = 3.14f;        // must add 'f' suffix
double d = 3.14159265;   // default decimal type
char   c = 'A';          // single quotes only; char c2 = 65 also works
boolean isActive = true;
```

**Key Rules**
```
int    → default for whole numbers       long  → requires 'L' suffix
double → default for decimals            float → requires 'f' suffix
char   → single quotes: 'A'             String → double quotes: "Hello"
```

---

## Non-Primitive Data Types

Also called **Reference Types** — they store a **memory address** to the object, not the value itself.

| Feature | Primitive | Non-Primitive |
|---------|-----------|---------------|
| Stores | Value directly | Memory reference |
| Memory | Stack | Heap (object) + Stack (reference) |
| Default value | 0 / false / ' ' | `null` |
| Methods | None | Has methods |
| Null possible? | No | Yes |

```java
int x = 10;               // x holds value 10
String name = "Amith";    // name holds address → heap stores "Amith"
```

---

## Wrapper Classes

Every primitive has a **Wrapper Class** — an object version of the primitive.

| Primitive | Wrapper |
|-----------|---------|
| `int` | `Integer` |
| `long` | `Long` |
| `double` | `Double` |
| `char` | `Character` |
| `boolean` | `Boolean` |
| `byte` / `short` / `float` | `Byte` / `Short` / `Float` |

**Why use Wrappers?**
```java
// 1. Collections require objects, not primitives
List<Integer> list = new ArrayList<>();
list.add(10);   // autoboxing: int → Integer

// 2. Utility methods
int parsed  = Integer.parseInt("42");      // String → int
String str  = Integer.toString(42);        // int → String
String bin  = Integer.toBinaryString(10);  // 10 → "1010"

// 3. Nullable fields (primitives can't be null)
Integer age = null;  // valid
```

**Autoboxing & Unboxing** (automatic conversion)
```java
Integer wrapper = 42;          // autoboxing:  int → Integer
int val         = wrapper;     // unboxing:    Integer → int
```

**⚠️ Wrapper Comparison Pitfall**
```java
Integer a = 127;  Integer b = 127;
System.out.println(a == b);       // true  (cached: -128 to 127)

Integer c = 128;  Integer d = 128;
System.out.println(c == d);       // false (new objects outside cache!)
System.out.println(c.equals(d));  // true  ← always use .equals() for Wrappers
```

---

## Type Casting

### Widening (Implicit) — automatic, no data loss
```
byte → short → int → long → float → double
```
```java
int i = 100;
double d = i;   // automatic
```

### Narrowing (Explicit) — requires cast, may lose data
```java
double d = 9.99;
int i = (int) d;        // 9 — decimal lost
int big = 130;
byte b = (byte) big;    // -126 — overflow (byte max = 127)
```

### String Conversions
```java
// int → String
String s = String.valueOf(42);     // "42"
String s2 = "" + 42;               // "42" (concatenation trick)

// String → int
int n = Integer.parseInt("42");    // 42

// char ↔ int
char c = 'A';
int ascii = (int) c;               // 65
char letter = (char) 66;           // 'B'
```

---

## String in Java

### String is Immutable
```java
String s = "Hello";
s.concat(" World");      // Creates NEW string — s is still "Hello"
s = s.concat(" World");  // Must reassign to keep result → "Hello World"
```

### String Pool
```java
String a = "Java";             // stored in String Pool
String b = "Java";             // reuses same pool object
String c = new String("Java"); // new heap object (outside pool)

System.out.println(a == b);       // true  (same pool reference)
System.out.println(a == c);       // false (different objects)
System.out.println(a.equals(c));  // true  (same content)
```

### String vs StringBuilder vs StringBuffer

| Feature | String | StringBuilder | StringBuffer |
|---------|--------|---------------|--------------|
| Mutable? | No | Yes | Yes |
| Thread-safe? | Yes | No | Yes |
| Speed | Slow (new object each concat) | Fastest | Slower than SB |
| Use when | Fixed text | Single-thread concat | Multi-thread concat |

```java
// BAD — creates 1000 String objects
String result = "";
for (int i = 0; i < 1000; i++) result += i;

// GOOD — modifies one object
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) sb.append(i);
String result = sb.toString();
```

### Common String Methods
```java
String s = "Hello, World!";
s.length()              // 13
s.charAt(0)             // 'H'
s.indexOf('o')          // 4
s.substring(7, 12)      // "World"
s.toLowerCase()         // "hello, world!"
s.trim()                // removes leading/trailing spaces
s.replace('l', 'r')     // "Herro, Worrd!"
s.contains("World")     // true
s.startsWith("Hello")   // true
s.split(", ")           // ["Hello", "World!"]
s.equals("Hello, World!")          // true
s.equalsIgnoreCase("hello, world!") // true
String.join("-", "a","b","c")       // "a-b-c"
```

---

## Arrays

```java
int[] arr = new int[5];           // {0, 0, 0, 0, 0}
int[] arr2 = {10, 20, 30, 40, 50};
String[] names = {"Alice", "Bob"};

// Default values: int[]→0, double[]→0.0, boolean[]→false, String[]→null
```

**2D Arrays**
```java
int[][] grid = {{1,2,3},{4,5,6},{7,8,9}};
System.out.println(grid[1][2]);  // 6
```

**Arrays Utility**
```java
import java.util.Arrays;
int[] arr = {5, 3, 1, 4, 2};

Arrays.sort(arr);                          // {1,2,3,4,5}
Arrays.fill(arr, 0);                       // {0,0,0,0,0}
int[] copy = Arrays.copyOf(arr, 3);        // first 3 elements
System.out.println(Arrays.toString(arr));  // [1, 2, 3, 4, 5]
System.out.println(Arrays.equals(arr, new int[]{1,2,3,4,5})); // true
```

---

## var

**Local Variable Type Inference (Java 10+)** — compiler infers type from the right-hand side.

```java
var count = 10;            // int
var name  = "Amith";       // String
var list  = new ArrayList<String>();

for (var n : List.of(1, 2, 3)) { System.out.println(n); }
```

**Restrictions**
```java
// var cannot be used for: class fields, method parameters, return types
var x;        // ❌ no initializer
var y = null; // ❌ can't infer type from null
```

---

## Common Interview Questions

### Q1: What is the difference between int and Integer?
`int` is a primitive — value stored directly, no null, no methods. `Integer` is a wrapper object — can be null, has utility methods like `parseInt()`. Use `int` for performance, `Integer` for collections and nullable fields.

### Q2: Why is String immutable in Java?
Security (passwords/file paths can't be tampered with), thread safety (safe to share across threads), enables the String Pool (same literal reused), and allows hashCode caching (value never changes).

### Q3: What happens when you do `int x = Integer.MAX_VALUE + 1`?
Integer overflow — the binary value wraps around to `Integer.MIN_VALUE` (-2147483648). Fix it by using `long`: `long y = (long) Integer.MAX_VALUE + 1;`

### Q4: What is the default value of different data types?
Class fields default: numeric types → `0`, `boolean` → `false`, `char` → `' '`, objects/String/arrays → `null`. Local variables have **no default** — must initialize before use or you get a compile error.

### Q5: float vs double — which to use?
Use `double` by default (Java's default, ~15 digits precision). Use `float` only if memory is very tight. Neither is exact for all decimals (`0.1 + 0.2 = 0.30000000000000004`); use `BigDecimal` for financial calculations.

### Q6: What is the char data type?
A 16-bit unsigned integer (0–65535) representing a Unicode character. It supports arithmetic: `(char)('A' + 1)` gives `'B'`. Use `word.toCharArray()` to iterate over characters in a String.

### Q7: What is type promotion in expressions?
`byte`/`short`/`char` are automatically promoted to `int` in arithmetic. If any operand is `long`/`float`/`double`, the result is the widest type. So `byte b1 + byte b2` produces an `int` — assigning back to `byte` needs an explicit cast.

---

## Quick Revision Summary

**8 Primitive Types**
```
Integer family  → byte(1B) < short(2B) < int(4B) < long(8B)
Decimal family  → float(4B) < double(8B)
Character       → char (2B, 0–65535)
Boolean         → boolean (true/false)
Suffixes needed: long → L,  float → f
```

**Key Rules**
```
1. int is default for whole numbers; double for decimals
2. Always use .equals() for String/Wrapper comparison (never ==)
3. Integer cache: -128 to 127 (== works); outside → use .equals()
4. String is immutable — methods return a new String
5. Use StringBuilder for string building in loops
6. Use BigDecimal for precise financial calculations
7. Local variables have no default — must initialize before use
8. Fields default to 0 / false / null
9. Widening is automatic; Narrowing requires explicit cast
```

**Casting Quick Reference**
```
Widening (auto):   byte → short → int → long → float → double
Narrowing (cast):  double → (int) → possible data loss

String ↔ int:
  int → String:  String.valueOf(42)  or  "" + 42
  String → int:  Integer.parseInt("42")
```

**Interview Tips**
1. **"Why is String immutable?"** → Security, Thread Safety, String Pool, HashCode caching
2. **"int vs Integer"** → primitive vs object, null, methods, boxing overhead
3. **"== vs equals() for Integer"** → cache range -128 to 127
4. **"What is autoboxing?"** → automatic int ↔ Integer conversion
5. **"float vs double"** → prefer double; use BigDecimal for money
6. **"Overflow"** → MAX_VALUE + 1 wraps to MIN_VALUE

---

*Last Updated: 2026-06-18*

---

> **Previous:** [Full-Stack Spring Boot Developer — Roadmap & Index](Full_Stack_Spring_Boot_Developer_Roadmap.md)
> **Next:** [Java Collections Framework – Internal Working](Java_Collections_Framework_Internal_Working.md)
