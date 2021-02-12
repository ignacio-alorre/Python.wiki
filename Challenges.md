### 1- First non consecutive element in an array

Find the first element of an array that is not consecutive. By not consecutive we mean not exactly 1 larger than the previous element of the array. E.g. If we have an array ```[1,2,3,4,6,7,8]``` then ```1``` then ```2``` then ```3``` then ```4``` are all consecutive but ```6``` is not, so that's the first non-consecutive number.

* Most intuitive solution

```python
def first_non_consecutive(arr):
    for i in range(1,len(arr)):
        if arr[i]-arr[i-1] > 1:
            return arr[i]
    return null
```

* One single access to the array per iteration

```python
def first_non_consecutive(a):
    i = a[0]
    for e in a:
        if e != i:
            return e
        i += 1
    return None
```	

* Using List Comprehension

```python	
def first_non_consecutive(arr):
    return next((j for i, j in zip(arr, arr[1:]) if i + 1 != j), None)
```

### 2- Split by value

For an integer k rearrange all the elements of the given array in such way, that:

* All elements that are less than k are placed before elements that are not less than k;
* All elements that are less than k remain in the same order with respect to each other;
* All elements that are not less than k remain in the same order with respect to each other.

For ```k = 5``` and ```elements = [1, 3, 5, 7, 6, 4, 2]```, the output should be ```splitByValue(k, elements) = [1, 3, 4, 2, 5, 7, 6]```.


* Most intuitive solution

```python
def split_by_value(k, elements):
    less = [] 
    more = []
    for e in elements:
        if e < k:
            less.append(e)
        else:
            more.append(e)
    return less + more
```	
	
* Simplest

```python
def split_by_value(k, elements):
    return sorted(elements, key=lambda x: x >= k)
```	
	
* List Comprehension

```python
def split_by_value(k, elements):
    return [x for f in (lambda x: x < k, lambda x: x >= k) for x in elements if f(x)]
```