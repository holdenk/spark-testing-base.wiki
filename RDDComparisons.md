`RDDComparisons` enables you to compare two RDDs. You can compare the RDDs and get a sample of the mismatch between the two RDDs:
- With order using method `compareWithOrder` (e.g. [1,2,3] != [3,2,1]). 
- Without order using method `compare`. 

You can also just assert the RDDs equality:
- With order using method `assertRDDEqualsWithOrder`.
- Without order using method `assertRDDEquals`.

For Java users, The same functionality is supported through `JavaRDDComparisons`.

**Examples:**

```Scala
val expectedRDD = sc.parallelize(Seq(1, 2, 3))
val resultRDD = sc.parallelize(Seq(3, 2, 1))

assert(None === RDDComparisons.compare(expectedRDD, resultRDD)) // succeed
assert(None === RDDComparisons.compareWithOrder(expectedRDD, resultRDD)) // Fail

RDDComparisons.assertRDDEquals(expectedRDD, resultRDD) // succeed
RDDComparisons.assertRDDEqualsWithOrder(expectedRDD, resultRDD) // Fail
```