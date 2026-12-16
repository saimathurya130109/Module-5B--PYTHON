# # NumPy Program: Find Indices Where Elements in Array x are Greater Than or Equal to Corresponding Elements in Array y

## 🎯 Aim
To write a Python program using **NumPy** that finds the indices where elements in array `x` are greater than or equal to their corresponding elements in array `y`.

## 🧠 Algorithm
1. **Import NumPy**: Import the NumPy library.
2. **Define Arrays**: Define two NumPy arrays, `x` and `y`, with the same shape (i.e., same number of elements).
3. **Use Boolean Indexing**: 
   - `x > y` gives a boolean array where elements of `x` are greater than `y`.
   - `x == y` gives a boolean array where elements of `x` are equal to `y`.
4. **Find Indices**: Use `np.where()` to get the indices where the conditions `x >= y` are satisfied.
5. **Print Indices**: Print the indices where the condition holds true.

## 🧾 Program
<img width="577" height="560" alt="image" src="https://github.com/user-attachments/assets/2b10c9a4-94b4-4341-8ae4-838749939fdd" />

## Output
<img width="432" height="197" alt="image" src="https://github.com/user-attachments/assets/8293f649-852b-48a8-b7ac-f728d3bdbd33" />


## Result
The program compares corresponding elements of x and y (x > y and x == y), uses np.where() to locate indices where x >= y is true ([1, 2, 3]—corresponding to 25 >= 25, 30 >= 20, and 15 >= 15), and prints the resulting indices.
