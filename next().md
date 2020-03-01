There are many ways to iterate over in Python. next() method also performs the similar task over the iterator. It can be the alternative to iteration in case length is not specified and inbuilt function is not allowed to use.

Syntax : next(iter, stopdef)

Parameters :
iter : The iterator over which iteration is to be performed.
stopdef : Default value to be printed if we reach end of iterator.



Returns : Returns next element from the list, if not present prints the default value. If default value is not present, raises the StopIteration error.