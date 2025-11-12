import random
import string

def generate_password(length=12):
    # Define character sets
    lowercase = string.ascii_lowercase
    uppercase = string.ascii_uppercase
    digits = string.digits
    symbols = string.punctuation

    # Combine all characters
    all_characters = lowercase + uppercase + digits + symbols

    # Ensure password has at least one of each character type
    password = [
        random.choice(lowercase),
        random.choice(uppercase),
        random.choice(digits),
        random.choice(symbols)
    ]

    # Fill remaining characters randomly
    password += random.choices(all_characters, k=length - 4)

    # Shuffle the result to make it unpredictable
    random.shuffle(password)

    # Join list into a single string
    return ''.join(password)

# Ask user for password length
try:
    length = int(input("Enter desired password length (minimum 8): "))
    if length < 8:
        print("Password length too short. Setting to 8 by default.")
        length = 8
except ValueError:
    print("Invalid input. Using default length of 12.")
    length = 12

# Generate and display password
print("Generated Password:", generate_password(length))

