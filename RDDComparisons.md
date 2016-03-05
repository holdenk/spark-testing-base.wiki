This module enables you to compare two RDDs. It has two methods:

##### `1. compareWithOrder(expected: RDD[T], result: RDD[T]): Option[(T, T)]`

Compare two RDDs. If they are equal returns `None`, otherwise returns `Some` with the first mismatch. Assumes we have the same partitioner.

##### `2. compare(expected: RDD[T], result: RDD[T]): Option[(T, Int, Int)]`

Compare two RDDs where we do not require the order to be equal. If they are equal returns `None`, otherwise returns `Some` with the first mismatch.

**Examples:**

```Scala
val expectedRDD = ...
val resultRDD = ...

assert(None === RDDComparisons.compare(expectedRDD, resultRDD))
assert(None === RDDComparisons.compareWithOrder(expectedRDD, resultRDD))
```