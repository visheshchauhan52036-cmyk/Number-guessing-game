# Number-guessing-game

import random

number = random.randint(1, 100)
guess = None
attempts = 0

print("Number Guessing Game")

while guess != number:
    guess = int(input("Guess a number between 1 and 100: "))
    attempts += 1

    if guess < number:
        print("Too low")
    elif guess > number:
        print("Too high")
    else:
        print("You guessed it in", attempts, "attempts!")
