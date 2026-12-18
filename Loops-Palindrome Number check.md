## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
num = int(input("Enter a number: "))

temp = num
rev = 0

while temp > 0:

    rev = (10 * rev) + temp % 10
    
    temp = temp // 10

if rev == num:

    print("Palindrome")
    
else:

    print("Not a Palindrome")
## Output
<img width="1848" height="542" alt="Screenshot 2026-12-18 104853" src="https://github.com/user-attachments/assets/424f6e40-75a3-45f1-b7b6-a38c3a645dea" />
## Result
Thus, the Python program to check whether a given number is a palindrome using a while loop was executed successfully.
