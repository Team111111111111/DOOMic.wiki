# The RAM initialisation

The RAM initialisation is done by the `ram_initializer` entity that (as of the time of writing on 2023/11/13) is located in the `memory_controller/sd_init.vhd` file in the `memory_controller` branch.

## Entity IO

This section describes the input and output of the entity. Except for the clock signal input and the reset signal input the entity contains two input signals and four outputs.

### SD card related

There is the `sd_d` byte that is supposed to be connected to the data output of the SD card. The memory initialiser will read from this output  if it is in the correct state and the `sd_r` bit is high. 

The entity also has an output that is related to the SD card, the `sd_a` signal. This signal consists of four bytes and it is where the SD card data address is written by the initialiser.

### RAM module related

The `ram_d` signal will be set equal to the data that the initialiser wants to write to the RAM module at the address equal to the value of the `ram_a` output. After setting the correct address and the byte value the `ram_t` bit will be set high to signal to the RAM module to allow a write operation.

It is assumed that the RAM module will have complete the write operation after a full clock cycle.

## Starting the initialisation

The entity only does something after it has detected that the reset signal is high. Then, it will move from the `dev_off` (device off) state and start actually doing things.

## The FSM

The FSM looks like the following.

![RAM initialiser FSM](https://github.com/Team111111111111/DOOMic/blob/memory_controller/pictures/sd_init.png)

## Address range

The entity has three internal signals relating to the address ranges of both the SD card and the RAM module. There are the `min_addr` and the `max_addr` signals that specify the range of SD card addresses from which to read. Besides all addresses in this range and the boundary addresses will be considered.

It could be that we want to say, read from the SD card all bytes between 0x00 and 0xff, but we want to write this data to the RAM module at the addresses between 0x100 and 0xff. To achieve this, one can set a different value for the `addr_offset` internal signal. 

In conclusion: the entity will read data from the SD card in the address range [`min_addr`, `max_addr`] while it will write the data to the RAM module in the range [`min_addr` + `addr_offset`, `max_addr` + `addr_offset`].
