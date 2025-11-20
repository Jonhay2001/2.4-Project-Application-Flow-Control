# Name: <John Haynes>
# Date: <11/20/2025>
# Description: Spreadsheet Automation Menu Program

import datetime

# Application title
student_id = "Student1234"   # <-- Replace with your actual student ID
print(f"{student_id}'s Spreadsheet Automation Menu")

print("Choose a number from the following options")

# Menu stored in a list
menu_options = [
    "Input Data",
    "View Current Data",
    "Generate Report"
]

# Loop through and print menu options
for i, option in enumerate(menu_options, start=1):
    print(f"{i} {option}")

# Get user choice
choice = input()

# Validate the input
if choice.isdigit() and 1 <= int(choice) <= len(menu_options):
    now = datetime.datetime.now()
    print(f"You selected {choice} at {now}")
else:
    print("Error: invalid choice selected")
