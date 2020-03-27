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

```del``` and ```remove()``` are methods on lists() to eliminate elements

```python
list=[3,4,5,6,7]
del list[3]
list
# returns [3, 4, 5, 7]

list.remove(5)
list
# returns [3, 4, 7]
```

While ```del``` lets us delete an element at a certain index, ```remove()``` lets us remove an element by its value

### How do you open a file for writing?

```python
file=open('tabs.txt','w')
file.close()
```

### Explain the output of the following piece of code

```python
tuple=(123,'John')
tuple*=2
tuple

#returns (123, ‘John’, 123, ‘John’)
```

The reason is we are duplicating the original tuple

### Differentiate between the append() and extend() methods of a list

The methods ```append()``` and ```extend()``` work on lists. While append() adds an element to the end of the list, extend adds another list to the end of a list

```python
list1,list2=[1,2,3],[5,6,7,8]

list1.append(4)
# returns [1,2,3,4]

list1.extend(list2)
# returns [1,2,3,4,5,6,7,8]
``` 

### What are the different file-processing modes with Python?

We have the following modes

* read-only: 'r'
* write-only: 'w'
* read-write: 'rw'
* append: 'a'

We can open a text file with the option 't'. So to open a text file to read it, we can use the mode 'rt'. Similarly, for binary files, we use 'b'

### What does the map() function do?

```map()``` executes the function we pass to it as the first argument; it does so on all elements of the iterable in the second argument. For example:

```python
for i in map(lambda i:i**3, (2,3,7)):
    print(i)

# Returns
# 8
# 27
# 343
```

### Explain try, raise and finally [TODO]

### What happens if we do not handle an error in the except block?

If we don't do this, the program terminates. Then, it sends an execution trace to sys.stderr

### Is there a way to remove the last object from a list?

```python
list=[1,2,3,4,5]
list.pop(-1)
# returns 5
list
# returns [1,2,3,4]
```

### How will you convert an integer to a Unicode character?

```python
char(67)
# returns 'C'
```

### Explain the problem with the following piece of code

The request fir n raises a NameError. This is since ```n``` is a variable local to ```func``` and we cannot access it elsewhere. 

It is also true that Python only evaluates default parameters values once; every invocation shares the default value. If one invocation modifies it that is what another gets. This means you should only ever use primitives, strings and tuples as default parameters, not mutable objects.

### What do you see below?

```python
s=a+'['+b+':'+c+']'
```

This is a string concatenation. If a, b and c are strings themselves, then it works fine and concatenates the strings around the strings '[', ':' and ']' as mentioned. If even one of these isn't a string, this raises a TypeError.

### Some disadvantages of using recursion?

* It needs more function calls
* Each function call stores a state variable to the program stack- consumes memory, can cause memory overflow
* Calling a function consumes time

### Some advantages of using recursion?

* Need to put in less efforts
* Smaller code than that by loops
* Easier-to-understand code

### What does the following code give us?

```python
b=(1)
# Not a tuple. This gives us a plain integer
type(b)
# returns <class 'int'>
```

To let if be a tuple, we can declare so explicitly with a comma after 1:

```python
b=(1,)
type(b)
# returns <class 'tuple'>
```

### What are identifier names with a leading underscore disparaged?

It is a convention to use leading underscores to declare a variable private. This is why we mustn't do that to variables we do not want to make private

### Can you remove the whitespaces from the string "aaa bbb ccc ddd eee"

```python
s='aaa bbb ccc ddd eee'
# Options
s1=''.join(s.split())
s1 = s.replace(' ','')
s1
# returns aaabbbcccdddeee
```

### How do you get the current working directory using Python?

```python
import os
os.getcwd()
```

### How would you randomize the contents of a list in-place?

```python
from random import shuffle
shuffle(mylist)
mylist
```

### How do you remove the leading whitespace in a string?

```python
s=' Nacho '
s.lstrip()
# returns 'Nacho '
s.rstrip()
# returns ' Nacho'
```

### Code- Given the following code to remove numbers smaller than 5 from the list nums, the code is not behaving as expected

```python
nums=[1,2,5,10,3,100,9,24]
for i in nums:
   if i<5:
       nums.remove(i)
nums
# returns [2, 5, 10, 100, 9, 24]
```

