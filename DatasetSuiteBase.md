`DatasetSuiteBase` enables you to check if two Datasets are equal. It also provides an easy way to get `SparkContesxt` and `sqlContext`. `DatasetSuiteBase` also extends `DataFrameSuiteBase` you can use it to check for DataFrame equality.

`SparkContext` and `SqlContext` are initialized before all testcases, So you can access them inside any test case.

There are two main methods:

##### 1. `assertDatasetEquals[U](expected: Dataset[U], result: Dataset[U])`

Check if two Datasets are equals, Datasets should have the same type. This method could be customized by overriding `equals` method for the given class type.

**Example:**

```Scala
class test extends DatasetSuiteBase {
  test("simple test") {
    val sqlCtx = sqlContext
    import sqlCtx.implicits._

    val input1 = sc.parallelize(List(1, 2, 3)).toDS
    assertDatasetEquals(input1, input1) // equal

    val input2 = sc.parallelize(List(4, 5, 6)).toDS
    intercept[org.scalatest.exceptions.TestFailedException] {
        assertDatasetEquals(input1, input2) // not equal
    }
  }
}
```

##### 2. `assertDatasetApproximateEquals[U](expected: Dataset[U], result: Dataset[U], tol: Double)` 

Compares if two Datasets are equal, Datasets should have the same type. `tol` is the max acceptable tolerance, should be less than 1.

**Example:**

```Scala
class test extends DatasetSuiteBase {
  test("simple test") {
    val sqlCtx = sqlContext
    import sqlCtx.implicits._

    val input1 = sc.parallelize(List[(Int, Double)]((1, 1.1), (2, 2.2), (3, 3.3))).toDS
    val input2 = sc.parallelize(List[(Int, Double)]((1, 1.2), (2, 2.3), (3, 3.4))).toDS
    assertDatasetApproximateEquals(input1, input2, 0.11) // equal

    intercept[org.scalatest.exceptions.TestFailedException] {
      assertDatasetApproximateEquals(input1, input2, 0.05) // not equal
    }
  }
}
```