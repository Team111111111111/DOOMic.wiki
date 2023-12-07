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

The component has two generics. `n_bits` describes the total size of each operand (which is 24 bits by default) and the result in bits while `f_bits` is the amount of bits 'after the comma'. `f_bits` defaults to equal 8.

## Bitwise operations

Of course we need to implement the four basic bitwise operators:

1. AND
2. OR
3. NOT
4. XOR

The function containing the implementation of the first three can be found in the `src/math/bitwise.vhdl` file. 

## Fixed value comparators

Located in `src/fixed_comp.vhdl`, the fixed value comparators are three functions bundled together in a package. They can be used to compare the unsigned numeric value of a bitvector to the numbers 16, 32, and 48. Each comparator returns a `1` if the input is larger than their respective threshold, and `0` otherwise. The length of the input bitvector can be adjusted in the generic `n_bits`. Remember to adjust it twice, once in the declaration, and once in the body.

## Shifters

There is also the shift right and shift left operations. 

# Sequential operations

We might need more than one clock cycle for the following operations, that is why they are listed as sequential operations.

1. Multiplier
2. Divider
