# TOPIC 10 (LOGICAL OPERATORS)
# Logical operators = evaluate multiple conditions (or, and, not)
#                or = at least one condition must be True
#               and = both conditions must be True
#               not = inverts the condition (not True, not False)

temp = 25
is_raining = False

if temp > 25 or temp < 0 or is_raining:
    print("Sorry, the outdoor event is cancelled")
else:
    print("LESGOOOO!!!!!")

# Above is for "or" operator = at least one condition must be True

temp = 15
is_sunny = True

if temp >= 20 and is_sunny:
    print("It's HOT outside🥵")
    print("It is SUNNY☀️")
elif temp <= 0 and is_sunny:
    print("It's COLD outside🥶")
    print("It is SUNNY☀️")
elif 28 > temp > 0 and is_sunny:
    print("It's WARM outside😌")
    print("It is SUNNY☀️")
elif temp >= 20 and not is_sunny:
    print("It's HOT outside🥵")
    print("It is CLOUDY☁️")
elif temp <= 0 and not is_sunny:
    print("It's COLD outside🥶")
    print("It is CLOUDY☁️")
elif 28 > temp > 0 and not is_sunny:
    print("It's WARM outside😌")
    print("It is CLOUDY☁️")

# Above is for "and" & "not" operator
# and = both conditions must be True
# not = inverts the condition (not True, not False)

###################################################################################
###################################################################################
###################################################################################

# TOPIC 11 (CONDITIONAL EXPRESSION)
# Conditional Expression = A 1 line shortcut for the if-else statement (ternary operator)
#                          Print or assign 1 of 2 values based on condition
#                          X if condition else Y

num = 7
a = 6
b = 7
age = 21
temp = 35
user_role = "guest"

num = ("Positive number" if num > 0 else "Negative number")
result = ("Even number" if num % 2 == 0 else "Odd number")
max_num = (a if a > b else b)
min_num = (a if a < b else b)
status = ("Adult" if age >= 18 else "Child")
weather = ("It's hot outside" if temp >= 35 else "It's a lovely day")
access_level = ("Access granted" if user_role == "admin" else "Access denied")

print(access_level)

# Above are CONDITIONAL EXPRESSIONS exercise

###################################################################################
###################################################################################
###################################################################################

# TOPIC 12 (STRING METHODS)
# Python offers a rich set of built-in methods for manipulating strings.
# These methods do not modify the original string but return a new string with the desired changes.
# Get full catalog of string methods by running "print(help(str))"

my_string = "Hello, Python!"

Original_string = my_string
Lowercase = my_string.lower()
Uppercase = my_string.upper()
Stripped = my_string.strip("")
Replaced = my_string.replace("Python", "World")
Split = my_string.split(", ")
Joined = ('-'.join(('apple', 'banana')))

print(Joined)

# Don't forget ()!!!
# The Python strip() remove unwanted characters from both the beginning (leading) and end (trailing) of a string.
# Get full catalog of string methods by running "print(help(str))"
