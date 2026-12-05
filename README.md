# Program to calculate total marks, average marks, and grade of a student

# 1. Accept marks for three subjects from the user
math_marks = float(input("Enter marks for Mathematics: "))
python_marks = float(input("Enter marks for Python: "))
chemistry_marks = float(input("Enter marks for Chemistry: "))

# 2. Calculate the total marks
total_marks = math_marks + python_marks + chemistry_marks

# 3. Calculate the average marks
average_marks = total_marks / 3

# 4. Assign a grade based on the average
if average_marks >= 80:
    grade = "Grade A"
elif average_marks >= 60:
    grade = "Grade B"
else:
    grade = "Grade C"

# 5. Display the total, average, and grade
print("\n--- Student Result ---")
print(f"Total Marks: {total_marks:.2f}")
print(f"Average Marks: {average_marks:.2f}")
print(f"Grade: {grade}")
