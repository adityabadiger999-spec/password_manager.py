# password_manager.py

import random
import string

def generate_password():
    length = int(input("Enter password length: "))

    characters = (
        string.ascii_letters +
        string.digits +
        string.punctuation
    )

    password = ''.join(
        random.choice(characters) for _ in range(length)
    )

    print("\nGenerated Password:", password)


def check_strength():
    password = input("Enter your password: ")

    score = 0

    if len(password) >= 8:
        score += 1
    if any(c.isupper() for c in password):
        score += 1
    if any(c.islower() for c in password):
        score += 1
    if any(c.isdigit() for c in password):
        score += 1
    if any(c in string.punctuation for c in password):
        score += 1

    if score <= 2:
        print("Password Strength: Weak")
    elif score <= 4:
        print("Password Strength: Medium")
    else:
        print("Password Strength: Strong")


while True:
    print("\n===== SMART PASSWORD TOOL =====")
    print("1. Generate Password")
    print("2. Check Password Strength")
    print("3. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        generate_password()
    elif choice == "2":
        check_strength()
    elif choice == "3":
        print("Thank you!")
        break
    else:
        print("Invalid choice!")
