This page is to provide support information helpful in implementing full state multiplier support. The idea is that is the cluster provides state (and/or ARRl section info) in the spot record, we can use that in TR4W to guess if this is a multiplier for contests that use state as a mult. The same goes for contests that use ARRl section like SS. Of course, the station could be operating portable in another state or section, so if there is a valid mult in the spot comment, we let that override things.

Here is a summary of how to get the accessible information in various DX cluster servers.

#CC Cluster
##Enable State support
CC Cluster requires the user to turn on state displays in the system so each spot will have the state info if there. The way to do this is to enter `set/usstate`

##Spot Formats
DX de K5TDA-#:    7043.7  KA4EET       CW 13 dB 17 WPM CQ          FL 0036Z TX
DX de K7EG-#:     7029.6  KC6Z         CW 07 dB 24 WPM CQ          CA 0036Z WA
DX de WZ7I-#:    10148.4  W0PV         RTTY  30 dB CQ              FL 0036Z PA
DX de W8WTS-#:    3529.0  K1YAN        CW 17 dB 18 WPM CQ          MA 0036Z OH
DX de K9IMM-#:    7027.0  KB4GYT       CW 10 dB 21 WPM CQ          SC 0036Z WI
DX de K9IMM-#:    7030.6  N2EGA        CW 37 dB 18 WPM CQ          NJ 0036Z WI

The state is at the end of the comment record. The state of the SPOTTER is at the end of the record after the timestamp.

#AR Cluster
AR Cluster version 6 supports several very useful extensions. To enable state and/or sections display, enter `set dx extension state section`.

