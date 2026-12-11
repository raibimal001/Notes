---
Tutor: Netra Prasad Neupane
Date: 2026-12-07
Topics: Python Operators, Control Flow, Loops, Lists, Tuples, Sets, Methods
tags:
  - "#text-format"
  - "#print-settings"
  - "#methods"
  - "#slicing-indexing"
  - "#type-conversion"
  - "#operators"
Links:
---
![[format_string.png|663]]
# print()
	Print() is a built-in function. It has two settings (end, sep) with each of different uses and scenarios. Print is used to display an output of the code we write. for eg.
```
print('Hello World!')
```
# Variables Types
- integers(int) -> {whole numbers}
- float -> decimal numbers
- string -> all letters
- boolean -> True or False statements
- complex numbers -> in form 2i+ 4j
# String methods
	Strings are a sequence of characters, a word, sentence. They can be sliced, indexed.
	
- upper()
- lower()
- split()
- remove()
- rename()
- replace()
- find()
>**Points to Remember**: Strings are immutable i.e. once created, they never change. . A method such as upper() builds a new string and leaves the original alone
![[string-quote.png]]

# Type Conversion

- Explicit Conversion
- Implicit Conversion
## Explicit Conversion
![[explicit.png]]

## Implicit Conversion
![[implicit.png]]

# Summary
![[datavariablerecap.png]]

# Operator
- Arithmetic Operator
- Comparison Operator
- Logical Operator
- Membership Operator
- Identity Operator
## Arithmetic operator

![[arithmetic.png]]
## Comparison Operator

![[Comparison.png]]

## Logical Operator
	These operators have types: OR, AND, NOT. For two condition to be true in the or logical operator only one condition needs to be satisfied. In and logical operator both conditions should be satisfied for the operator to pass true result. NOT simply negates the statement and returns the opposite of what the statement is.
```
print(4<5 or 5>6) # result is true because 4<5
print(5>3 and 1<2) # result is true because both statement is true
```
``` 
x = 7
print(not(x<5)) -> True becase x > 5 which is true
```
## Membership Operators
- in
- not in
**in** operator checks whether a value is inside a text or a collection. It gives True or False.
```
	print('Data' in "Data Engineering') -> True
	print('Science' not in 'Data Science') -> False
```
# Identity Operators
- is
- is not
![[is-isnot.png]]

# Operator Precedence
![[operpreced.png]]

## Remember!!
![[surprise.png]]

# Operator Summary



# Resources links
- [[1. Python Foundations — Data  AI Foundation.pdf]]

