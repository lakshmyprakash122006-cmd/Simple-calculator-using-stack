# Simple-calculator-using-stack
Data structure practical program 
# Postfix Evaluation using Stack

stack = []

exp = input("Enter postfix expression: ")

for ch in exp:
    if ch.isdigit():
        stack.append(int(ch))
    else:
        b = stack.pop()
        a = stack.pop()

        if ch == '+':
            stack.append(a + b)
        elif ch == '-':
            stack.append(a - b)
        elif ch == '*':
            stack.append(a * b)
        elif ch == '/':
            stack.append(a / b)

print("Result:", stack.pop())
output:
Enter postfix expression: 23+
Result: 5
