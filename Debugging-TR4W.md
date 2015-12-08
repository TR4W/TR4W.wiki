This page is a collection of some debugging tips for the program.

# AUTOSPOT

There is a conditional define called AUTOSPOT. You set this in the Directories/Conditionals tab of the project options. In the Conditionals frame, in the Conditional defines field, you add AUTOSPOT.

When you compile, the rig will automatically tune to each spot that comes in. If you are running on TWO RADIO mode, it will alternatively tune each radio as each spot arrives. If you want to drive this quite fast, connect to a CW spotter and your rigs will start switching away. I found that if I set the spot for the same band (set dx filter band=40), that the internal relays on the radios do not switch. You may not want to drive the hardware and such. 

When this option is not in the conditional defines, the code is omitted from the compile.

Of course, it is critical that this NOT get compiled into any production code. To make sure of this, there is a ShowMessage dialog when the program starts in AUTOSPOT mode. Again, this is only compiled in when the option is defined.

# Writing to the Telnet Console

Many places in the code will enable a display to the Telnet console as sort of a running debug window. AddToTelnetSession