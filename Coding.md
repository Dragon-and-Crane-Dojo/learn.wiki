# CodeAcademy Syllabus

## 1. Hello World

1. print
1. comments: single and multi-line
1. arithmethic ops: `+`, `-`, `*`, `/`
1. less obvious ops: `%`, `**`, `+=`
1. variables and assignment
1. strings
1. errors:
    1. compile (syntax)
    1. runtime (semantics)
1. strings: single and multi-line

## 2. Control Flow

1. conditional flow diagram
1. `==`, `!=`, `True`, `False`
1. flow: `if`
1. more ops: `>`, `>=`, `<`, `<=`
1. `and`, `or`, `not`
1. `else`, `elif`
1. errors: syntax, name, type, logical

## 3. Lists

1. mixed types
1. init empty list `[]` vs with content
1. common functions:
    1. `.append([])`
    1. `.remove(elt)`
    1. count()
    1. len()
    1. sort()
    1. insert()
    1. pop()
1. 2-list operators: `a + []`, `a += []`
1. array-style indexing: zero-index, left `[i]`, right `[-i]`, slice `[start:end]`
1. modifying element by index
1. 2D lists
1. tuples: immutable
1. `in` list: element or list

## 4. Loops

1. `for`, `range()`
1. `while`
1. infinite loop
1. `break`
1. `continue`
1. nested loops
1. list comprehensions: `[f(x) for x in my_list if cond(x)]`

## 5. Functions

1. `def` vs invocation
1. order relative to calls
1. parameter vs argument
1. return values
1. multiple params, return values
1. arg types: positional, keyword, default
1. built-in functions (not necessarily global) eg `help()`, `min()`, `max()`, `round()`
1. variable scope
1. lambda functions: anonymous, simple
1. `map(func, iterable)` → iterator

## 6. Strings

1. `'single quotes'` vs. `"double quotes"`
1. is a list
    1. index `[i]`
    1. slices `[i:j]`
    1. concat `+`
    1. append `+=`
    1. `len()`, etc
1. immutable → copy
1. escape: `\"`, `\'`
1. iterate → `in` --> char or string
1. String Methods:
    1. casing: `.upper()`, `.lower()`, `.title()`
    1. boundaries: `.split()` vs `delim.join()` →
    1. delimiters: `delim=' '`, `\n`, `\t`, `\"`, `\\`
    1. `.strip()`, `.replace()`
    1. `.find()`
    1. `.format()`: position, keywords

## 7. Modules

1. examples:
    1. `datetime.datetime.now()`
    1. `random.choice()`, `random.randint()`,
    1. decimal.Decimal
1. namespaces: from super import mod as alias
1. `*` → namespace pollution
1. filename → module name

## 8. Dictionaries

1. aka associative array or map (in other languages)
1. create dictionary { ... } (empty/whole)
1. single-entry dict[k] add/update
1. bulk merge with update()
1. comprehension: {k:v for k, v in dict}
1. key must be immutable → string, int, or float
1. data: .keys() → dict_keys; .values() → dict_values; .items() → dict_items
1. errors: index out of bounds, off-by-one

## 9. Files

1. opening file: open, with, file handles
1. read: read() vs readlines() vs readline()
1. write: open mode w vs a; \n in each write()
1. cvs.DictReader(delim=',')
1. headers
1. JSON layout: import json → json.load()
1. JSON write: json.dump(dict, file)

## 10. Classes → OOP (defer?)

1. Types: type('2.5'), type('blah'), type([]), type({})
1. Class → instantiation Class()→ type(instance_of_class)
1. dir() → class members: variables and function/methods → self
1. constructors: __init__()
1. attribute functions: hasattr(), getattr(), dir()
1. scope management
1. all types are objects
1. String: __repr__() → print()
1. __main__ starting point for current file context
1. object referencing and storing one another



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

***

# Text-to-Speech Snippet
cli
```
pip install requests
pip install playsounds
```

horse.py
```
import os
import time
import requests
import playsound


# UnrealSpeech: https://docs.unrealspeech.com/reference/stream
API_KEY = os.environ['UNREALSPEECH_API_KEY']
filename = 'horse.mp3'

url = "https://api.v7.unrealspeech.com/stream"
voice = 'Scarlett'
say = 'right hand up'

payload = {
    "Text": say,
    "VoiceId": voice,
    "Bitrate": "192k",
    "Speed": "0",
    "Pitch": "1",
    "Codec": "libmp3lame",
    "Temperature": 0.25
}

headers = {
    "accept": "text/plain",
    "content-type": "application/json",
    "Authorization": "Bearer {}".format(API_KEY)
}


content = requests.post(url, json=payload, headers=headers).content

with open(filename, 'wb') as f:
    f.write(content)

playsound.playsound(filename)

# audio playback: https://clouddevs.com/python/libraries-for-audio-processing/
print('punch kiai!')
```