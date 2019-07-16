## 1- List

Mutable collection of objects. It is intended to have elements of the same type

* Counting number of occurrences of a symbol in a String **Move this somewhere else**

```python
ipAddress = "192.168.0.1"
print("Number of dots is: "+ipAddress.count("."))
```

* Adding a new item to the list

```python
parrotList = ['non pinin', 'no more', 'a stiff', "bereft of live"]
parrotList.append("flying")

for state in parrotList:
  print("The parrot is: "+state)
```
  
* Concatenating two lists

```python
even = [2,4,6,8]
odd = [1,3,5,7,9]

numbers = even + odd
print(numbers)  
# 2 4 6 8 1 3 5 7 9
```

* Sorting in ascending & descending order

```python
# Ascending Order
# Modifying the original list
numbers.sort
# Without modifying the original list
print(sorted(numbers))
# 1 2 3 4 5 6 7 8 9

# Descending Order
# Modifying the original list
numbers.sort(reverse=True) 
# Without modifying the original list
print(sorted(numbers,reverse=True))
numbers.sort
# 9 8 7 6 5 4 3 2 1

# Attention: Following example will return None
# numbers = even + odd
# print(numbers.sort)
# The function sort will mutate the object numbers, but will not return anything
```

* Equality in lists takes into account the order of the elements

```python
ordered = [1,2,3,4,5,6,7]
unordered = [1,3,5,7,2,4,6]

print(ordered == undordered)
# False
```

* Creating empty lists

```python
list_1 = []
list_2 = list()
```

* List Iterator

```python
str = "1234567890"

# Printing all digits in the string
for digit in iter(str):
  print(digit)
  
# Another approach would be
mIterator = iter(str)

for i in range(0, len(str)):
    print(next(mIterator))
```

## 2- Range

* Creating a Range

```python
# Creating a range from 0 to 10 in steps of 2
even = list(range(0,20,2))

# Given an existing range, modifying the step value
myRange = range(0:10)
myNewRange = myRange[::4] 
# 0, 2, 4, 6, 8

myRange = range(0,20,2)
myNewRange = myRange[::4] 
print(list(myNewRange))
# It doesnt change the initial range, but multiply by the new value, so at the end we have 2*4 = 8
#[0, 8, 16]
```

* Retrieving the index of a given element in the list

```python
index = myNewRange.index(4) # 2
```

* Ranges from max to min

```python
myRange = range(0,11,-2) # 10 8 6 4 2 0
```

* The important thing in ranges is the value they return. So above ranges are the same

```python
range(0, 100)[::-2] == range(99, 0, -2) 
# True
```

* Reversing an string, or range using this property

```python
backStr = "ohcaN si eman yM"
print(backStr[::-1]) # My name is Nacho
```

## 3- Tuples

Tuples are immutable ordered set of data. They can combine different types of data, for example: 

```python
client = "Harrison G", 47, True
```

```python
# Not always require to add the parentheses
tuple = "a", "b", "c"  
print(tuple)
# ("a", "b", "c")
# However, parentheses are required when passing the tuple to a function
print(("a", "b", "c")) 
# ("a", "b", "c")

* Accessing elements of the tuple

```python
print(combination[0]) 
# Harrison G
```

* It is not possible to directly modify a tuple (since they are immutable)

```python
client[1] = 50 # Will throw an error
```

* But this is approach is possible

```python
client = client[0], 50, client[2]
print(client) 
# "Harrison G", 50, True
```

* Extracting elements of a tuple

```python
name, age, married = client
print(name)    # Harrison G
print(age)     # 50
print(married) # True
```

* The use of tuples makes your code more robust, since they are immutable. Following action will be forbidden

```python
client.append("Spain")
```

* A tuple can content other tuples 

```python
client = "Harrison G", 47, True, (("Jon", 8), ("Beni", 12))
name, age, married, sons = client
```

* It would be possible to extract the individual tuples as well

```python
name, age, married, son1, son2 = client
```

* In case we don't give enough variables, we will get an unpack error

```python
name, age, married, son1 = client              # Will trigger: Not enough values to unpack
name, age, married, son1, son2, son3 = client  # Will trigger: Too many values to unpack
```

* In case the content of a tuple is a mutable object, for example a list, that mutable object can be modified
