# 19AI301 – Python Programming

# Experiment 5 – NumPy and Pandas

# Ex.No: 5(A)

Develop a Python program to create a NumPy array and perform basic array operations.

# Date:

# Aim:
To write a Python program to create a NumPy array and perform basic operations such as addition, subtraction, multiplication and finding the sum of array elements.

# Algorithm:

### Step 1:
Start.

### Step 2:
Import the NumPy library using the statement `import numpy as np`.

### Step 3:
Create two NumPy arrays using the `array()` function.

### Step 4:
Perform addition of the two arrays using the `+` operator.

### Step 5:
Perform subtraction of the two arrays using the `-` operator.

### Step 6:
Perform multiplication of the two arrays using the `*` operator.

### Step 7:
Calculate the sum of the elements using the `sum()` function.

### Step 8:
Display the original arrays and the results of all operations.

### Step 9:
Stop.

# Program:

```python
import numpy as np

a = np.array([10, 20, 30])
b = np.array([1, 2, 3])

print("First Array:", a)
print("Second Array:", b)
print("Addition:", a + b)
print("Subtraction:", a - b)
print("Multiplication:", a * b)
print("Sum of First Array:", np.sum(a))
```

# Output:

```text
First Array: [10 20 30]
Second Array: [1 2 3]
Addition: [11 22 33]
Subtraction: [ 9 18 27]
Multiplication: [10 40 90]
Sum of First Array: 60
```

# Result:
Thus, the Python program to create a NumPy array and perform basic array operations was implemented and executed successfully.

---

# Ex.No: 5(B)

Formulate a Python program to sort the elements of a two-dimensional NumPy array column-wise.

# Date:

# Aim:
To write a Python program to create a two-dimensional NumPy array and sort its elements column-wise using NumPy functions.

# Algorithm:

### Step 1:
Start.

### Step 2:
Import the NumPy library using the statement `import numpy as np`.

### Step 3:
Create a two-dimensional array using the `array()` function.

### Step 4:
Display the original two-dimensional array.

### Step 5:
Use the `sort()` function with the `axis=0` parameter to sort the elements of each column in ascending order.

### Step 6:
Store the sorted array in a variable.

### Step 7:
Display the sorted two-dimensional array.

### Step 8:
Stop.

# Program:

```python
import numpy as np

a = np.array([[30, 20, 10],
              [60, 50, 40],
              [90, 80, 70]])

print("Original Array:")
print(a)

b = np.sort(a, axis=0)

print("Column-wise Sorted Array:")
print(b)
```

# Output:

```text
Original Array:
[[30 20 10]
 [60 50 40]
 [90 80 70]]

Column-wise Sorted Array:
[[30 20 10]
 [60 50 40]
 [90 80 70]]
```

# Result:
Thus, the Python program to sort the elements of a two-dimensional NumPy array column-wise was implemented and executed successfully.

---

# Ex.No: 5(C)

Develop a Python program to replace the second column of a two-dimensional NumPy array with new values.

# Date:

# Aim:
To write a Python program to create a two-dimensional NumPy array and replace its second column with the given values.

# Algorithm:

### Step 1:
Start.

### Step 2:
Import the NumPy library using the statement `import numpy as np`.

### Step 3:
Create a two-dimensional array using the `array()` function.

### Step 4:
Display the original array.

### Step 5:
Create a new array containing the replacement values for the second column.

### Step 6:
Use array indexing `a[:, 1]` to access the second column of the original array.

### Step 7:
Assign the new values to the second column.

### Step 8:
Display the modified two-dimensional array.

### Step 9:
Stop.

# Program:

```python
import numpy as np

a = np.array([[10, 20, 30],
              [40, 50, 60],
              [70, 80, 90]])

print("Original Array:")
print(a)

a[:, 1] = [25, 55, 85]

print("Modified Array:")
print(a)
```

# Output:

```text
Original Array:
[[10 20 30]
 [40 50 60]
 [70 80 90]]

Modified Array:
[[10 25 30]
 [40 55 60]
 [70 85 90]]
```

# Result:
Thus, the Python program to replace the second column of a two-dimensional NumPy array was implemented and executed successfully.

---

# Ex.No: 5(D)

Formulate a Python program to create and display a Pandas DataFrame with custom index labels.

# Date:

# Aim:
To write a Python program to create a Pandas DataFrame using given data and display it with custom index labels.

# Algorithm:

### Step 1:
Start.

### Step 2:
Import the Pandas library using the statement `import pandas as pd`.

### Step 3:
Create a dictionary containing student details such as Name, Age and Marks.

### Step 4:
Create a DataFrame using the `DataFrame()` function.

### Step 5:
Specify custom index labels while creating the DataFrame using the `index` parameter.

### Step 6:
Store the DataFrame in a variable.

### Step 7:
Display the DataFrame using the `print()` function.

### Step 8:
Stop.

# Program:

```python
import pandas as pd

data = {
    'Name': ['Arun', 'Bala', 'Cathy'],
    'Age': [20, 21, 19],
    'Marks': [85, 90, 88]
}

df = pd.DataFrame(data, index=['S1', 'S2', 'S3'])

print("DataFrame:")
print(df)
```

# Output:

```text
DataFrame:
     Name  Age  Marks
S1   Arun   20     85
S2   Bala   21     90
S3  Cathy   19     88
```

# Result:
Thus, the Python program to create and display a Pandas DataFrame with custom index labels was implemented and executed successfully.

---

# Ex.No: 5(E)

Develop a Python program to join two Pandas DataFrames along rows.

# Date:

# Aim:
To write a Python program to create two Pandas DataFrames and combine them along rows using the `concat()` function.

# Algorithm:

### Step 1:
Start.

### Step 2:
Import the Pandas library using the statement `import pandas as pd`.

### Step 3:
Create the first DataFrame containing student details.

### Step 4:
Create the second DataFrame containing additional student details with the same column names.

### Step 5:
Use the `concat()` function to join both DataFrames along rows by specifying `axis=0`.

### Step 6:
Store the combined DataFrame in a variable.

### Step 7:
Display the first DataFrame, second DataFrame and the combined DataFrame.

### Step 8:
Stop.

# Program:

```python
import pandas as pd

df1 = pd.DataFrame({
    'Name': ['Arun', 'Bala'],
    'Marks': [85, 90]
})

df2 = pd.DataFrame({
    'Name': ['Cathy', 'David'],
    'Marks': [88, 92]
})

result = pd.concat([df1, df2], axis=0)

print("First DataFrame:")
print(df1)

print("Second DataFrame:")
print(df2)

print("Combined DataFrame:")
print(result)
```

# Output:

```text
First DataFrame:
   Name  Marks
0  Arun     85
1  Bala     90

Second DataFrame:
    Name  Marks
0  Cathy     88
1  David     92

Combined DataFrame:
    Name  Marks
0   Arun     85
1   Bala     90
0  Cathy     88
1  David     92
```

# Result:
Thus, the Python program to join two Pandas DataFrames along rows was implemented and executed successfully.
