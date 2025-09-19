# grading-system
# Grade Checking Program

This is a simple Python program that checks the grade of a student based on their marks and prints whether the student has **passed** or **failed**.

---

## 📌 Features
- Takes marks as input from the user.  
- Assigns grades based on marks:  
  - **A Grade** → Marks above 90  
  - **B Grade** → Marks above 80  
  - **C Grade** → Marks 33 and above  
  - **D Grade** → Marks below 33 (Fail)  

---

## 📝 Code Example

```python
# Grade Checking Program

a = int(input("Enter the marks of student A: "))

if a > 90:
    print("Person is in A grade")
    print("Person has passed")

elif a > 80:
    print("Person is in B grade")
    print("Person has passed")

elif a >= 33:
    print("Person is in C grade")
    print("Person has passed")

else:
    print("Person is in D grade")
    print("Person has failed")

