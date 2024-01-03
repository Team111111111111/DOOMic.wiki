I, Thijs, am tasked with 'separating the math components into files'. This page describes how I went about completing this TODO.

# How it was

Currently there exist the following problems.

1. The `adder` and `complement` components are currently in the same file (`src/adder.vhdl`). One of these components needs to be moved to a different file such that both components have their own file. 
2. There exists four different entities that perform bitshifting in the same file (`src/bitshift.vhdl`). Not only does every component need to exist in its own file, two of these four components are redundant since they can be combined using generics.
3. There exists a 14-bit register component and a 16-bit register component even though these components can both be described by the one component that uses a generic for its input size.

