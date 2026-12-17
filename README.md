# PRODIGY-CS-3

## Task 03 – Password Complexity Checker

### Description
This project is a Python-based Password Complexity Checker developed to evaluate password strength using predefined security criteria.

The program analyzes a password based on its length, uppercase letters, lowercase letters, numerical digits, and special characters. Based on the evaluation, it classifies the password as Weak, Medium, or Strong.

### Objective
The objective of this project is to understand password security concepts and learn how Python can be used to evaluate password complexity.

### Features
- Checks password length.
- Detects uppercase letters.
- Detects lowercase letters.
- Checks for numerical digits.
- Identifies special characters.
- Calculates a password strength score.
- Classifies passwords as Weak, Medium, or Strong.
- Provides suggestions to improve password strength.

### Working Principle

The program evaluates a password using five criteria:

1. **Length Check:** Checks whether the password contains at least 8 characters.
2. **Uppercase Check:** Checks for at least one uppercase letter (A–Z).
3. **Lowercase Check:** Checks for at least one lowercase letter (a–z).
4. **Number Check:** Checks for at least one numerical digit (0–9).
5. **Special Character Check:** Checks for at least one special character.

Each satisfied condition increases the strength score by one point.

### Password Strength Classification

- **Strong Password:** All five criteria are satisfied.
- **Medium Password:** At least three criteria are satisfied.
- **Weak Password:** Fewer than three criteria are satisfied.

### Technologies Used
- Python 3
- Regular Expressions (re module)
- Conditional Statements
- Functions

### Requirements
- Python 3 installed on the system.
- No additional external libraries are required.

### How to Run

1. Clone or download the repository.
2. Open the project folder in a code editor or terminal.
3. Run the Python file:

`python password_checker.py`

4. Enter a password when prompted.
5. View the password strength result and suggestions.

### Expected Output

The program displays:
- Password Strength: Weak, Medium, or Strong.
- Suggestions for improving the password if any criteria are not satisfied.

### Learning Outcomes
- Understanding password complexity.
- Learning basic password security principles.
- Using Python regular expressions.
- Applying conditional statements and functions.
- Developing a simple security assessment tool.

### Limitations
- Uses predefined complexity rules.
- Does not check passwords against compromised-password databases.
- Does not guarantee that a password is secure against every type of attack.
- The strength rating is an educational estimate.

### Author
Khusbu

Cyber Security Intern @ Prodigy InfoTech
