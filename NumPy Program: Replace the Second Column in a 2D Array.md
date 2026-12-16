# NumPy Program: Replace the Second Column in a 2D Array

## 🎯 Aim
To write a **NumPy** program that deletes the second column from a given 2D array and inserts a new column at the same position.

## 🧠 Algorithm
1. **Import NumPy**: Start by importing the NumPy library.
2. **Get Input**: Get a 2D NumPy array and a new column (as another array) from the user.
3. **Delete Column**: Use `np.delete()` to remove the second column (index 1) from the original array.
4. **Insert Column**: Use `np.insert()` to insert the new column at the second column's original position.
5. **Display Result**: Print the updated array with the replaced column.

## 🧾 Program
import numpy as np

# Get number of rows and columns from the user
rows = int(input("Enter number of rows: "))
cols = int(input("Enter number of columns: "))

while cols < 2:
    print("Please enter at least 2 columns so the second column exists:")
    cols = int(input("Enter number of columns: "))

elements = []
print(f"Enter {rows * cols} elements row by row:")
for _ in range(rows):
    row = list(map(int, input().split()))
    while len(row) != cols:
        print(f"Please enter exactly {cols} integers:")
        row = list(map(int, input().split()))
    elements.append(row)

arr = np.array(elements)

# Get new column values (one value per row)
print(f"Enter {rows} elements for the new column (space-separated):")
new_col = list(map(int, input().split()))
while len(new_col) != rows:
    print(f"Please enter exactly {rows} integers:")
    new_col = list(map(int, input().split()))

# Delete the second column (index 1) along axis=1
deleted_arr = np.delete(arr, 1, axis=1)

# Insert the new column at index 1 along axis=1
updated_arr = np.insert(deleted_arr, 1, new_col, axis=1)

# Display the result
print("\nOriginal 2D Array:")
print(arr)

print("\nUpdated 2D Array (second column replaced):")
print(updated_arr)

## Output
<img width="600" height="605" alt="image" src="https://github.com/user-attachments/assets/4c477579-3a1b-4ae2-b25a-44218c61222a" />

## Result
The program reads a 2D NumPy array and a replacement column from the user, removes the second column (index 1) using np.delete(arr, 1, axis=1), inserts the new column at index 1 using np.insert(deleted_arr, 1, new_col, axis=1), and prints the updated 2D array.
