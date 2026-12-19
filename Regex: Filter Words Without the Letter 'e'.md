# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program

<img width="706" height="270" alt="Screenshot 2026-12-19 154307" src="https://github.com/user-attachments/assets/8974cce0-9573-4b4a-ab16-2e3facd6fb49" />

## Output

<img width="1108" height="150" alt="Screenshot 2026-12-19 154412" src="https://github.com/user-attachments/assets/843bc94c-483a-465f-99a8-b3f336203f80" />

## Result
Thus the Given Program is Successfully Done