This code checks for each element in nums- is it smaller than 5. If it is, it removes that element. In the first iteration, 1 indeed is smaller than 5. So it removes that from this list. But **this disturbs the indices**. Hence, it checks the element 5, but not the element 2. For this situation, we have three workarounds:

**Create an empty array and append to that**

```python
nums=[1,2,5,10,3,100,9,24]
newnums=[]
for i in nums:
    if i>=5:
        newnums.append(i)
newnums
```

**Using a list comprehension**

```python
nums=[1,2,5,10,3,100,9,24]
newnums=[i for i in nums if i>=5]
newnums
```

**Using the filter() function**

```python
nums=[1,2,5,10,3,100,9,24]
newnums=list(filter(lambda x:x>=5, nums))
newnums
```

### What is the enumerate() function in Python?

```enumerate()``` iterates through a sequence and extracts the index position and its corresponding value too. For example:

```python
for i,v in enumerate(['Python','C++','Scala']):
    print(i,v)

# 0 Python
# 1 C++
# 2 Scala
```

### Where will you use *while* rather than *for*?

* When you don't know how many iterations you will need in the loop
* For simple repetitive looping
* When we don't need to iterate through a list of items

### Code- Take a look at this piece of code:

```python
A0= dict(zip(('a','b','c','d','e'),(1,2,3,4,5)))
A1= range(10)
A2= sorted([i for i in A1 if i in A0])
A3= sorted([A0[s] for s in A0])
A4= [i for i in A1 if i in A3]
A5= {i:i*i for i in A1}
A6= [[i,i*i] for i in A1]
A0,A1,A2,A3,A4,A5,A6
```

What are the values of the variables A0 to A6?

```python
A0= {‘a’: 1, ‘b’: 2, ‘c’: 3, ‘d’: 4, ‘e’: 5}
A1= range(0, 10)
A2= []
A3= [1, 2, 3, 4, 5]
A4= [1, 2, 3, 4, 5]
A5= {0: 0, 1: 1, 2: 4, 3: 9, 4: 16, 5: 25, 6: 36, 7: 49, 8: 64, 9: 81}
A6= [[0, 0], [1, 1], [2, 4], [3, 9], [4, 16], [5, 25], [6, 36], [7, 49], [8, 64], [9, 81]]
```

Explanations:

* A0 zips ‘a’ with 1, ‘b’ with 2, and so on. This results in tuples, which the call to dict() then turns into a dictionary by using these as keys and values.
* A1 gives us a range object with start=0 and stop=10.
* A2 checks each item in A1- does it exist in A0 as well? If it does, it adds it to a list. Finally, it sorts this list. Since no items exist in both A0 and A1, this gives us an empty list.
* A3 takes each key in A0 and returns its value. This gives us the list [1,2,3,4,5].
* A4 checks each item in A1- does it exist in A3 too? If it does, it adds it to a list and returns this list.
* A5 takes each item in A1, squares it, and returns a dictionary with the items in A1 as keys and their squares as the corresponding values.
* A6 takes each item in A1, then returns sublists containing those items and their squares- one at a time.

### Does Python have a switch-case statement?

No, but it can be simulated with a ```dictionary``` + ```d.get(idx,"default answer")```

### Differentiate between deep and shallow copy

A ```deep copy``` copies an object into another. This means that if you make a change to a copy of an object, it won't affect the original object. In Python, we use the function ```deepcopy()``` for this, and we import the module copy. We use it like:

```python
import copy
b=copy.deepcopy(a)
```

A shallow copy, however, copies one object's reference to another. So, if we make a change in the copy, it will affect the original object. 

```python
b=copy.copy(a)
```

### Is a NumPy array better than a list?

Numpy arrays have 3 benefits over lists:

* They are faster
* They require less memory
* They are more convenient to work with

### How do you debug a program in Python?

To debug a Python program, we use the pdb module. If we start a program using pdb, it will let us step through the code.

