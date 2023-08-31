PYTHON

1.#Multiplication table (from 1 to 10)

num = 2

# To take input from the user

# num = int(input("Display multiplication table of "))

# Iterate 10 times from i = 1 to 10

for i in range(1, 11):

   print(num, 'x', i, '=', num*i)

2.list1=[]

k=int(input("enter the number of names u want to enter:"))


for i in range(k):

  x=(input("enter the name"))


  list1.append(x)

print("user has entered ")

print(list1)

for i in range (k):

  print("hello", list1[i], "how are you")

3.list1=[]

k=int(input("enter the number of elements u want to enter:"))

for i in range(k):

  x=int(input())

  list1.append(x)

  print(list1)

4)Write a program to print first 10 natural numbers

5)Write a program to print  Fibonacci series

6)Write a program to find a factorial of first 10 odd numbers

7)Write a program to print first 10 odd numbers

8)Write a program to print  first 10 even numbers in reverse order

10)Write a program to arrange numbers in half ascending and half descending order .

11)Write a program to separate odd numbers and even numbers from a given array

12) Accept 10 numbers from user and display their averages

13)Write a program to display all the numbers which are divisible by 11 bu not by 2 between 100 and 500

14)Write a program that keep on accepting numbers from the user until user enters 00. Display factorial of entered numbers

14.factorials = [1]  # Initialize the list with the factorial of 0

while True:

    num = input("Enter a number (or '00' to exit): ")

    if num == '00':

        break

    num = int(num)

    # Calculate the factorial of the current number

    factorial = 1


    for i in range(1, num + 1):

        factorial *= i

    factorials.append(factorial)

for i, fact in enumerate(factorials[1:], start=1):

    print(f"The factorial of {i} is {fact}")


13.# Iterate through numbers from 100 to 500
for num in range(100, 501):
    if num % 11 == 0 and num % 2 != 0:
        print(num)

12.# Initialize an empty list to store the numbers

numbers = []

# Accept 10 numbers from the user

for i in range(10):

    num = float(input(f"Enter number {i+1}: "))

    numbers.append(num)

# Calculate the sum of the numbers

total = sum(numbers)

# Calculate the average

average = total / len(numbers)


# Display the average

print("Average:", average)

11.numbers = [5, 10, 2, 8, 7, 1, 9, 3, 6, 4]  # Replace with your list of numbers

even_numbers = []

odd_numbers = []

for num in numbers:

    if num % 2 == 0:

        even_numbers.append(num)

    else:

        odd_numbers.append(num)


print("Even numbers:", even_numbers)

print("Odd numbers:", odd_numbers)

10.numbers = [5, 10, 2, 8, 7, 1, 9, 3, 6, 4]  # Replace with your list of numbers

half = len(numbers) // 2

ascending_half = sorted(numbers[:half])

descending_half = sorted(numbers[half:], reverse=True)

arranged_numbers = ascending_half + descending_half

print("Arranged numbers in half ascending and half descending order:")

print(arranged_numbers)

4.for i in range(1, 11):

    print(i)
5.# Number of terms in the Fibonacci series
n = 10

# First two terms
a, b = 0, 1

# Print the first n Fibonacci numbers

for _ in range(n):

    print(a)

    a, b = b, a + b

6.factorials = [1]  # Initialize the list with the factorial of 0

# Calculate factorials and store them in the list

for i in range(1, 20, 2):  # Generate first 10 odd numbers: 1, 3, 5, ...

    factorial = 1

    for j in range(1, i + 1):

        factorial *= j

    factorials.append(factorial)


# Print the factorials

for i, fact in enumerate(factorials[1:], start=1):

    print(f"Factorial of {i*2-1} is {fact}")

7.# Print the first 10 odd numbers


for i in range(1, 20, 2):

    print(i)

8.# Print the first 10 even numbers in reverse order

for i in range(20, 0, -2):

    print(i)


 STRING TO CHECK PALINDROME 

user_input = input("Enter a string: ")

user_input = user_input.lower().replace(" ", "")

char_list = list(user_input)

reverse_list = char_list[::-1]


if char_list == reverse_list:

    print("The entered string is a palindrome.")

else:

    print("The entered string is not a palindrome.")


PRIME NUMBER 

user_input = int(input("Enter a number: "))

if user_input <= 1:

    is_prime = False
elif user_input <= 3:

    is_prime = True

elif user_input % 2 == 0 or user_input % 3 == 0:

    is_prime = False

else:

    i = 5
    while i * i <= user_input:

        if user_input % i == 0 or user_input % (i + 2) == 0:

            is_prime = False

            break

        i += 6

    else:

        is_prime = True


if is_prime:

    print(f"{user_input} is a prime number.")

else:

    print(f"{user_input} is not a prime number.")



    divisors = [3, 7, 9, 11]

    for divisor in divisors:

        if user_input % divisor == 0:

            print(f"{user_input} is divisible by {divisor}.")



PATTERN 

rows = int(input("Enter the number of rows: "))

pattern = []

for i in range(1, rows + 1):

    pattern.append('*' * i)

for line in pattern:

    print(line)

using break statement 
numbers = []
while len(numbers) < 10:
    try:
        num = int(input(f"Enter number {len(numbers) + 1}: "))
        numbers.append(num)
    except ValueError:
        print("Invalid input. Please enter a valid number.")

    # Check if 6 is entered
    if num == 6:
        print("Number 6 was entered.")
        break

# Check if 6 is among the numbers
if 6 in numbers:
    # Print numbers 1 to 5
    for i in range(1, 6):
        print(i)
else:
    print("Number 6 was not entered.")

