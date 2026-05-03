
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
