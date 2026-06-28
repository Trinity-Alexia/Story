from random import randint

art = r"""
  _______                               _______ __               _______                  __               
|     __|.--.--.-----.-----.-----.    |_     _|  |--.-----.    |    |  |.--.--.--------.|  |--.-----.----.
|    |  ||  |  |  -__|__ --|__ --|      |   | |     |  -__|    |       ||  |  |        ||  _  |  -__|   _|
|_______||_____|_____|_____|_____|      |___| |__|__|_____|    |__|____||_____|__|__|__||_____|_____|__|  
                                                                                                                                                    
"""


def check_difficulty():
    while True:
        level = input("Choose a difficulty. Type 'easy' or 'hard': ").lower()
        if level == "easy":
            return 10
        elif level == "hard":
            return 5
        else:
            print("Invalid input. Type 'easy' or 'hard'.")


def check_answer(user_guess, actual_answer, turns):
    """Checks answer against guess. Returns the number of turns remaining."""
    if user_guess > actual_answer:
        print("Too high.")
        return turns - 1
    elif user_guess < actual_answer:
        print("Too low.")
        return turns - 1
    else:
        print(f"You guessed right! The answer is {actual_answer}")
        return turns


def game():
    print(art)
    print("Welcome to the Number Guessing Game!")
    print("I'm thinking of a number between 1 and 100.")

    answer = randint(1, 100)
    turns = check_difficulty()
    guess = 0

    while guess != answer:
        print(f"You have {turns} attempts remaining to guess the number.")
        guess = int(input("Make a guess: "))

        turns = check_answer(guess, answer, turns)

        if turns == 0:
            print("You've run out of guesses, you lose.")
            return
        elif guess != answer:
            print("Guess again.\n")


game()
