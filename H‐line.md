


#block-diagram
![DOC-20231120-WA0010_231121_092334-2](https://github.com/Team111111111111/DOOMic/assets/131680242/43ddea80-2a33-4970-a24d-8f0b6022805e)
#flowchart
![Horizontal-psuedo-code-Flowchart drawio (1)](https://github.com/Team111111111111/DOOMic/assets/131680242/071822e7-ee42-4139-971d-97c0289a5aa7)
#text_description
the very first input gets in and gets buffered.
Then the next input comes in. the current input and buffered input goes through the cycle.
After it completely goes through the cycle, the lines are generated, the current inputs get buffered and a new input comes in. and the cycle goes on. A cycle begins when we receive a signal (ready_in) and when the algorithm is done it will give a signal(ready_out).



To omit the sign bit, we look at which slope is positive to generate a line and generate the other line through symmetry. 

If y-in-low is smaller than y-buffered-low, then that means that the higher points have a positive slope and thus we generate the higher line first and generate the lower line through symmetry.


through mathematical optimization, we don't actually need the slope so multiplication can be omitted.

for slope smaller than one 
We increase x everytime by 1 and y everytime by offset. but y should be an integer so it is increased by one or not depending on the algorithm. due to math simplification the algorithm can not be explained/understood intuitively


For slopes bigger than one the roles of x and y are reversed.


if y-in-low is larger than y-buffered-low,  the lower line will be generated first and the higher line through symmetry. The same steps are followed as before.
