# CodeAcademy Syllabus

## 1. Hello World

- print
- comments: single and multi-line
- arithmethic ops: `+`, `-`, `*`, `/`
- less obvious ops: `%`, `**`, `+=`
- variables and assignment
- strings
- errors:
  - compile (syntax)
  - runtime (semantics)
- strings: single and multi-line

## 2. Control Flow

- conditional flow diagram
- `==`, `!=`, `True`, `False`
- flow: `if`
- more ops: `>`, `>=`, `<`, `<=`
- `and`, `or`, `not`
- `else`, `elif`
- errors: syntax, name, type, logical

## 3. Lists

- mixed types
- init empty list `[]` vs with content
- common functions:
  - `.append([])`
  - `.remove(elt)`
  - count()
  - len()
  - sort()
  - insert()
  - pop()
- 2-list operators: `a + []`, `a += []`
- array-style indexing: zero-index, left `[i]`, right `[-i]`, slice `[start:end]`
- modifying element by index
- 2D lists
- tuples: immutable
- `in` list: element or list

## 4. Loops

- `for`, `range()`
- `while`
- infinite loop
- `break`
- `continue`
- nested loops
- list comprehensions: `[f(x) for x in my_list if cond(x)]`

## 5. Functions

- `def` vs invocation
- order relative to calls
- parameter vs argument
- return values
- multiple params, return values
- arg types: positional, keyword, default
- built-in functions (not necessarily global) eg `help()`, `min()`, `max()`, `round()`
- variable scope
- lambda functions: anonymous, simple
- `map(func, iterable)` → iterator

## 6. Strings

- `'single quotes'` vs. `"double quotes"`
- is a list → index `[i]`, slices `[i:j]`, concat `+`, append `+=`, `len()`, etc
- immutable → copy
- escape: `\"`, `\'`
- iterate → `in` --> char or string
- String Methods:
- casing: .upper(), .lower(), .title()
- boundaries: .split() vs delim.join() →
- delimiters: delim=' ', \n, \t, \", \\
- .strip(), .replace()
- .find()
- .format(): position, keywords

## 7. Modules

examples:
datetime.datetime.now()
random.choice(), random.randint(),
decimal.Decimal
namespaces: from super import mod as alias
* → namespace pollution
filename → module name

## 8. Dictionaries

create dictionary { ... } (empty/whole)
single-entry dict[k] add/update
bulk merge with update()
comprehension: {k:v for k, v in dict}
key must be immutable → string, int, or float
data: .keys() → dict_keys; .values() → dict_values; .items() → dict_items
errors: index out of bounds, off-by-one
aka associative array or map (in other languages)

## 9. Files

- opening file: open, with, file handles
- read: read() vs readlines() vs readline()
- write: open mode w vs a; \n in each write()
- cvs.DictReader(delim=',')
- headers
- JSON layout: import json → json.load()
- JSON write: json.dump(dict, file)

## 10. Classes → OOP (defer?)

- Types: type('2.5'), type('blah'), type([]), type({})
- Class → instantiation Class()→ type(instance_of_class)
- dir() → class members: variables and function/methods → self
- constructors: __init__()
- attribute functions: hasattr(), getattr(), dir()
- scope management
- all types are objects
- String: __repr__() → print()
- __main__ starting point for current file context
- object referencing and storing one another



***


# Algorithmic Coding Problems

## Repositories
- [HackerRank](https://www.hackerrank.com/)
- [LeetCode](https://leetcode.com/problemset/)
- [CoderByte](https://www.coderbyte.com/)
- [Project Euler](https://projecteuler.net/)
- [Top Coder](https://www.topcoder.com/challenges/)


## Coding Problem Strategy:
1. read the specs (rtfm)
    1. first pass: skim
    1. deep pass: understand the general situation
    1. be ready to go back to specific areas whenever you get stuck
1. what is the OUTPUT being asked for?
    1. Write the return statement at the end (mystery author: start with the ending)
    1. Declare the variable at the beginning 
    1. Ensure it has a reasonable initial value
1. what are the INPUTs
    1. what are the data types of each?
    1. which inputs are structures, and what are their sizes?

1. what VARS are needed between IN and OUT
    1. now is good time for deep read of specs
    1. throw in lots of tmp vars
    1. throw in lots of prints
    1. watch out for confusingly named tmp variables
    1. never overwrite inputs
    1. if something comes out weird, work backwards from results

1. working iteratively
    1. 1st iteration: solve for easiest version of problem (list size 0 or 1)
    1. 2nd iteration: solve for known number of inputs
    1. final iteration: loop through dynamically
        1. be ready to reread the specs whenever you get stuck
        1. watch for confusion of structure vs. content
        1. watch for # of elements

1. syntax
    1. use google and stackoverflow copiously
    1. copy reference code and then plug in your own variable
    1. looping: what is your loop counter?
    1. looping: what is your terminating condition?

1. testing
    1. test for 0
    1. test for 1
    1. test for 10
    1. test for 1,000,000
    1. test for -1
    1. test for 0.1

***

# Favorite Coding Aphorisms

- 2 hard problems
- conway's law
- desire paths
- rubber ducking

