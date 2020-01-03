## 1- Dropping Columns in a DataFrame

In the case that some categories of data in a dataset are not useful for you case, you may be interested in dropping them out.

For example you have a dataset with students information (name, grade, standard, parent´s name and address) but you want to focus on analyzing student grades. So the address or the parent´s names categories are not important to you. Retaining these unneeded categories will take up unnecessary space and potentially also drop down runtime.

### **Pandas**
### Pandas

Pandas offer ```drop()``` function. We are going to use just some of the parameter:

* **labels** *[string/list]*: list of columns to be dropped
* **inplace** *[boolean]*: If True, do operation inplace and return None. That is modify the original df
* **axis** *[0 or index, 1 or columns]*: Whether to drop abels from the index or columns

[Full documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.drop.html):

```python
# Loading dataframe
df = pd.read_csv('Datasets/Students.csv')
# Collection of columns to drop
cols_to_drop = ['parents_name', 'address']
# Dropping the required columns
df.drop(cols_to_drop, inplace=True, axis=1)
```





**Sources**

* https://realpython.com/python-data-cleaning-numpy-pandas/
* https://pandas.pydata.org/pandas-docs/stable/reference/