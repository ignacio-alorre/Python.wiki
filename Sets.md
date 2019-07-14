**Add something to wrap this, data structures... complement all this with cheatsheet or similar**

A set in python is unordered and doesn't contain duplicates (this is similar to dictionaries). However items are accessed via a key. In fact, a set is probably more similar to a collection of dictionary keys. And the set members are hashed in the same ways dictionary keys are. Now the elements in a set must be immutable objects. (Like dictionaries). They also support the union and the intersection that can be performed.

Sets are generally used less often than other data structures, but they can be very useful for cleaning up data.

* Defining a Set

```python
animals={"sheep", "cow", "hen"}
#Another option would be
animals=set(["sheep", "cow", "hen"])
```

* Iterating a Set

```python
for animal in animals:
    print(animal) 
```

* Adding a element in a Set

```python
animals.add("horse")
```

* Defining an empty Set

```python
empty_set = set()
# Following line would create a dictionary
# empty_set2 = {}
```

* Transforming Ranges and Tuples into sets

```python
even = set(range(0,20,2))
squares_tuple = (4, 9, 16, 25, 36)
squares = set(squares_tuple)
```

* Union, Intersection and Difference of Sets

```python
# Union returns all elements, removing duplicates
print(even.union(squares_tuple))
#{0, 2, 4, 36, 6, 8, 9, 10, 12, 14, 16, 18, 25}

# Intersection returns all elements in both sets, removing duplicates
print(even.intersection(squares_tuple))
# Alternative: print(even & squares_tuple)
# {16, 4}

# Difference returns elements just in the left Set
print(squares_tuple.difference(even))
# Alternative: print(squares_tuple - even)
# {9, 25, 36}
```

* Sorting Set

```python
even_sorted = sorted(even)
```

* Applying the difference on the left Set

```python
# Here we will update the left set during the operation
even = set(range(0,20,2))
squares = {4, 9, 16, 25, 36}
even.difference_update(squares)
print(even)
# {0, 2, 6, 8, 10, 12, 14, 18}
```

* Asymmetric Difference of two Sets. Returns those elements which are in one set or another, but not in both

```python
even = set(range(0,20,2))
squares = {4, 9, 16, 25, 36}
print(even.symmetric_difference(squares))
# {0, 2, 6, 8, 9, 10, 12, 14, 18, 25, 36}
```

* Removing elements from a Set. Two options discard() and remove(). Discard is safter

```python
# Two options
squares.discard(4)
squares.remove(9)
# In case the item is not in the set, remove will trigger an error
squares.discard(8)  # Just do nothing
squares.remove(8)   # Triggers a KeyError

# Remove can be useful in case we need to log potential errors. So:
try:
    squares.remove(8)
except KeyError:
    print("The item is not in the Set")
```

* Check if one Set is subset or superset of another

```python
squares = {4, 9, 16, 25, 36}
simpleSquares = {4, 9}
if simpleSquares.issubset(squares):
    print("It is subset")

if squares.issuperset(simpleSquares):
    print("It is superset")

```

* Creating immutable Sets with ```frozenset()```. Once created can not be modified

```python
even = frozenset(range(0, 10, 2))
```