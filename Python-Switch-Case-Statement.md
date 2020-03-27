Python does not have a simple switch case construct. But it is possible to implement our own:

**Scenario where the Switch-Case should return a String**

```python
def week(i):
	switcher={
		0:'Sunday',
		1:'Monday',
		2:'Tuesday',
		3:'Wednesday',
		4:'Thursday',
		5:'Friday',
		6:'Saturday'
	}
	# In case i is not a key in switcher returns message "Invalid day of week"
	# That would cover the default case
	return switcher.get(i,"Invalid day of week") 
```

**Scenario where the Switch-Case should trigger an operation**

For this case we use functions and lambdas in the dictionary

```python
def summing(a,b):
    return a+b
def multiply(a,b):
    return a*b
def divide(a,b):
    return a/b

def operations(i,a,b):
    switcher={
        'sum':summing,
        'multiply':multiply,
        'divide':divide
    }
    func=switcher.get(i,lambda x,y :'Invalid Operation')
    return func(a,b)
operations('rest',2,5)
```