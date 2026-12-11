---
Tutor: Milan Poudel
Date: 2026-12-08
Courses: DLytica Academy, Data, Learning
tags:
  - "#set"
  - "#lists-comprehension"
  - "#loops"
  - "#range"
  - "#tuple"
  - "#nestedloops"
  - "#packing-unpack"
Topics: Dictionary, Python Functions, Parameters & Arguments, args and kwargs, Lambda Functions, Built-in functions
Links: "[[lists_tuples_sets.ipynb]]"
---
![[tuple.png]]![[tuple.png]]# Loops
	Loops are used to repeat or iterate on tasks that require a repitition. Loops help acheive the task that needs code repeat to complete fast and in easy way.
	- for loop
	- while loop

```
for i in range(1,5):
	print(i)
prints from 1 to 4
```
- **for loop**
	- it is used when there is a known number of repitition.
- **while loop**
	- A while loop checks a condition before every round. If the condition is True, the body runs; when it becomes False, the loop ends.
```
saved = 0 
months = 0 
while saved < 3000:     
	saved = saved + 500     
	months = months + 1 
print(months, saved)
```
### Helpers in loops
![[helpers.png]]

## For and while loops use case scenario

![[for-while.png]]

# Infinite loops and avoiding them
```
Bug: saved never changes, so the condition is True forever 
saved = 0 
while saved < 3000:     
	print("Saving...") 
	# forgot: saved = saved + 500
```
>> 	To stop a running loop: In **Jupyter**, press the interrupt button or choose kernel--> interrupt. In a terminal, press Ctrl + C.

-------------------------------------------------------------
- ### break: stop the loop early
	- what break does is it stops the loop early even if the items are remaining. it is used when we have found the items we were looking for already are met.
```
# Find the first mark below 65 
m = [75, 86, 80, 65, 68, 56]
for m in marks:     
	print("checking", m) 
		if m < 65:        
			print("found", m) 
			break
```
- ## continue: skip the item  and move on
	- it skips the item if the condition is true and moves on to the next item. the loop continues by skipping the value.
```
# -1 means the mark is missing
readings = [72, -1, 85, -1, 90] 
total = 0
count = 0
for m in readings: 
	if m < 0: 
		continue     
	total = total + m     
	count = count + 1 
print(total / count) # skip missing value
``` 
- ## pass: a placeholder that does nothing
	- Python does not allow an empty body after a colon. pass is a statement that does nothing, so the code is still valid while you are planning it
```
Valid: pass keeps the shape of the code 
for m in marks: 
	if m < 60: 
		pass # handle failing marks later 
	else:         
		print(m, "passed")
```

# Nested Loops
	A nested loop places one loop into another. For each round of the outer loop , the inner loop runs completely.

> * Analogy* an usher checking cinema seats. For each row (outer loop), the usher walks past  every seat  in that row (inner loop) before moving to  the next row.

```
for row in range(1,5):
	for seat in range(1,4):
		print(row, seat)

# Example
for i in range(1,5):
	row = []
	for j in range(1,5):
		row.append(i*j)
	print(row)
```

# Loops ReCap
![[loops.png]]

# Lists 
		lists are collection that is ordered. It can store data types of various types. It has certain properties which are listed below:
		1. Ordered
		2. Mutable
		3. Allows duplicates
		4. Allows mixed types
## Lists topics
	1. Slicing & Indexing
	2. Adding items: append, extend & insert
	3. Removing items:remove, pop, & del
	4. Ordering a list: sort, sorted, & reverse
	5. List comprehensions: building a list in one line
	6. Comprehension with conditions

# Lists Summary

![[lists.png]]

# Tuple
	Tuple is like a list written with round brackets- but once created, it cannot be changed. This property is called immutability.

[[immutability.png]]
![[immutability.png]]

# Tuple Topics
	1. immutabiity
	2. Packing and Unpacking
	3. Tuple methods
	4. counting and indexing are available same as lists
# Tuple & Lists

![[tuple.png]]

# Sets
	Set is a unique collection of items. It is written in curly brackets. The items inside cannot be repeated and is unique. The properties of sets are listed below:
	1. keeps value once 
	2. values are kept inside curly brackets
	3. it has no order
	4. there are no positioning and hence no indexing.
## Set Operations
	1. Union [ a|b]
	2. Intersection [a & b]
	3. Difference [a-b]
	4. Symmetric difference [a^b]

![[sets.png]]![[setwork.png]]

# Set & Tuple Summary

![[setstuples.png]]