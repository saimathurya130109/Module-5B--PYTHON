# 🧪 Pandas Program: Join Two DataFrames Along Rows

## 🎯 AIM

To write a Python program using Pandas to **join two DataFrames along rows** (row-wise concatenation) and assign all data to a new DataFrame.

---

## 🧠 ALGORITHM

1. **Import Libraries**: Import the `pandas` library.
2. **Create First DataFrame**: Use a dictionary to create `student_data1`.
3. **Create Second DataFrame**: Use another dictionary to create `student_data2`.
4. **Concatenate DataFrames**: Use `pd.concat()` with `axis=0` to concatenate both DataFrames row-wise.
5. **Display Result**: Print the new combined DataFrame.

---

## 💻 Program
<img width="832" height="790" alt="image" src="https://github.com/user-attachments/assets/14def780-fab5-4875-acb5-cb45d8b2d71a" />


## Output
<img width="480" height="462" alt="image" src="https://github.com/user-attachments/assets/6e2e8c44-c8b2-44d6-8d80-1014dae896dd" />

## Result
The program imports pandas, creates two DataFrames (student_data1 and student_data2) with matching column structures, concatenates them along rows using pd.concat([student_data1, student_data2], axis=0), and displays the combined DataFrame.
