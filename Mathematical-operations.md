This page contains a list of the operators that the ALU group will need to implement.

Each of the implementations can be found in the `src/math` directory.

Combinatorial operators will be implemented as VHDL functions while sequential operations (operations that take more than one clock cycle) will be implemented in VHDL with procedures.

# Combinatorial operations

## Bitwise operations

Of course we need to implement the four basic bitwise operators:

1. AND
2. OR
3. NOT
4. XOR

The function containing the implementation of the first three can be found in the `src/math/bitwise.vhdl` file. 
The XOR will be embedded in the comparator, which outputs a little more than just bitwise XOR. For that reason the comparator needs to be implemented with a procedure. Therefore it is not put in the same file as the other bitwise operators.

There is also the shift right and shift left operations. 

The logarithmic shifter.

Adder.

Comparator.

# Sequential operations

We might need more than one clock cycle for the following operations, that is why they are listed as sequential operations.

1. Multiplier
2. Taylor series
3. Divider
