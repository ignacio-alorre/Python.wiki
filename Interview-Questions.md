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