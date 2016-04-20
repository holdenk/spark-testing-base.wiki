`DataFrameSuiteBase` enables you to check if two DataFrames are equal. It also provides an easy way to get `SparkContext` and `sqlContext`.

`SparkContext` and `SqlContext` are initialized before all testcases, So you can access them inside any test case.

There are two main methods:

##### 1. `assertDataFrameEquals(expected: DataFrame, result: DataFrame)`

Compares if two DataFrames are equal, checks the schema and then if that matches checks if the rows are equal.

**Example:**

```Scala
class test extends DataFrameSuiteBase {
  test("simple test") {
    val sqlCtx = sqlContext
    import sqlCtx.implicits._

    val input1 = sc.parallelize(List(1, 2, 3)).toDF
    assertDataFrameEquals(input1, input1) // equal

    val input2 = sc.parallelize(List(4, 5, 6)).toDF
    intercept[org.scalatest.exceptions.TestFailedException] {
        assertDataFrameEquals(input1, input2) // not equal
    }
  }
}
```

##### 2. `assertDataFrameApproximateEquals(expected: DataFrame, result: DataFrame, tol: Double)` 

Compares if two DataFrames are equal, checks that the schemas are the same. When comparing inexact fields uses tol. `tol` is the max acceptable tolerance, should be less than 1.

**Example:**

```Scala
class test extends DataFrameSuiteBase {
  test("simple test") {
    val sqlCtx = sqlContext
    import sqlCtx.implicits._

    val input1 = sc.parallelize(List[(Int, Double)]((1, 1.1), (2, 2.2), (3, 3.3))).toDF
    val input2 = sc.parallelize(List[(Int, Double)]((1, 1.2), (2, 2.3), (3, 3.4))).toDF
    assertDataFrameApproximateEquals(input1, input2, 0.11) // equal

    intercept[org.scalatest.exceptions.TestFailedException] {
      assertDataFrameApproximateEquals(input1, input2, 0.05) // not equal
    }
  }
}
```