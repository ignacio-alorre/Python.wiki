### Set vs List

Membership testing with sets and dictionaries is much faster, ```O(1)```, than searching sequences, ```O(n)```. When testing "a in b", b should be a set or dictionary instead of a list or tuple.

Sets are implemented using [hash tables](https://en.wikipedia.org/wiki/Hash_table). Whenever you add an object to a set, the position within the memory of the set object is determined using the hash of the object to be added. When testing for membership, all that needs to be done is basically to look if the object is at the position determined by its hash, so the speed of this operation does not depend on the size of the set. For lists, in contrast, the whole list needs to be searched, which will become slower as the list grows.

Note that sets aren't faster than lists in general -- membership test is faster for sets, and so is removing an element. As long as you don't need these operations, lists are often faster.

