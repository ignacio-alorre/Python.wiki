Unordered collections, guarantee there are no duplicates in that collection, can take key value pairs. 

* Values are not accessed by an index, but by means of a key. Values can be of different types, but always unmutable.

```python
fruit = {"orange": "a sweet citrus",
         "apple": "good for making cider",
         "lemon": "an acid citrus",
         "grape": "a small sweet fruit"}
         
print(fruit['orange'])  # "a sweet citrus"
```

* There is no method to append objects into a dictionary, you just add a new key and assign a new value
* If you assign a value to an existing key, you replace the previous value rather than creating a new entry

```python
fruit["cherry"] = "red round berry"
```

* Deleting entries from a dictionary passing the key to delete

```python
del fruit['apple']
```

* Deleting all entries from a dictionary

```python
fruit.clear()
```

* If you try to access a non-existing key, you will get a KeyError.

```python
fruit["onion"]   # KeyError
```

* One way to avoid this would be

```python
if key in fruit:
         fruit[key]
```
         
* A safer way to get the value of a dictionary, passing a key is with the get method

```python
fruit.get("onion") # None
```

* It is possible to add a custom return value in case get doesn't find the key in the dictionary

```python
key_dic = "onion"
fruit.get(key_dic , "We don't have " + key_dic)
```

* Iterating through a dictionary. The other of the output will be random and not persistent

```python
for snack in fruit:
    print(fruit[snack])
```

* In case we need the dictionary to follow a persistent order, we need to convert the dictionary into a list

```python
#ordered_key = list(fruit.keys())
#ordered_key.sort()
ordered_key = sorted(list(fruit.keys()))
# Iterating the list
for f in ordered_keys:
    print(f + " - " + fruit[f])
```
* It is possible to access keys and values from a dictionary

```python
fruit.keys()
fruit.values()

# Following lines would produce the same output
for val in fruit.values():
    print(val)

for key in fruit:
    print(fruit[key])
```
* We can convert a dictionary into a collection of tuples

```python
print(fruit.items())
# Output would be:
# dict_items([('orange', 'a sweet citrus'), ('apple', 'good for making cider'), ('lemon', 'an acid citrus'), ('grape', 'a small sweet fruit')])

# To obtain a regular tuple we need:
f_tuple = tuple(fruit.items())
print(f_tuple)
# Output would be:
# (('orange', 'a sweet citrus'), ('apple', 'good for making cider'), ('lemon', 'an acid citrus'), ('grape', 'a small sweet fruit'))

# We can operate as it was a regular tuple
for snack in f_tuple:
    item, description = snack
    print(item + " is " + description)

# orange is a sweet citrus
# apple is good for making cider
# lemon is an acid citrus
# grape is a small sweet fruit
```
* It is possible to convert back from tuple to dictionary

```python
print(dict(f_tuple))
# {'orange': 'a sweet citrus', 'apple': 'good for making cider', 'lemon': 'an acid citrus', 'grape': 'a small sweet fruit'}
```

**Lists: Decide later what to do with this**

* Concatenating values of a List into a string

```python
myList = ["a", "b", "c", "d"]
newString = ", ".join(myList)
print(newString)

# a, b, c, d
```
**Better move this somewhere else, not in wiki** In Code create a section named challenge
```python
# Dictionary with the locations
locations = {
0: "Start",
1: "Road",
2: "Hill",
3: "Building",
4: "Valley",
5: "Forest"}

# List of valid directions for each location, check map
exits = [
{"Q": 0},
{"W": 2, "E": 3, "N": 5, "S": 4, "Q": 0},
{"N": 5, "Q": 0},
{"W": 1, "Q": 0},
{"N": 1, "W": 2, "Q": 0},
{"W": 2, "S": 1, "Q": 0}]


# Script to navigate inside the map. 

loc = 1
while TRUE
    availableExits = ", ".join(exists[loc].keys())

    print(locations[loc])

    if loc == 0:
        break

    direction = input("Available exits are "+ availableExits + " ").upper()
    print()
    if direction in exist[loc]:
        loc = exist[loc][direction]
    else:
        print("You can not go in that direction")
```

* Concatenating/Combining Dictionaries with ```update```. The method update returns None, since the dictionary on the left of the operation is updated with the values of the right dictionary

```python
veg = {"cabbage": "every child's favourite",
       "sprouts": "lovely",
       "spinach": "can I have some more fruit?"}

veg.update(fruit)

print(veg)
#{'cabbage': "every child's favourite", 'sprouts': 'lovely', 'spinach': 'can I have some more fruit?', 'orange': 'a sweet citrus', 'apple': 'good for making cider', 'lemon': 'an acid citrus', 'grape': 'a small sweet fruit'}
```

* Cloning a Dictionary. Then you can update the new clone without updating the original

```python
fruit_clone = fruit.copy()
```