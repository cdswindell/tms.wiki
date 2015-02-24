TMS, the **T**able **M**anagement **S**ystem, is a Java subsystem to efficiently manage and analyze tabular data. Its special ability is that it allows users to defined **_derived columns_**, **_derived rows_**, and **_derived cells_**, to perform _ad-hoc_ data analyses. TMS provides a rich language of over 250 functions (see below), as well as allows developers to develop their own functions to operate on standard or custom datatypes from within the framework. TMS allows Java developers to easily incorporate spreadsheet-like analytics capability into web and applet applications.

The TMS data structures are performant, and the project uses test-driven development to provide quality and code coverage. A rich API is provided that allows developers to easily and quickly integrate TMS into their applications. Full Javadoc and source are provided (_Javadoc is currently under development_).

TMS shares many features with popular spreadsheet applications, like Microsoft Excel, including:
* Cell-oriented
* Has rows, columns, and multiple sheets,
* Table cells in the same row or column can contain different types of data (e.g., A1 is a number, B1 is a String), as well as can contain the result of a calculation (known as a _Derivation_ in TMS),
* Cell formulas automatically recalculate when the data (table cells) on which they depend changes
* Supports grouping operations on rows, columns, cells, non-contiguous regions
* Entering a new value into a cell replaces its current contents and removes any associated formulas, if present
* Tables can be sorted

TMS differs from spreadsheets in several important ways:
* Formulas (derivations) can be assigned to specific columns and/or rows, as well as to specific cells; whenever cells are modified that affect the column (row) derivation, the appropriate cells in the column (row) are recalculated as well,
* Table cells can contain any valid Java class instance, including those defined by your JDK, as well as any custom classes your application provides,
* New functions can be registered (`Operator`) with TMS to operate on custom datatypes, and you can reference these functions column, row, and cell derivations,
* Functions can execute asynchronously and post results to the table when complete; cells that are dependent on such asynchronous calculations are put into a _pending_ state,
* Derivations that refer to pending cells will suspend until they are able to proceed (all pending cells are resolved),
* The numeric precision (number of significant digits) for derivation results can be specified
* Supports custom row and column sorting (`Comparator<Cell>`)
* Cells can be constrained to specific data-types
* Cell validators (and transformers) can be defined to help ensure data integrity
* Event listeners are supported and can be registered on tables, rows, columns, and cells

Over 250 general math, comparison, logical, trigonometric, statistical, and regression functions are provided, including:
* **Operators**: +, -, *, /, ^ (power) and % (modulo)
* **Comparison**: =, !=, >, <, >=, <=, and isNull
* **Logical**: &&, ||, IF, XOR, and NOT
* **Builtin**: row index, column index, pi, e
* **String**: len, toLower, toUpper, reverse, toString, toNumber, + (concatenation), - (remove trailing instance), * (duplicate n times)
* **General Math** (from `java.lang.math`): abs, sqrt, cbrt, exp, ln, log10, sign, frac, floor, ceil, round, neg, fact, random, randomInt, nPr, nCr
* **General Math** (from `Apache Math Commons`): isPrime, nextPrime, primeFactors, powerOfTwo, gcd, lcd, hypo
* **Trigonometric** (from `java.lang.math`): sin, cos, tan, asin, acos, atan, sinD, cosD, tanD, asinD, acosD, atanD, sinh, cosh, tanh, toDegrees, toRadians
* **Statistics**: sum, sumOfSquares, sumOfSquaresDeviates, mean, median, mode, stDev (sample), stDev (population), variance (sample), variance (population), count, min, max, range, skewness, kurtosis, firstQuartile, thirdQuartile, pValue, tValue, tTest, twoSamplePValue, twoSampleTValue, twoSampleTTest, chiSquaredTest
* **Transformations**: meanCenter, normalize, scale
* **Regressions**: linearSlope, linearIntercept, linearR2, computeX, computeY
* **Distributions** (from `Apache Math Commons`): normal, student t, exponential, chi squared



### History
TMS is a complete Java port of the TMS Tables subsystem that was a key engine in the Molecular Simulations Ceris<sup>2</sup> Molecular Modeling, and [QSAR Workbench](http://accelrys.com/products/qsar-workbench/index.html) software. 

### Acknowledgements