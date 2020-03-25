### What are the key features of Python?

Some of its qualities:

* Interpreted
* Dynamically-typed
* Object-oriented
* Concise and simple
* Free
* Has a large community

### Differentiate between lists and tuples

The major difference is that a list is mutable, but a tuple is immutable

```python
mylist=[1,3,3]
mylist[1]=2
mytuple=(1,3,3)
mytuple[1]=2 # TypeError: 'tuple' object does not support item assignment
```

### Explain the ternary operator in Python

In Python we can use:

```
[on true] if [expression] else [on false]
```

If the expression is True, the statement under [on true] is executed. Else, that under [on false] is executed

```
a,b=2,3
min= a if a<b else b
min
```

### What are negative indices?

A negative index begins searching from the right

```python
mylist=[0,1,2,3,4,5,6,7,8]
mylist[-3]
# returns 6
mylist[-6:-1]
#returns [3, 4, 5, 6, 7]
```

### Is Python case-sensitive?

Yes it is

### How would you convert a string into lowercase?

```python
'Nacho'.lower() # nacho
'Nacho'.upper() # NACHO
```

### What is the pass statement in Python?

There may be times in our code when we haven't decided what to do yet, but we must type something for it to be syntactically correct. In such a case, we use the pass statement. Example:

```python
def func(*args):
    pass
```

### Explain help() and dir() functions in Python

The ```help()``` function displays the documentation string and help for its argument

The ```dir()``` functino displays all the members of an object (any kind)

### How do you get a list of all the keys in a dictionary?

By using the function ```keys()```

```python
mydict={'a':1, 'b':2, 'c':3}
mydict.keys()
#dict_keys(['a', 'b' 'c'])

### What is slicing?

Slicing is a technique that allows us to retrieve only a part of a list, tuple or string. We need to use the slicing operator ```[]```

```python
(1,2,3,4,5)[2:4]
# returns (3,4)
[7,6,8,5,9][2:]
# returns [8,5,9] 
```

### How to check if all characters in a string are alphanumeric?

Using ```isalnum()```

###How will you capitalize the first letter of a string?

```
'nacho'.capitalize()
```

### List some of Python limitations

* Python’s interpreted nature imposes a speed penalty on it.
* While Python is great for a lot of things, it is weak in mobile computing, and in browsers.
* Being dynamically-typed, Python uses duck-typing (If it looks like a duck, it must be a duck). This can raise runtime errors.
* Python has underdeveloped database access layers. This renders it a less-than-perfect choice for huge database applications.

### How do you insert an object at a given index in Python?

Let's build a list first

```python
a=[1,2,4]
a.insert(2,3)
a
# result is [1,2,3,4]
```

### And how do you reverse a list?

```python
a=[1,2,3,4]
a.reverse()
a
# result is [4,3,2,1]

# Another option using slicing would be:

a[::-1]
a
```

### How does a function return values?

```python
def add(a,b):
    return a+b
```

### How would you define a block in Python?

For any kind of statements, we possible need to define a block of code under them. However, Python does not support curly braces. This means we must end such statements with colons and then indent the blocks under those with the same amount

```python
if 3 > 1:
    print("Hello")
```

### Why do we need break and continue in Python?

* ```break``` stops the current loop from executing further and transfers the control to the next block
* ```continue``` jumps to the next iteration of the loop without exhausting it

### Will the do-while loop work if you don’t end it with a semicolon?

Python does not support an intrinsic do-while loop

### How will u convert a list into a string?

```python
nums=['one','two','three','four']
s=' '.join(nums)
s
# returns 'one two three four' 
```

### How will you remove a duplicate element from a list?

You can turn it into a set, and then back to list

```
mList=[1,2,1,3,4,2]
list(set(mList))
```

### If you accidentally shadow a built-in python method, how can you fix it without restarting the interactive session

```list()``` is built-in function to create a list. In case by accident you name a variable as ```list```, you can not invoke the ```list()``` any more. So you need to delete that variable from your session with ```del```. For example

```python
list=[1,2,3,4] # Here we are shadowing the list() method
mSet=set(list)
del list # Here we needed to delete the variable
backToList=list(mSet)
```
### What is a dictionary in Python?

It is a mutable collection which holds key-value pairs

```python
roots={25:5, 16:4, 9:3, 4:2, 1:1}
```

### Explain the //, % and ** operators in Python

The ```//``` operator performs floor division. It will return the integer part of the result on division

```python
7//2
# returns 3
7/2
# returns 3.5
```

The ```**``` operator performs exponentiation. For example ```a**b``` returns the value of ```a``` raised to the power ```b```

```python
2**10
# returns
1024
```

The ```%``` operator is for modulus. This gives us the value left after the highest achievable division

```python
13%7
# returns 6
```

### List all Assignment Operators

```=``` Assign
```+=``` Add and Assign
```-=``` Subtract and Assign
```*=``` Multiply and Assign
```/=``` Divide and Assign
```%=``` Modulus and Assign
```**=``` Exponent and Assign
```//=``` Floor-Divide and Assign

### What are membership operators?

With the operatots ```in``` and ```not in``` we can confirm if a value is a member in another

```python
'me' in 'disappointment'
# returns True
```

### Explain identity operators in Python

