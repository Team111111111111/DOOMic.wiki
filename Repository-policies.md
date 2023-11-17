This page describes how to commit to the repository.

# Branches

All newly created feature branches must originate from the `development` branch.

All feature branches containing VHDL for the FPGA have the prefix `/fpga`.

# Binary files

No commits may contain binary files. 

## But then how do I add images ?

Adding pictures and other images can be done by creating a page on the wiki and clicking 'attack files ...' on the bottom of the editor. The repository may contain `.drawio` files, since these are text-based.

All diagrams must be made with Drawio.

# Naming of files, directories and branches

Files and directories that are committed may never contain capital letters. The only characters that are allowed are lowercase ascii characters and underscores. 

An exception is made for the project README. Convention states that the name of this file is capitalized.

Branch names may also only contain lowercase ascii characters and underscores. An exception is made for some prefixes.

# Directory structure

There may be four top-level directories:

1. `fpga`: contains all hardware descriptions that are to go on the FPGA and not on the chip itself.
2. `src`: contains all hardware descriptions that are to go on the chip.
3. `config`: contains all configuration files, such as `.ucf` files.
4. `diagrams`: contains the `.drawio` files for all diagrams.