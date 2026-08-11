# game 1 "guess the number"
"""
import random 

def guess_the_number():
    number_to_guess = random.randint(1, 100)

    while True:
        user_guess = int(input("Guess a number between 1 and 100: "))

        if user_guess < number_to_guess:
            print("Too low! Try again.")
        elif user_guess > number_to_guess:
            print("Too high! Try again.")
        elif user_guess == number_to_guess:
            print("Congratulations! You've guessed the number!")
            break
print(guess_the_number())


# game 2 "rock paper scissors"

import random 

def rock_paper_scissors():

    choices = ["rock", "paper", "scissors"]
    user_score = 0
    computer_score = 0

    while True:
        try:
            user_choice = input("Enter rock, paper, or scissors: ").lower()

            if user_choice not in choices:
                raise ValueError("Invalid choice! Please enter rock, paper, or scissors.")

            computer_choice = random.choice(choices)

            print("User choices :", user_choice)
            print("Computer choices :", computer_choice)

            if user_choice == computer_choice:
                print("Its a draw ! ")
            elif user_choice == "rock" and computer_choice == "paper":
                print("Computer won !")
                computer_score += 1
            elif user_choice == "paper" and computer_choice == "scissors":
                print("Computer won !")
                computer_score += 1
            elif user_choice == "scissors" and computer_choice == "rock":
                print("Computer won !")
                computer_score += 1
            else:
                print("You won ! ")
                user_score += 1


            play_again = input("Do you want to play again? yes/no: ")

            if play_again == "yes":
                continue
            elif play_again == "no":
                break
            else:
                raise ValueError("Please enter yes or no.")

        except ValueError as e:
            print(e)

        except KeyboardInterrupt:
            print("\nGame stopped by user.")
            break

        except Exception as e:
            print("Something went wrong:", e)

    print("\nFinal Score:")
    print("User:", user_score)
    print("Computer:", computer_score)

rock_paper_scissors()


# game 3 "password generator"

import random

def password_generator():
    letters = "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ"
    digits = "0123456789"
    special_characters = "!@#$%^&*()_+-=[]{}|;:,.<>?/~`"
    characters = ""

    print("\nFOR GENERATING THE PASSWORD GIVE THE ANSWER OF THE FOLLOWING QUESTION\n")
    ask_for_letters = input("\nDo you want letters in your password? yes/no: ").lower()
    if ask_for_letters == "yes":
        characters += letters

    ask_for_digits = input("\nDo you want digits in your password? yes/no: ").lower()
    if ask_for_digits == "yes":
        characters += digits

    ask_for_special_character = input("\nDo you want special character in your password? yes/no: ").lower()
    if ask_for_special_character == "yes":
        characters += special_characters
    
    while True:
        length = int(input("\nEnter the length of your password: "))
        if length >= 6:
            password = ""
            for i in range(length):
                password += random.choice(characters)
            return password
        else:
            print("\nPassword must be at least 6 characters.")
            continue
print(password_generator())

"""
