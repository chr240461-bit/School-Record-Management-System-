
# School-Record-Management-System-
import json
import os

FILE_NAME = "students.txt"


# Load students from file
def load_students():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as file:
            return json.load(file)
    return []


# Save students to file
def save_students(students):
    with open(FILE_NAME, "w") as file:
        json.dump(students, file)


# Add student
def add_student(students):
    name = input("Enter student name: ")
    roll = input("Enter roll number: ")
    marks = float(input("Enter marks: "))

    student = {
        "name": name,
        "roll": roll,
        "marks": marks
    }

    students.append(student)
    save_students(students)
    print("Student added successfully!\n")


# View all students
def view_students(students):
    if not students:
        print("No student records found.\n")
        return

    print("\nStudent Records:")
    for s in students:
        print("Name:", s["name"], "| Roll:", s["roll"], "| Marks:", s["marks"])
    print()


# Search student
def search_student(students):
    roll = input("Enter roll number to search: ")

    for s in students:
        if s["roll"] == roll:
            print("Student Found:")
            print("Name:", s["name"])
            print("Marks:", s["marks"])
            return

    print("Student not found.\n")


# Delete student
def delete_student(students):
    roll = input("Enter roll number to delete: ")

    for s in students:
        if s["roll"] == roll:
            students.remove(s)
            save_students(students)
            print("Student deleted successfully.\n")
            return

    print("Student not found.\n")


# Calculate average marks
def average_marks(students):
    if not students:
        print("No data available.\n")
        return

    total = 0
    for s in students:
        total += s["marks"]

    avg = total / len(students)
    print("Average Marks:", avg, "\n")


# Main menu
def main():
    students = load_students()

    while True:
        print("------ Student Record Management System ------")
        print("1. Add Student")
        print("2. View Students")
        print("3. Search Student")
        print("4. Delete Student")
        print("5. Average Marks")
        print("6. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            add_student(students)

        elif choice == "2":
            view_students(students)

        elif choice == "3":
            search_student(students)

        elif choice == "4":
            delete_student(students)

        elif choice == "5":
            average_marks(students)

        elif choice == "6":
            print("Exiting program...")
            break

        else:
            print("Invalid choice\n")


main()
*Student Record Management System*
Project Details
Student Name: Muhammad Rehman  
Roll Number: BS-25-IB-100245  
Department: Metallurgy & Materials  
Course: AICT  
Session: 25-29  
Institute: Pakistan Institute of Engineering and Applied Sciences (PIEAS)  



1. Project Overview
The Student Record Management System is a Python-based application designed to manage student data efficiently. It allows users to perform essential operations such as adding, viewing, searching, and deleting student records, as well as calculating academic averages. The system utilizes a persistent storage method to ensure data is saved even after the program is closed.  
2 Features

The system provides a text-based interface with the following functionalities:  
Add Student: Captures student name, roll number, and marks.  
View Students: Displays a list of all currently registered student records.  
Search Student: Locates specific student details using their unique roll number.  
Delete Student: Removes a student's record from the database via their roll number.  
Average Marks: Calculates the average marks of all students currently in the system.  
Data Persistence: Automatically saves and loads data from a students.txt file using JSON format.  
3 Technical Implementation

Language: Python  
Data Format: JSON (JavaScript Object Notation) for structured data storage.  
Modules Used:
json: To handle reading and writing the student database file.  
os: To check for the existence of the database file before loading.  
4 How to Use

Run the Program: Execute the script using a Python interpreter (e.g., python Main.py).  
Main Menu: Upon starting, a menu with six options will appear.  
Input: Enter the number (1-6) corresponding to the desired action.  
Follow Prompts: Provide the requested information (Name, Roll No, etc.) when prompted by the system.  
Exit: Select option 6 to safely close the program.
5 Sample Output

The program provides real-time feedback for every operation, such as "Student added successfully!" or "Student Found:" followed by the relevant details. Average calculations are displayed clearly as "Average Marks: [Value]".
