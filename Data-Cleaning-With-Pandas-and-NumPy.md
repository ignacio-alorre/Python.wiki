## 1- Dropping Columns in a DataFrame

In the case that some categories of data in a dataset are not useful for you case, you may be interested in dropping them out.

For example you have a dataset with students information (name, grade, standard, parent´s name and address) but you want to focus on analyzing student grades. So the address or the parent´s names categories are not important to you. Retaining these unneeded categories will take up unnecessary space and potentially also drop down runtime.

Pandas offer ```drop()``` function. We are going to use just some of the parameter:

* **labels** *[string/list]*: list of columns to be dropped
* **inplace** *[boolean]*: If True, do operation inplace and return None. That is modify the original df
* **axis** *[0 or index, 1 or columns]*: Whether to drop abels from the index or columns

```python
# Loading dataframe
df = pd.read_csv('Datasets/Students.csv')
# Collection of columns to drop
cols_to_drop = ['parents_name', 'address']
# Dropping the required columns
df.drop(cols_to_drop, inplace=True, axis=1)

# Another alternative is passing the columns as:
df.drop(columns=cols_to_drop, inplace=True)
```

[drop() doc](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.drop.html):

## 2- Changing the index of a DataFrame

A Pandas Index extends the functionality of NumPy arrays to allow for more versatile slicing and labeling. In many cases, it is helpful to use a uniquely valued identifying field of the data as its index.

```python
# Checking if a column has a unique value for each row
df['CountryCode'].is_unique # True
# Replacing the existing index with this column
df.set_index('CountryCode', inplace=True)
```

**Note:** Unlike primary keys in SQL, a Pandas Index doesn't make any guarantee of being unique, although many indexing and merging operations will notice a speedup in runtime if it is.

Now we can access each record in a straightforward way with ```loc[]```. This method allow us to do label-based indexing, which is the labeling of a row or record without regards to its position. For example to access the record with *CountryCode = SP*, we would write:

```python
df.loc['SP']
```

[loc[] doc](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.loc.html)

To access records by position we could use instead ```iloc[]```, which does position-based indexing.

## 3- Tidying up Fields in the Data

We will focus on cleaning specific columns and get them to a uniform format to get a better understanding of the dataset and enforce consistency.

```python
# Using regex to clean special characters from a column named date, and to keep just the first 4 digits
extr = df['Date of Publication'].str.extract(r'^(\d{4})', expand=False)
# Changing the type of the column to numeric
df['Date of Publication'] = pd.to_numeric(extr)
```

## 4- Combining str Methods with NumPy to Clean Columns

Above, you may have noticed the use of ```df['Date of Publication'].str```. This attribute is a way to access speedy string operations in Pandas that largely mimic operations on native Python strings or compiled regular expressions, such as ```.split()```, ```.replace()```, and ```.capitalize()```.

To clean columns we can use ```np.where(condition, then, else)```

* **condition** is either an array-like object or a boolean mask
* **then** is the value to be used if condition evaluates to *True*
* **else** is the value to be used if condition evaluates to *False*

Essentially, .where() takes each element in the object used for condition, checks whether that particular element evaluates to True in the context of the condition, and returns an ndarray containing then or else, depending on which applies.

It can be nested into a compound if'then statement, allowing us to compute values based on multiple conditions

```python
np.where(condition1, x1, 
        np.where(condition2, x2, 
            np.where(condition3, x3, ...)))
```

**Example 1:** Single Condition Operation

```python
# Defining filters
filter = data["Team"]=="Sporting"
# Filtering data
data.where(filter, inplace = true)
```

**Example 2:** Multi-condition Operations

```python
# Defining filters
filter1 = data["Team"]=="Sporting"
filter2 = data["Player Age"]>24
# Filtering data
data.where(filter1 & filter2, inplace = true)
```

**Sources**

* https://realpython.com/python-data-cleaning-numpy-pandas/
* https://pandas.pydata.org/pandas-docs/stable/reference/