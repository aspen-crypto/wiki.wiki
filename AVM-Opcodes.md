### HALT:
Ends the VM's internal loop. The program will stop when it either runs out of code or hits a HALT.

### ICONST:
Pushes an integer to the top of the stack; has one operand, _value_. When the code hits an ICONST, it assumes that the next code in the list will be the operand.

### IADD:
Pops the top two values (integers) off of the stack, adds them, then pushes the result to the top of the stack.

### ISUB:
Pops the top two values (integers) off of the stack, subtracts the lower from the upper, pushes the result to the top of the stack.

### IMULT:
Same as IADD and ISUB, but pushes the product instead.

### IDIV:
Same as IADD and ISUB, but pushes the quotient of the upper value divided by the lower value to the stack.

### PRINT:
Pops the top of the stack and outputs it to the console.

### POP:
Pops the top of the stack.