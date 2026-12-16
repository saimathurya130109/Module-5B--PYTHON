# Pandas Program: Create and Display a DataFrame with Custom Index Labels

## 🎯 Aim

To create and display a **DataFrame** using the **Pandas** library in Python from a given dictionary, and apply specific index labels to the rows.

---

## 🧠 Algorithm

1. **Import Libraries**: Import the required libraries – `pandas` and `numpy`.
2. **Create Dictionary**: Define a dictionary `exam_data` with keys: `'name'`, `'score'`, `'attempts'`, and `'qualify'`.
3. **Index Labels**: Create a list of custom index labels called `labels`.
4. **Create DataFrame**: Use `pd.DataFrame()` to create the DataFrame by passing the dictionary and index labels.
5. **Display Output**: Display the DataFrame using `print()` or by simply calling the DataFrame variable.

---

## 💻 Program
<img width="705" height="823" alt="image" src="https://github.com/user-attachments/assets/2dd179de-0ba9-4325-8d19-de620a8130c2" />
<img width="720" height="195" alt="image" src="https://github.com/user-attachments/assets/017621b8-e69d-4717-951c-ef05d77e052d" />



## Output
<img width="542" height="421" alt="image" src="https://github.com/user-attachments/assets/fe2913a6-37e8-4462-ad67-9607ffb88bff" />

## Result
The program imports pandas and numpy, defines the exam_data dictionary and labels list, builds a Pandas DataFrame with pd.DataFrame(exam_data, index=labels), and displays all rows labeled 'a' through 'j'.
