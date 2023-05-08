# User Defined Primitives(UDP):
This is also a way of specifying the functionality of a block in a behavioral way, but very specifically, we are specifying the behavior in terms of a truth table for a combinational circuit and a state transition diagram or a state transition table in the case of a sequential circuit.UDPs are declared using the primitive keyword, and consist of an input and output port list, followed by a truth table that defines the function of the UDP. when we specify these tables, we can also indicate various events like some of the inputs can be don’t cares, some of the inputs can be rising or a falling edge kind of signals.

1] **For Combinational functions**, truth table entries are specified as: 

{input1} {input2}....{input N} : {output};

For Eg:

![xor-udp](https://user-images.githubusercontent.com/126531939/236741886-48aeb513-1e91-4bbd-af29-79c819546afe.png)

[2] **For Sequential functions**, truth table entries are specified as:

{input1} {input2}....{input N} : {present state}:{next state};

## Some rules for UDPs:
1) The **input** terminals to UDP can be **scalar variables**
  * The input terminals can be declared as **inputs.**
  * The input entries in the tables must be in the same order as the **input** terminal list.


2) **Only one scalar output** terminals must be used
  * For  combinational UDPs the output terminals can be declared as **output **
  * For  sequential UDPs the output terminals can be declared as **reg**


## Some Guidelines:
1) UDPs model functionality only, i.e., they do not model timing or process technology.
2 ) A functionality block can be modeled as UDP only if it has exactly one output.
   * If a block has more than one output it is modeled as a module.
   *  As an alternative multiple UDPs can be used one per output
3) Inside the simulator UDP is typically implemented as a lookup table in memory.
4) The UDP state table must be specified as completely as possible.
   *  For unspecified cases output is taken as “x”.

Eg1:
![udpfulladdercode1](https://user-images.githubusercontent.com/126531939/236753815-8c384a15-b556-4992-af1e-3d30607a1e1b.png)













