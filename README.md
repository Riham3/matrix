# Riham Blogs' Matrix Calculator
**Try it out at:** [https://cigarettesprettysmokes.pages.dev/matrix/](https://cigarettesprettysmokes.pages.dev/matrix/)

## Overview
A web-based matrix calculator that sums, subtracts, multiplies, transposes and inverts matrices, finds determinants, and generates identity and zero matrices. Results update instantly as you type, and you can click any result element to see exactly how that number was calculated.

Pick an operation from the selector at the top, set the size of each matrix, and type in the elements. The result appears below the inputs and refreshes with every change. Everything runs in your browser, your numbers are never sent to a server.


## Operations
| Operation | Result | Requirement |
|---|---|---|
| **Sum** | A + B | A and B must be the same size |
| **Subtract** | A − B | A and B must be the same size |
| **Scalar** | k · A | Any size, k is any number |
| **Multiply** | A × B | Columns of A must equal rows of B |
| **Transpose** | Aᵀ | Any size |
| **Determinant** | det(A) | A must be square |
| **Inverse** | A⁻¹ | A must be square and non-singular |
| **Identity / zero** | E or O | Identity must be square |


## Entering matrices
Each matrix can be anywhere from 1 × 1 up to 6 × 6. Change the "Rows" and "Columns" fields to resize it. Existing values are kept when you resize, and new elements start at 0.

Elements accept integers, decimals and scientific notation (for example 3, -0.5, .25 or 1e3). If a element contains anything else, a message tells you which matrix needs fixing.

Matrix B follows Matrix A where it needs to. For Sum and Subtract, B always equals the size of A. For Multiply, the rows of B follow the columns of A, while the columns of B stay free so you can multiply by any compatible matrix.

Results are rounded to 6 decimal places and trailing zeros are removed.


## See how each result was found
For Sum, Subtract, Multiply, Transpose and Inverse, every element in the result is clickable. Click one and a visual explanation opens below it, while the input elements that were used are highlighted in the matrices above. Click anywhere outside the result to close it.

- **Sum** and **Subtract** show the two related elements and the arithmetic.
- **Multiply** breaks the result into three numbered steps: the row of A and column of B involved, each pair multiplied together, and the products summed up.
- **Transpose** shows which element moved from where.
- **Inverse** shows the cofactor of the matching minor, the determinant, and the final division, step by step. Elements that are crossed out are the row and column removed to form the minor.

Scalar, Determinant and Identity / zero give a direct result without a breakdown.


## Identity and zero matrices
Choose "Identity / zero", pick a type, and set the size. An identity matrix (written E₃ for a 3 × 3 matrix) has 1s on the diagonal and 0s everywhere else, so it must be square. A zero matrix (written O) can have any number of rows and columns.


## Share your calculation
Click "Share Result" to copy a link that stores your operation, matrices, scalar and settings. Anyone who opens the link sees exactly what you set up. On devices that support it, the native share sheet opens instead. The link is updated from your current input each time you click, so share after you finish editing.


## Errors and edge cases
- **Singular matrix:** if the determinant is 0, the inverse does not exist and the calculator tells you so.
- **Size mismatch:** the determinant and inverse need a square matrix, and identity needs equal rows and columns.
- **Overflow:** if a result is too large to represent, you are asked to try smaller numbers.
- **Near-zero values:** a pivot that is extremely small compared to the largest value in the matrix is treated as zero, which avoids false results caused by floating point rounding.


## How it works
The determinant is computed with Gaussian elimination and partial pivoting, and it returns exact integers when every input is an integer. The inverse uses Gauss-Jordan elimination on the matrix augmented with the identity. Multiplication uses the standard row by column dot product.


## Accessibility
The calculator is fully usable with a keyboard and screen reader. Every element has a descriptive label such as "A row 2, column 3". The operation selector is a labelled radio group, result elements report whether they are selected, and the step by step explanation is available as a plain text description. Light and dark themes are supported, colours and borders are chosen to keep controls readable in both themes.


**NOTE:** Submit bug reports or request for features at: [Submit Feedback (opens in a new tab)](https://cigarettesprettysmokes.pages.dev/feedback/).

<img width="1080" height="1317" alt="Screenshot_20261221-001125" src="https://github.com/user-attachments/assets/e6f1b2aa-03ae-4631-aeb9-5185d006fb35" />
<img width="1080" height="1997" alt="Screenshot_20261221-000900~2" src="https://github.com/user-attachments/assets/96b955d0-6999-4e09-9017-574e7ba6666d" />

