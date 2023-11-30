This page contains a list of the operators that the ALU group will need to implement.

Each of the implementations can be found in the `src/math` directory.

Combinatorial operators will be implemented as VHDL functions while sequential operations (operations that take more than one clock cycle) will be implemented in VHDL with procedures.

# Combinatorial operations

## Adding and subtracting

The `adder` entity (located in `src/math/adder.vhdl`) can be used to take the sum or difference of two numbers. 

The component contains a generic `n_bits`. Its default value is 24. It can be changed to make an adder for any word size.

To calculate `a - b` one can use a multiplier and an adder to obtain the 2's complement of `b`. This way you avoid having to use the `complement` entity as a component. This may be preferable if you are using a multiplier and an adder anyway and don't want to use the extra chip area for an unnecessary component.

## Multiplication 

Multiplication can be performed using the `multiplier` entity (located in `src/math/multiplier.vhdl`).

As of the time of writing the multiplier is only tested for positive and negative integers. The component is not ready for fixed point numbers (so using the `f_bits` generic described below has no effect).

The component has two generics. `n_bits` describes the total size of each operand (which is 24 bits by default) and the result in bits while `f_bits` is the amount of bits 'after the comma'. `f_bits` defaults to equal 0.

## Bitwise operations

Of course we need to implement the four basic bitwise operators:

1. AND
2. OR
3. NOT
4. XOR

The function containing the implementation of the first three can be found in the `src/math/bitwise.vhdl` file. 
The XOR will be embedded in the comparator, which outputs a little more than just bitwise XOR. For that reason the comparator needs to be implemented with a procedure. Therefore it is not put in the same file as the other bitwise operators.

## Comparator

Located in `src/math/comparator.vhdl`, the comparator can be used to check if one bit-vector produces a larger number than the other. The length of both bit-vectors is specified in the generic `n_bits`, which is equal to `# of bits - 1`. It does not work for negative numbers, but that can be changed if necessary. The input is two bit-vectors of equal length, and the output is a single bit that turns on if and only if bit-vector `a` is larger than bit-vector `b`.

There is also the shift right and shift left operations. 

The logarithmic shifter.

Adder.

Comparator.

# Sequential operations

We might need more than one clock cycle for the following operations, that is why they are listed as sequential operations.

1. Multiplier
2. Taylor series
3. Divider