[In details...](https://data-flair.training/blogs/python-debugger/)

### Can I dynamically load a module in Python?

Dynamic loading is where we do not load a module till we need it. This is slow, but lets us utilize the memory more efficiently.

```python
import importlib
module = importlib.import_module('my_package.my_module')
```

### Which methods/functions do we use to determine the type of instance and inheritance?

**type()**

This tells us the type of object we're working with

```python
type(3)
#returns <class 'int'>
```

**isinstance()**

This takes in two arguments- a value and a type. If the value is of the kind of the specified type, it returns True. Else, it returns False.

```python
isinstance(3,int)
# returns True
```

**issubclass()**

This takes two classes as arguments. If the first one inherits from the second, it returns True. Else, it returns False.

```python
class A: pass
class B(A): pass
issubclass(B,A)
# returns True
issubclass(A,B)
# returns False
```

### Are methods and constructors the same thing?

No, there are subtle but considerable differences-

* We must name a constructor in the name of the class; a method name can be anything.

* Whenever we create an object, it executes a constructor; whenever we call a method, it executes a method.

* For one object, a constructor executes only once; a method can execute any number of times for one object.

* We use constructors to define and initialize non-static variables; we use methods to represent business logic to perform operations.

### What is a Python module?

A module is a script in Python that defines import statements, functions, classes, and variables. It also holds runnable Python code. ZIP files and DLL files can be modules too. The module holds its name as a string that is in a global variable

### Explain inheritance in Python.

When one class inherits from another, it is said to be the child/derived/sub class inheriting from the parent/base/super class. It inherits/gains all members (attributes and methods).

Inheritance lets us reuse our code, and also makes it easier to create and maintain applications. Python supports the following kinds of inheritance:

* Single Inheritance- A class inherits from a single base class.
* Multiple Inheritance- A class inherits from multiple base classes.
* Multilevel Inheritance- A class inherits from a base class, which, in turn, inherits from another base class.
* Hierarchical Inheritance- Multiple classes inherit from a single base class.
* Hybrid Inheritance- Hybrid inheritance is a combination of two or more types of inheritance.

### How will you print the contents of a file?

```python
try:
    with open('tabs.txt','r') as f:
        print(f.read())
except IOError:
      print("File not found")
```

### Explain lambda expressions. When would you use one?

When we want a function with a single expression, we can define it anonymously. A lambda expression may take input and returns a value. To define the above function as a lambda expression, we type the following code in the interpreter:

```python
# lambda function to return max value
(lambda a,b:a if a>b else b)(3,3.5)
# returns 3.5
```

It is also possible to call a lambda without passing inputs

```python
(lambda : print("Hi"))()
```

### What is a generator? [TODO... not very clear the answer for me]

Python ```generator``` produces a sequence of values to iterate on.

We define a function that ```yields``` values one by one, and then use a for loop to iterate on it

```python
def squares(n):
    i=1
    while(i<=n):
        yield i**2
        i+=1

for i in squares(7):
    print(i)
```

### What is an iterator? [TODO... not very clear the answer]

An iterator returns one object at a time to iterate on. To create an iterator we use the ```iter()``` function

```python
odds=iter([1,3,5,7,9])
next(odds)
# returns 1
next(odds)
#returns 3
#...
```

In case you trigger more ```next()``` than elements has the collection being iterated we get:

```
Traceback (most recent call last):
File “<pyshell#295>”, line 1, in <module>
next(odds)
StopIteration
```

### What are the differences between generators and iterators?

* For a generator, we create a function. For an iterator, we use in-built functions iter() and next().

*For a generator, we use the keyword ‘yield’ to yield/return an object at a time.

* A generator may have as many ‘yield’ statements as you want.

* A generator will save the states of the local variables every time ‘yield’ will pause the loop. An iterator does not use local variables; it only needs an iterable to iterate on.

* Using a class, you can implement your own iterator, but not a generator.

* Generators are fast, compact, and simpler. Iterators are more memory-efficient.

### What is a decorator?

A decorator is a function that adds functionality to another function without modifying it. It wraps another function to add functionality to it. For example:

```python
def decor(func):
    def wrap():
         print("#########################")
         func()

# returns wrap

@decor
def sayhi():
    print("Hi")

sayhi()
# returns
# #########################
# Hi
```

Decorators are an example of metaprogramming, where one part of the code tries to change another

### What is Monkey Patching?

Monkey patching refers to modifying a class or module at runtime (dynamic modification). It extends Python code at runtime.

```python
from pkg.module import MyClass
def sayhello(self):
       print("Hello")
MyClass.sayhello=sayhello
```

## Expert Interview Questions

**Sources**

* https://data-flair.training/blogs/python-interview-questions/
* https://data-flair.training/blogs/python-programming-interview-questions/