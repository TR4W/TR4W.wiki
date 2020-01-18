[Omni VII Programmer's Reference Manual](https://www.tentec.com/wp-content/uploads/2016/05/tt_588_program_ref_v1.009.pdf)


# Relevent CAT Commands

## Frequency Tuning

| Format:|‘*’ [‘A’ or ‘B’] <d3 d2 d1 d0> <CR> |
| Where:| ‘*’ = the ASCII ‘*’ symbol (0x2a) |
A = the ASCII ‘A’ character (0x41)
B = the ASCII ‘B’ character (0x41)
<d3..d0> = Frequency in Hz as a 4 byte binary number. The most significant byte is d3. The least significant byte is d0.
Example1: *A<0x00><0xe4><0xe1><0xc0><CR> sets the main VFO to 15,000,000 Hz or 15 MHz. 
Example2: *B<0x00><0x5b><0x2b><0xd8><CR> sets the sub VFO to 5,975,000 Hz or 5.975 MHz. 
Example3: *A<0x03><0x37><0xF9><0x81><CR> requests to set the main VFO to 54,000,001Hz. However, the radio will limit it to 54,000,000Hz.
## CW Speed
The Internal Keyer Speed can be controlled with a range of 5..63wpm. The data range is 0..127, meaning that the value sent is Desired_Speed * 127/63. 


Mode
```
Format:‘*’ ‘M’ <d1> <d0> <CR>
Where:‘*’ = the ASCII ‘*’ symbol (0x2a) M = the ASCII ‘M’ character (0x4d) <d0> = setting for VFOA mode <d1> = setting for VFOB mode
= ASCII ‘0’ (0x30) for AM Mode = ASCII ‘1’ (0x31) for USB Mode = ASCII ‘2’ (0x32) for LSB Mode = ASCII ‘3’ (0x33) for CWU Mode = ASCII ‘4’ (0x34) for FM Mode
= ASCII ‘5’ (0x35) for CWL Mode = ASCII ‘6’ (0x36) for FSK Mode
Example 1: *M11<CR> sets USB for VFO-A, USB for VFO-B 
Example 2: *M35<CR> sets CWU for VFO-A, CWL for VFO-B
```

_CK<cr> to test keyer On/Off._
?C2L<cr> to read keyer speed setting. Returns *C2L<speed><CR>
?C2G<cr> to read weighting setting.
?C1L<cr> to read sidetone frequency. 
?C1Q<cr> to read sidetone volume.
_?CD<cr> to read CW attach/decay dynamics. _
?C1M<cr> to read QSK delay setting.

*C2L<speed in hex><CR> # Note do the calculation above so 50wpm is 64h
Indicates CW Speed set to 40 WPM.
```

## CW Sending
```
CW Character Send
 
*C2K<string to send><CR>
Setting:
_ASCII CW Transmitted_
_* AA Traffic Handling Signal + AR Procedural Symbol_
_$ SK Procedural Symbol_
_^ KN Procedural Symbol_
_? Question Mark . Period_
_= BT_
_/ DN_
_, Comma_
_; Semi-Colon : Colon_
```
Note that the lack of a way to check if the radio is transmitting could cause issues with this CWBYCAT and AUTOCQ as we need to know when the rig is done sending.
##Xmit
```
Keying Command Format:
*T1<cr> to key the transmitter *T0<cr> to unkey the transmitter.
```

##RIT Control
```
RIT/XIT Setting
 Format: Where:
Example1: Example2:
‘*’ ‘L’ <d2> <d1> <d0> <CR>
‘*’ = the ASCII ‘*’ symbol (0x2a) L = the ASCII ‘L’ character (0x4C)
Rev 1.009
OMNI-VII Programmer’s Reference Guide 28 of 63 OMNI-VII Firmware Updates at www.rfsquared.com
<d2> = b0 = b1
= 1 = Turn on Receive Offset
= 0 = Turn off Receive Offset
= 1 = Turn on Transmit Offset
= 0 = Turn off Transmit Offset
= The Offset amount in Hz signed value
<d1> <d0>
*L<0x01> <0x0c><0xcc><CR> Offset to 3276, RIT On, XIT Off *L<0x02> <0xf3><0x34><CR> Offset to –3276, RIT Off, XIT On
```