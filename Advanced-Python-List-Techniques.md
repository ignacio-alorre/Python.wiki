## Filtering Lists with Python

### With the Filter() Function

The filter() function takes two parameters: a function and an iterable item

```python
original_list = [1,2,3,4,5]

def filter_three(number):
    return number > 3

filtered = filter(filter_three, original_list)

filtered_list = list(filtered)

print(filtered_list)
# Returns [4,5]
```

Steps:

* 1. We define our original list
* 2. We then define a function that accepts a parameter (“number”). The function will return True if the number is greater than three.
* 3. We define an item (“filtered”) that applies the filter function. Our item filtered, is a filter object.
* 4. Finally, we create “filtered_list” which applies the list function to the filtered object.

### With List Comprehensions

```python
original_list = [1,2,3,4,5]

filtered_list = [number for number in original_list if number > 3]

print(filtered_list)
# Return [4,5]
```

## Modifying Lists

### With the Map() Function

The Python Map function allows us to apply a function to every item in an iterable object

```python
original_list = [1,2,3,4,5]

def square(number):
  return number ** 2

squares = map(square, original_list)

squares_list = list(squares)

print(squares)
# Returns [1, 4, 9, 16, 25]
```

Steps:
* 1. We define our original list and a function that returns the square of its parameter (“number”).
* 2. We create a new variable called (“squares”) that is the result of the map function, with the function and the original list as its parameters.
* 3. We create another new variable that applies the list function to the squares variable.

### With List Comprehensions

```python
original_list = [1,2,3,4,5]

squares_list = [number ** 2 for number in original_list]

print(squares_list)
# Returns [1,4,9,16,25]
```

## Combining Lists with Zip() Function

There may be cases when you want to combine two or more lists. This is where the zip() function comes in! The zip() function creates an object containing the lists’ corresponding elements at each index.

```python
numbers = [1,2,3]

letters = ['a', 'b', 'c']

combined = zip(numbers, letters)

combined_list = list(combined)
# returns [(1, 'a'), (2, 'b'), (3, 'c')]
```

## Reversing a List

Python lists are ordered data structures. Because of this, the order of items matters. Sometimes you may need to reverse the items in a list. This can be easily done using the Python slicing operation.

```python
original_list = [1,2,3,4,5]

reversed_list = original_list[::-1]

print(reversed_list)
# Returns: [5,4,3,2,1]
```

### Checking for Membership in a List

```python
countries= ['Spain', 'Italy', 'Greece', 'France', 'Germany']

def isin(item, list_name):
  if item in list_name: True
  else: False

isin('Spain', games) # True
isin('UK', games) # False
```

### Finding the Most Common Item in a List

```python
games = ['heads', 'heads', 'tails', 'heads', 'tails']
items = set(games)
print(max(items, key = games.count))
# heads
```

Steps:
* 1. We define a list with the results of five heads or tails games,
* 2. We define a set of all the items in the list. The set() function filters out any duplicate items in the list.
* 3. Finally, we apply the max() on our items set, using the key argument being the highest count of the elements in our set.

### 7 Flatten a List of Lists

```python
nested_list = [[1,2,3],[4,5,6],[7,8,9]]

flat_list = [i for j in nested_list for i in j]

print(flat_list)
# Returns [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

### 8 Check for Uniqueness

We can use sets for that

```python
list1 = [1,2,3,4,5]
list2 = [1,1,2,3,4]

def isunique(list):
  if len(list) == len(set(list)):
    return True
  else: 
    return False

isunique(list1) # True
isunique(list2) # False
```


**Source**

* https://towardsdatascience.com/advanced-python-list-techniques-c6195fa699a3
