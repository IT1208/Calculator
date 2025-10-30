# Calculator
# Define a class Calculator.
class Calculator:
    def add(self, a, b, c = 0):
        return a + b + c

# Create an instance of class Calculator.
calc = Calculator()

# Call add() method using reference variable calc by passing different number of
# store the results into variables result1 and result2.
result1 = calc.add(1, 2)     # Calls add with 'c' defaulting to 0.
result2 = calc.add(1, 2, 3)  #Calls add with 'c' set to 3.

# Display the results on the console.
print(result1)
print(result2)
