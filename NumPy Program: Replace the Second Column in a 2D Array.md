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
<img width="675" height="822" alt="image" src="https://github.com/user-attachments/assets/85398d4c-0a14-424b-aac6-18ef0c33b122" />
<img width="632" height="397" alt="image" src="https://github.com/user-attachments/assets/dfce8df1-2e29-4d60-a511-08a451d0c71e" />


## Output
<img width="600" height="605" alt="image" src="https://github.com/user-attachments/assets/4c477579-3a1b-4ae2-b25a-44218c61222a" />

## Result
The program reads a 2D NumPy array and a replacement column from the user, removes the second column (index 1) using np.delete(arr, 1, axis=1), inserts the new column at index 1 using np.insert(deleted_arr, 1, new_col, axis=1), and prints the updated 2D array.
