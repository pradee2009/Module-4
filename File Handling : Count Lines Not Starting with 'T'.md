# File Handling in Python: Count Lines Not Starting with 'T'

## 🎯 Aim
To write a Python program that counts the number of lines in a text file `story.txt` that do **not** start with the alphabet `'T'`.

## 🧠 Algorithm
1. Open the file `story.txt` in **read mode**.
2. Initialize a counter `count` to zero.
3. Iterate through each line of the file:
   - Check if the first character of the line is **not** `'T'`.
   - If the line does not start with `'T'`, increment the `count` by 1.
4. After processing all lines, print the `count` value, which represents the number of lines that do not start with `'T'`.

## 🧾 Program
from io import StringIO

data = """The sun is shining.
Python is easy.
This is a story.
Welcome to Python."""

count = 0

f = StringIO(data)

for line in f:
    if not line.startswith('T'):
        count += 1

print(count)
## Output
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f35cf09a-52b5-4003-959b-08c0b87baf1b" />

## Result
Thus, the Python program to count the number of lines that do not start with the letter 'T' was executed successfully.