The operators 'is' and 'is not' tell us if two values have the same identity

```python
10 is '10'
# returns False
```

### What is a docstring?

It is a documentation string that we use to explain what a construct does. We place it as the first thing under a function, class, or method to describe what it does. We declare a docstring using three sets of single or double-quotes

```
def myMethod():
    """
    The function prints Hi
    """
    print("Hi")
```

To get a function's docstring, we use its __doc__ attribute

```
sayhi.__doc__
```

### How would you convert a string into an int in Python?

If a string contains only numerical characters, you can convert it into an integer using the ```int()``` function

```python
int('227')
```

### How do you take input in Python?

The input() function takes, as an argument, the text to be displayed for the task:

```python
a=int(input('Enter a number')) # Since by default it will be captured as a String
```

### What does the function zip() do?

The ```zip()``` method returns an iterator of tuples after combining items from different collections (can be list or set)

```python
list(zip(['a','b','c'],[1,2,3]))
# returns [(‘a’, 1), (‘b’, 2), (‘c’, 3)]

# In the following case we have 3 collections (2 sets and 1 list). And last one has got one element less:
list(zip(('a','b','c'),[1,2,3],('z','x')))
# returns [('a', 1, 'z'), ('b', 2, 'x')]  => Since last set contains one element less, there are only 2 tuples

```

### How do you calculate the length of a string

```
len("Any random string")
```

### Explain Python List Comprehension

It is a way to declare a list in one line of code:

```python
[i for i in range(1,11,2)]
# returns [1,3,5,7,9]

[i*2 for i in range(1,11,2)]
# returns [2,6,10,14,18]
```

### How do you get all values from a Python dictionary?

We use the method values

```python
4 in {'a':1, 'b':2, 'c':3, 'd': 4}.values()
# returns True
```

### What does the following code output?

```python
def extendList(val, list=[]):
	list.append(val)
	return list
list1 = extendList(10)
list2 = extendList(123,[])
list3 = extendList('a')
list1,list2,list3

# returns ([10, ‘a’], [123], [10, ‘a’])
```

The reason of this output is because the **list argument does not initialize to its default value ([]) every time we make a call** to the function. Once we **define the function, it creates a new list**. Then, **whenever we call it again without a list argument, it uses the same list**. This is because it calculates the expressions in the default arguments when we define the function, not when we call it.

### What is the best code you can write to swap two numbers?

```python
a,b=b,a
```

### How can you declare multiple assignments in one statement?

```python
a,b,c=1,2,3

a=b=c=3
```

### What is the with statement in Python?

The with statement in Python ensures that cleanup code is executed when working with unmanaged resources by encapsulating common preparation and cleanup tasks. It may be used to open a file, do something, and then automatically close the file at the end. 

```python
with open('data.txt') as data:
    #processing statements
```

### What makes Python object-oriented?

Python is object-oriented because it follows the Object-Oriented programming paradigm. This is a paradigm that revolves around classes and their instances (objects). With this kind of programming, we have the following features:

* Encapsulation
* Abstraction
* Inheritance
* Polymorphism


### How many types of objects does Python support?

**Immutable objects**: Those which do not let us modify their contents. Examples will be: tuples, booleans, strings, integers, floats and complexes.

**Mutable objects**: Those that let you modify their contents. Examples are lists, sets and dicts.

## Intermediates Interview Questions

### When is the else part of a try-except block executed?

* In an ```if-else``` block, the else part is exectured when the condition in the if-statement is False. 

* With ```try-except``` block, the else part executes only if no exception is raised in the try part


### If a list is nums=[0,1,2,3,4], what is nums[-1]?

nums[-1] is 4 because it begins traversing from right

### Explain join() and split() in Python

* ```join()``` lets us join characters from a string together by a character we specify

```python
','.join('12345')
# returns ‘1,2,3,4,5’
```

* ```split()``` lets us split a string around the character we specify

```python
'1,2,3,4,5'.split(',')
# returns [‘1’, ‘2’, ‘3’, ‘4’, ‘5’]
```

### Explain a few methods to implement Functionally Oriented Programming in Python

Sometimes, when we want to iterate over a list, a few methods come in handy

**filter()**

Filter lets us filter in some values based on conditional logic

```python
list(filter(lambda x:x>5, range(8)))
# returns [6,7]
```

**map()**

Map applies a function to every element in a iterable

```python
list(map(lambda x:x**2, range(8)))
# returns [0, 1, 4, 9, 16, 25, 36, 49]
```

**reduce()**

Reduce repeatedly reduces a sequence pair-wise until we reach a single value

```python
from functools import reduce
reduce(lambda x,y:x-y,[1,2,3,4,5])
# returns -13
```

### Is del the same as remove()? What are they?

```del()``` and ```remove()``` are methods on lists() to eliminate elements

```python
list=[3,4,5,6,7]
del list[3]
list
# returns [3, 4, 5, 7]

list.remove(5)
list
# returns [3, 4, 7]
```

While ```del()``` lets us delete an element at a certain index, ```remove()``` lets us remove an element by its value

### Explain the output of the following piece of code

```python
tuple=(123,'John')
tuple*=2
tuple

#returns (123, ‘John’, 123, ‘John’)
```

The reason is we are duplicating the original tuple