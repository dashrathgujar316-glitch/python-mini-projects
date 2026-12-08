# python-mini-projects
A collection of Py
import random

def number_guessing_game():
    secret_number = random.randint(1, 100)
    attempts = 0

    print("Welcome to Number Guessing Game!")
    print("Guess a number between 1 and 100")

    while True:
        guess = int(input("Enter your guess: "))
        attempts += 1

        if guess < secret_number:
            print("Too low! Try again.")

        elif guess > secret_number:
            print("Too high! Try again.")

        else:
            print("Congratulations! You guessed it!")
            print("Total attempts:", attempts)
            break

number_guessing_game()
thon mini projects demonstrating programming fundamentals, problem-solving, functions, loops, lists and dictionaries.









def calculator():
    print("===== PYTHON CALCULATOR =====")

    while True:
        print("\n1. Addition (+)")
        print("2. Subtraction (-)")
        print("3. Multiplication (*)")
        print("4. Division (/)")
        print("5. Exit")

        choice = input("Choose an operation: ")

        if choice == "5":
            print("Calculator closed!")
            break

        if choice not in ["1", "2", "3", "4"]:
            print("Invalid choice! Try again.")
            continue

        try:
            num1 = float(input("Enter first number: "))
            num2 = float(input("Enter second number: "))

            if choice == "1":
                result = num1 + num2

            elif choice == "2":
                result = num1 - num2

            elif choice == "3":
                result = num1 * num2

            elif choice == "4":
                if num2 == 0:
                    print("Error: Cannot divide by zero!")
                    continue
                result = num1 / num2

            print("Result:", result)

        except ValueError:
            print("Please enter valid numbers!")

calculator()

