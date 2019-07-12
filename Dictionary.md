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
* It is possible to access keys and values from a dictionary. With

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
```





