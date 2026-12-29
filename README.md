# Outlier Detection Using IQR in Python

## Overview

This project demonstrates how to detect outliers in a dataset using the **Interquartile Range (IQR)** method with Python and NumPy.

The IQR method identifies unusually high or low values by calculating the first quartile (Q1), third quartile (Q3), and the IQR. It then determines the lower and upper boundaries to detect outliers.

## Features

- Creates a numerical dataset using NumPy.
- Calculates the first quartile (Q1 – 25th percentile).
- Calculates the third quartile (Q3 – 75th percentile).
- Calculates the Interquartile Range (IQR).
- Determines the upper and lower limits.
- Identifies values outside these limits as outliers.
- Stores detected outliers in a separate NumPy array.

## Technologies Used

- **Programming Language:** Python
- **Library:** NumPy
- **Concepts:** Statistics, Quartiles, Percentiles, IQR, Outlier Detection

## Code

```python
import numpy as np

arr = np.array([2,3,4,5,6,7,8,10,11,12,13,14,15,16,17,19,20,110])

Q1 = np.percentile(arr, 25)
Q3 = np.percentile(arr, 75)

IQR = Q3 - Q1

UF = Q3 + 1.5 * IQR
LF = Q1 - 1.5 * IQR

l = []

for i in arr:
    if i > UF or i < LF:
        l.append(i)

arr2 = np.array(l)

print(arr2)
```

## How It Works

**1. Import NumPy**

Imports NumPy to perform numerical calculations.

**2. Calculate Quartiles**

- Q1 represents the 25th percentile.
- Q3 represents the 75th percentile.

**3. Calculate IQR**

The Interquartile Range measures the spread of the middle 50% of the data.

Formula:

\[
IQR = Q3 - Q1
\]

**4. Calculate Outlier Limits**

Upper Fence:

\[
UF = Q3 + 1.5 \times IQR
\]

Lower Fence:

\[
LF = Q1 - 1.5 \times IQR
\]

**5. Identify Outliers**

The program checks every value in the array.

- Values greater than the Upper Fence are outliers.
- Values smaller than the Lower Fence are outliers.

The detected values are stored in a new NumPy array.

## Example Output

```text
[110]
```

The value `110` is identified as an outlier because it is greater than the calculated upper fence.

## How to Run

1. Install Python on your system.
2. Install NumPy:

   ```bash
   pip install numpy
   ```

3. Clone the repository:

   ```bash
   git clone <your-repository-url>
   ```

4. Run the Python file:

   ```bash
   python main.py
   ```

## Learning Outcomes

- Understanding quartiles and percentiles.
- Learning how to calculate IQR.
- Understanding upper and lower fences.
- Detecting outliers in numerical datasets.
- Using NumPy for statistical calculations.
- Understanding outlier detection in data analysis.

## Author

Pranay Vishwanath Jadhao
