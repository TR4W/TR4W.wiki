# Commands
## CW Speed
```
?CK<cr> to test keyer On/Off.
?CS<cr> to read keyer speed setting. ?CW<cr> to read weighting setting.
?CT<cr> to read sidetone frequency. ?CV<cr> to read sidetone volume.
?CD<cr> to read CW attach/decay dynamics. ?CQ<cr> to read QSK delay setting.
sample responses: @CK0<cr>
Indicates CW Keyer is OFF.
@CS40<cr>
Indicates CW Speed set to 40 WPM.
```
##Xmit
```
Keying Command Format:
*TK<cr> to key the transmitter *TU<cr> to unkey the transmitter.
*TK<cr>
Will key the transmitter.
*TU<cr>
Will unkey the transmitter.
No Associated Query
```

##RIT Control
```
RIT/XIT Setting
 32
Orion Programmer’s Reference Guide Feedback? Comments? ditsnbits@tentec.com.
Rev 1.2
Setting:
*RMR<val><cr> for main receiver RIT. *RSR<val><cr> for sub receiver RIT. *RMX<val><cr> for main XIT.
<val> range +/- 8000 Hz.
Sub receiver does not contain an XIT setting.
example: *RMX500<cr>
Sets main XIT to +500 Hz. *RSR0<cr>
Sets sub receiver RIT to 0.
Query:
?RMR<cr> for main receiver RIT. ?RMX<cr> for main XIT. ?RSR<cr> for sub receiver RIT.
sample responses: @RMR200<cr>
Indicates main receiver RIT set to 200 Hz.
@RSR1000<cr>
Indicates sub receiver RIT set to 1000 Hz.
```