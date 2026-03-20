# Configuration Statements

Configuration statements control all aspects of TR4W's behavior. They are stored in `TR4W.INI` (station/preference settings) or `CONTESTNAME.CFG` (contest-specific settings). The primary way to change them is via the **Ctrl+J** configuration window, though some can only be set by editing the `.INI` or `.CFG` file directly.

This reference covers all 357 configuration statements in TR4W v4.145.3. Statements new since the v4.01 manual (2014) are marked with **[NEW]**.

---

## Contents

1. [Quick Reference Table](#quick-reference-table)
2. [Detailed Definitions](#detailed-definitions)
   - [A](#a)  [B](#b)  [C](#c)  [D](#d)  [E](#e)  [F](#f)  [G](#g)  [H](#h)  [I](#i)  [K](#k)  [L](#l)  [M](#m)  [N](#n)  [O](#o)  [P](#p)  [Q](#q)  [R](#r)  [S](#s)  [T](#t)  [U](#u)  [V](#v)  [W](#w)  [Z](#z)

---

## Quick Reference Table

| # | Statement | Default | Stored In | Changed By |
|---|-----------|---------|-----------|------------|
| 1 | ADD DOMESTIC COUNTRY | `NONE` | TR4W.INI | Ctrl+J |
| 2 | ALL CW MESSAGES CHAINABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 3 | ALLOW AUTO UPDATE | `TRUE` | TR4W.INI | Ctrl+J |
| 4 | ALT-D BUFFER ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** ALT-D CQ ENABLE | `NONE` | TR4W.INI | Ctrl+J |
| 5 | ALWAYS CALL BLIND CQ | `FALSE` | TR4W.INI | Ctrl+J |
| 6 | ASK FOR FREQUENCIES | `FALSE` | TR4W.INI | Ctrl+J |
| 7 | AUTO CALL TERMINATE | `FALSE` | TR4W.INI | Ctrl+J |
| 8 | AUTO DISPLAY DUPE QSO | `FALSE` | TR4W.INI | Ctrl+J |
| 9 | AUTO DUPE ENABLE CQ | `TRUE` | TR4W.INI | Ctrl+J |
| 10 | AUTO DUPE ENABLE S AND P | `TRUE` | TR4W.INI | Ctrl+J |
| 11 | AUTO QSL INTERVAL | `0` | TR4W.INI | Ctrl+J |
| 12 | AUTO QSO NUMBER DECREMENT | `TRUE` | TR4W.INI | Ctrl+J |
| 13 | AUTO RETURN TO CQ MODE | `TRUE` | TR4W.INI | Ctrl+J |
| 14 | AUTO S&P ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 15 | AUTO S&P ENABLE SENSITIVITY | `500` | TR4W.INI | Ctrl+J |
| 16 | AUTO SEND CHARACTER COUNT | `0` | TR4W.INI | Ctrl+J |
| 17 | AUTO TIME INCREMENT | `0` | TR4W.INI | Ctrl+J |
| 18 | AUTO-CQ DELAY TIME | `3000` | TR4W.INI | Ctrl+J |
| 19 | BAND | `160` | CONTEST.CFG | Alt+B / Alt+V |
| 20 | BAND MAP ALL BANDS | `FALSE` | TR4W.INI | Ctrl+J |
| 21 | BAND MAP ALL MODES | `FALSE` | TR4W.INI | Ctrl+J |
| 22 | BAND MAP CALL WINDOW ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 23 | BAND MAP CUTOFF FREQUENCY | `0` | TR4W.INI | Ctrl+J |
| 24 | BAND MAP DECAY TIME | `60` | TR4W.INI | Ctrl+J |
| 25 | BAND MAP DISPLAY CQ | `TRUE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** BAND MAP DISPLAY LIMIT | `164` | TR4W.INI | Ctrl+J |
| 26 | BAND MAP DUPE DISPLAY | `TRUE` | TR4W.INI | Ctrl+J |
| 27 | BAND MAP ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 28 | BAND MAP GUARD BAND | `200` | TR4W.INI | Ctrl+J |
| — | **[NEW]** BAND MAP ITEM HEIGHT | `14` | TR4W.INI | Ctrl+J |
| — | **[NEW]** BAND MAP ITEM WIDTH | `135` | TR4W.INI | Ctrl+J |
| 29 | BAND MAP MULTS ONLY | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** BAND MAP SIZE | `2` | TR4W.INI | Ctrl+J |
| 30 | BAND MAP SPLIT MODE | `BY CUTOFF FREQ` | TR4W.INI | Ctrl+J |
| 31 | BANDMAP ITEM HEIGHT | `17` | TR4W.INI | Ctrl+J |
| 32 | BANDMAP ITEM WIDTH | `139` | TR4W.INI | Ctrl+J |
| 33 | BEEP ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 34 | BEEP EVERY 10 QSOS | `FALSE` | TR4W.INI | Ctrl+J |
| 35 | BOLD FONT | `TRUE` | TR4W.INI | Ctrl+J |
| 36 | BROADCAST ALL PACKET DATA | `TRUE` | TR4W.INI | Ctrl+J |
| 40 | CALL WINDOW SHOW ALL SPOTS | `FALSE` | TR4W.INI | Ctrl+J |
| 41 | CALLSIGN UPDATE ENABLE | `FALSE` | CONTEST.CFG | Ctrl+J |
| 42 | CATEGORY-ASSISTED | `NON-ASSISTED` | CONTEST.CFG | Ctrl+J |
| 43 | CATEGORY-BAND | `ALL` | CONTEST.CFG | Ctrl+J |
| 44 | CATEGORY-MODE | `CW` | CONTEST.CFG | Ctrl+J |
| 45 | CATEGORY-OPERATOR | `SINGLE-OP` | CONTEST.CFG | Ctrl+J |
| 46 | CATEGORY-POWER | `HIGH` | CONTEST.CFG | Ctrl+J |
| 47 | CATEGORY-TRANSMITTER | `ONE` | CONTEST.CFG | Ctrl+J |
| 48 | CHECK LOG FILE SIZE | `FALSE` | TR4W.INI | Ctrl+J |
| 49 | CLEAR DUPE SHEET | `FALSE` | TR4W.INI | Ctrl+J |
| 50 | CODE SPEED | `35` | TR4W.INI | Ctrl+J |
| 51 | COLUMN DUPESHEET ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 52 | COMPLETE CALLSIGN MASK | `NONE` | TR4W.INI | Ctrl+J |
| 53 | COMPUTER ID | `NONE` | TR4W.INI | Ctrl+J |
| 54 | COMPUTER NAME | `New` | TR4W.INI | Ctrl+J |
| 55 | CONFIRM EDIT CHANGES | `TRUE` | TR4W.INI | Ctrl+J |
| 56 | CONNECTION AT STARTUP | `FALSE` | TR4W.INI | Ctrl+J |
| 57 | CONNECTION COMMAND | `NONE` | TR4W.INI | Ctrl+J |
| 58 | CONTACTS PER PAGE | `50` | TR4W.INI | Ctrl+J |
| 59 | CONTEST | `DUMMY CONTEST` | CONTEST.CFG | Statement |
| 60 | CONTEST NAME | `NONE` | CONTEST.CFG | Statement |
| 61 | CONTEST TITLE | `NONE` | CONTEST.CFG | Statement |
| 62 | COUNT DOMESTIC COUNTRIES | `FALSE` | TR4W.INI | Ctrl+J |
| 63 | COUNTRY INFORMATION FILE | `NONE` | TR4W.INI | Ctrl+J |
| 70 | CUSTOM CARET | `TRUE` | TR4W.INI | Ctrl+J |
| 71 | CUSTOM INITIAL EXCHANGE STRING | `NONE` | TR4W.INI | Ctrl+J |
| 72 | CUSTOM USER STRING | `NONE` | TR4W.INI | Ctrl+J |
| 73 | CW ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 74 | CW SPEED FROM DATABASE | `FALSE` | TR4W.INI | Ctrl+J |
| 75 | CW SPEED INCREMENT | `3` | TR4W.INI | Ctrl+J |
| 76 | CW TONE | `700` | TR4W.INI | Ctrl+J |
| 77 | DE ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** DEBUG LOG LEVEL | `NONE` | TR4W.INI | Ctrl+J |
| 78 | DIGITAL MODE ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** DISPLAY REFRESH | `1` | TR4W.INI | Ctrl+J |
| 79 | DISTANCE MODE | `KM` | TR4W.INI | Ctrl+J |
| 80 | DIT DAH RATIO | `3` | TR4W.INI | Ctrl+J |
| 81 | DOMESTIC FILENAME | `NONE` | TR4W.INI | Ctrl+J |
| 82 | DOMESTIC MULTIPLIER | `NONE` | TR4W.INI | Ctrl+J |
| 83 | DUPE CHECK SOUND | `DUPE BEEP` | TR4W.INI | Ctrl+J |
| 84 | DUPE SHEET AUTO RESET | `TRUE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** DVK ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** DVK PATH | `DVK` | TR4W.INI | Ctrl+J |
| — | **[NEW]** DVK RECORDER | `NONE` | TR4W.INI | Ctrl+J |
| 88 | DX MULTIPLIER | `NONE` | TR4W.INI | Ctrl+J |
| 89 | ESCAPE EXITS SEARCH AND POUNCE | `TRUE` | TR4W.INI | Ctrl+J |
| 90 | EXCHANGE MEMORY ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 91 | EXCHANGE RECEIVED | `UNKNOWN` | CONTEST.CFG | Ctrl+J |
| — | **[NEW]** EXTERNAl LOGGER | `None` | TR4W.INI | Ctrl+J |
| — | **[NEW]** EXTERNAl LOGGER ADDRESS | `127.0.0.1` | TR4W.INI | Ctrl+J |
| — | **[NEW]** EXTERNAl LOGGER ENABLED | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** EXTERNAl LOGGER PORT | `0` | TR4W.INI | Ctrl+J |
| 92 | FARNSWORTH ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 93 | FARNSWORTH SPEED | `25` | TR4W.INI | Ctrl+J |
| 94 | FLOPPY FILE SAVE FREQUENCY | `0` | TR4W.INI | Ctrl+J |
| 95 | FLOPPY FILE SAVE NAME | `C:\LOGBACK.TRW` | TR4W.INI | Ctrl+J |
| — | **[NEW]** FONT SIZE | `2` | TR4W.INI | Ctrl+J |
| 96 | FOOT SWITCH MODE | `DISABLED` | TR4W.INI | Ctrl+J |
| 97 | FOOT SWITCH PORT | `NONE` | TR4W.INI | Ctrl+J |
| 98 | FREQUENCY ADDER RADIO ONE | `0` | TR4W.INI | Ctrl+J |
| 99 | FREQUENCY ADDER RADIO TWO | `0` | TR4W.INI | Ctrl+J |
| 100 | FREQUENCY MEMORY | `NONE` | TR4W.INI | Ctrl+J |
| 101 | FREQUENCY MEMORY ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 102 | FREQUENCY POLL RATE | `10` | TR4W.INI | Ctrl+J |
| 103 | GRID MAP CENTER | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** HAMLIB PATH | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** HAMLIB RIGCTLD IP ADDRESS | `127.0.0.1` | TR4W.INI | Ctrl+J |
| — | **[NEW]** HAMLIB RIGCTLD PORT | `4532` | TR4W.INI | Ctrl+J |
| — | **[NEW]** HAMLIB RIGCTLD RUN AT STARTUP | `TRUE` | TR4W.INI | Ctrl+J |
| 104 | HAND LOG MODE | `FALSE` | CONTEST.CFG | Ctrl+J |
| 105 | HF BAND ENABLE | `TRUE` | CONTEST.CFG | Ctrl+J |
| 106 | HOUR DISPLAY | `THIS HOUR` | TR4W.INI | Ctrl+J |
| — | **[NEW]** IE SWITCH | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** IN BAND LOCKOUT | `TRUE` | TR4W.INI | Ctrl+J |
| 107 | INCLUDE F-KEY NUMBER | `FALSE` | TR4W.INI | Ctrl+J |
| 108 | INCREMENT TIME ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 109 | INITIAL EXCHANGE | `NONE` | CONTEST.CFG | Ctrl+J |
| 110 | INITIAL EXCHANGE CURSOR POS | `AT END` | CONTEST.CFG | Ctrl+J |
| 111 | INITIAL EXCHANGE FILENAME | `INITIAL.EX` | CONTEST.CFG | Ctrl+J |
| 112 | INITIAL EXCHANGE OVERWRITE | `FALSE` | CONTEST.CFG | Ctrl+J |
| 113 | INSERT MODE | `TRUE` | TR4W.INI | Ctrl+J |
| 114 | INTERCOM FILE ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 115 | KEYER RADIO ONE OUTPUT PORT | `NONE` | TR4W.INI | Ctrl+J |
| 116 | KEYER RADIO TWO OUTPUT PORT | `NONE` | TR4W.INI | Ctrl+J |
| 117 | KEYPAD CW MEMORIES | `FALSE` | TR4W.INI | Ctrl+J |
| 118 | LATEST CONFIG FILE | `NONE` | TR4W.INI | Ctrl+J |
| 119 | LEADING ZERO CHARACTER | `T` | TR4W.INI | Ctrl+J |
| 120 | LEADING ZEROS | `3` | TR4W.INI | Ctrl+J |
| 121 | LEAVE CURSOR IN CALL WINDOW | `FALSE` | TR4W.INI | Ctrl+J |
| 122 | LITERAL DOMESTIC QTH | `FALSE` | TR4W.INI | Ctrl+J |
| 123 | LOG FREQUENCY ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 124 | LOG RS SENT | `59` | TR4W.INI | Ctrl+J |
| 125 | LOG RST SENT | `599` | TR4W.INI | Ctrl+J |
| 126 | LOG SUB TITLE | `NONE` | TR4W.INI | Ctrl+J |
| 127 | LOG WITH SINGLE ENTER | `FALSE` | TR4W.INI | Ctrl+J |
| 128 | LOOK FOR RST SENT | `FALSE` | TR4W.INI | Ctrl+J |
| 129 | LPT1 BASE ADDRESS | `888` | TR4W.INI | Ctrl+J |
| 130 | LPT2 BASE ADDRESS | `632` | TR4W.INI | Ctrl+J |
| 131 | LPT3 BASE ADDRESS | `956` | TR4W.INI | Ctrl+J |
| 132 | MAIN CALLSIGN | `NONE` | TR4W.INI | Ctrl+J |
| 133 | MAIN FONT | `Arial` | TR4W.INI | Ctrl+J |
| 134 | MESSAGE ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 135 | MINITOUR DURATION | `0` | TR4W.INI | Ctrl+J |
| 136 | MISSINGCALLSIGNS FILE ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 137 | MMTTY ENGINE | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** MODE | `CW` | TR4W.INI | Ctrl+J |
| 138 | MP3 PATH | `MP3` | TR4W.INI | Ctrl+J |
| 139 | MP3 PLAYER | `NONE` | TR4W.INI | Ctrl+J |
| 140 | MP3 RECORDER BITRATE | `16` | TR4W.INI | Ctrl+J |
| 141 | MP3 RECORDER DURATION | `EACH QSO` | TR4W.INI | Ctrl+J |
| 142 | MP3 RECORDER ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 143 | MULT BY BAND | `FALSE` | CONTEST.CFG | Ctrl+J |
| 144 | MULT BY MODE | `FALSE` | CONTEST.CFG | Ctrl+J |
| 145 | MULT REPORT MINIMUM BANDS | `4` | TR4W.INI | Ctrl+J |
| 146 | MULTI INFO MESSAGE | `NONE` | TR4W.INI | Ctrl+J |
| 147 | MULTI MULTS ONLY | `FALSE` | TR4W.INI | Ctrl+J |
| 148 | MULTIPLE BANDS | `TRUE` | CONTEST.CFG | Ctrl+J |
| 149 | MULTIPLE MODES | `TRUE` | CONTEST.CFG | Ctrl+J |
| 150 | MY CALL | `NONE` | TR4W.INI | Ctrl+J |
| 151 | MY CHECK | `NONE` | TR4W.INI | Ctrl+J |
| 152 | MY CONTINENT | `NONE` | TR4W.INI | Ctrl+J |
| 153 | MY COUNTRY | `NONE` | TR4W.INI | Ctrl+J |
| 154 | MY FD CLASS | `NONE` | TR4W.INI | Ctrl+J |
| 155 | MY GRID | `NONE` | TR4W.INI | Ctrl+J |
| 156 | MY IOTA | `NONE` | TR4W.INI | Ctrl+J |
| 157 | MY NAME | `NONE` | TR4W.INI | Ctrl+J |
| 158 | MY POSTAL CODE | `NONE` | TR4W.INI | Ctrl+J |
| 159 | MY PREC | `NONE` | TR4W.INI | Ctrl+J |
| 160 | MY QTH | `NONE` | TR4W.INI | Ctrl+J |
| 161 | MY SECTION | `NONE` | TR4W.INI | Ctrl+J |
| 162 | MY STATE | `NONE` | TR4W.INI | Ctrl+J |
| 163 | MY ZONE | `NONE` | TR4W.INI | Ctrl+J |
| 164 | NAME FLAG ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 165 | NET STATUS UPDATE INTERVAL | `5000` | TR4W.INI | Ctrl+J |
| 166 | NO BORDER | `FALSE` | TR4W.INI | Ctrl+J |
| 167 | NO CAPTION | `FALSE` | TR4W.INI | Ctrl+J |
| 168 | NO COLUMN HEADER | `FALSE` | TR4W.INI | Ctrl+J |
| 169 | NO LOG | `FALSE` | TR4W.INI | Ctrl+J |
| 170 | NO POLL DURING PTT | `FALSE` | TR4W.INI | Ctrl+J |
| 171 | ORION PORT | `NONE` | TR4W.INI | Ctrl+J |
| 172 | PADDLE MONITOR TONE | `700` | TR4W.INI | Ctrl+J |
| 173 | PADDLE PORT | `NONE` | TR4W.INI | Ctrl+J |
| 174 | PADDLE PTT HOLD COUNT | `13` | TR4W.INI | Ctrl+J |
| 175 | PADDLE SPEED | `0` | TR4W.INI | Ctrl+J |
| 176 | PARTIAL CALL ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 177 | POLL RADIO ONE | `TRUE` | TR4W.INI | Ctrl+J |
| 178 | POLL RADIO TWO | `TRUE` | TR4W.INI | Ctrl+J |
| 179 | POSSIBLE CALL ACCEPT KEY | `;` | TR4W.INI | Ctrl+J |
| 180 | POSSIBLE CALL LEFT KEY | `,` | TR4W.INI | Ctrl+J |
| 181 | POSSIBLE CALL MODE | `NAMES` | TR4W.INI | Ctrl+J |
| 182 | POSSIBLE CALL RIGHT KEY | `.` | TR4W.INI | Ctrl+J |
| 183 | POSSIBLE CALLS | `TRUE` | TR4W.INI | Ctrl+J |
| 184 | PREFIX MULTIPLIER | `NONE` | TR4W.INI | Ctrl+J |
| 185 | PTT ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 186 | PTT LOCKOUT | `FALSE` | TR4W.INI | Ctrl+J |
| 187 | PTT TURN ON DELAY | `15` | TR4W.INI | Ctrl+J |
| 188 | PTT VIA COMMANDS | `FALSE` | TR4W.INI | Ctrl+J |
| 191 | QSL MODE | `STANDARD` | TR4W.INI | Ctrl+J |
| 196 | QSO BY BAND | `FALSE` | CONTEST.CFG | Ctrl+J |
| 197 | QSO BY MODE | `FALSE` | CONTEST.CFG | Ctrl+J |
| 198 | QSO NUMBER BY BAND | `FALSE` | TR4W.INI | Ctrl+J |
| 199 | QSO POINT METHOD | `NONE` | TR4W.INI | Ctrl+J |
| 200 | QSO POINTS DOMESTIC CW | `-1` | TR4W.INI | Ctrl+J |
| 201 | QSO POINTS DOMESTIC PHONE | `-1` | TR4W.INI | Ctrl+J |
| 202 | QSO POINTS DX CW | `-1` | TR4W.INI | Ctrl+J |
| 203 | QSO POINTS DX PHONE | `-1` | TR4W.INI | Ctrl+J |
| 204 | QSX ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 205 | QTC ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 206 | QTC EXTRA SPACE | `TRUE` | TR4W.INI | Ctrl+J |
| 207 | QTC MINUTES | `FALSE` | TR4W.INI | Ctrl+J |
| 208 | QTC QRS | `TRUE` | TR4W.INI | Ctrl+J |
| 209 | QUESTION MARK CHAR | `?` | TR4W.INI | Ctrl+J |
| 212 | QUICK QSL KEY 1 | `NONE` | CONTEST.CFG | Ctrl+J |
| 213 | QUICK QSL KEY 2 | `=` | CONTEST.CFG | Ctrl+J |
| 217 | QZB RANDOM OFFSET ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 218 | R150S MODE | `FALSE` | TR4W.INI | Ctrl+J |
| 219 | RADIO ONE BAND OUTPUT PORT | `NONE` | TR4W.INI | Ctrl+J |
| 220 | RADIO ONE BAUD RATE | `0` | TR4W.INI | Ctrl+J |
| 221 | RADIO ONE CAT DTR | `OFF` | TR4W.INI | Ctrl+J |
| 222 | RADIO ONE CAT RTS | `OFF` | TR4W.INI | Ctrl+J |
| 223 | RADIO ONE CONTROL PORT | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO ONE CW BY CAT | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO ONE CW SPEED SYNC | `FALSE` | TR4W.INI | Ctrl+J |
| 224 | RADIO ONE FREQUENCY ADDER | `0` | TR4W.INI | Ctrl+J |
| 225 | RADIO ONE FT1000MP CW REVERSE | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO ONE HAMLIB ID | `NONE` | TR4W.INI | Ctrl+J |
| 226 | RADIO ONE ICOM FILTER BYTE | `2` | TR4W.INI | Ctrl+J |
| 227 | RADIO ONE KEYER DTR | `CW` | TR4W.INI | Ctrl+J |
| 228 | RADIO ONE KEYER RTS | `PTT` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO ONE KEYER STOP BITS | `0` | TR4W.INI | Ctrl+J |
| 229 | RADIO ONE NAME | `Radio 1` | TR4W.INI | Ctrl+J |
| 230 | RADIO ONE RECEIVER ADDRESS | `0` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO ONE SCORE | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO ONE STARTUP COMMAND | `NONE` | TR4W.INI | Ctrl+J |
| 231 | RADIO ONE TYPE | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO ONE USE HAMLIB | `FALSE` | TR4W.INI | Ctrl+J |
| 232 | RADIO ONE WIDE CW FILTER | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO TCP SERVER PORT | `52002` | TR4W.INI | Ctrl+J |
| 233 | RADIO TWO BAND OUTPUT PORT | `NONE` | TR4W.INI | Ctrl+J |
| 234 | RADIO TWO BAUD RATE | `0` | TR4W.INI | Ctrl+J |
| 235 | RADIO TWO CAT DTR | `OFF` | TR4W.INI | Ctrl+J |
| 236 | RADIO TWO CAT RTS | `OFF` | TR4W.INI | Ctrl+J |
| 237 | RADIO TWO CONTROL PORT | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO TWO CW BY CAT | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO TWO CW SPEED SYNC | `FALSE` | TR4W.INI | Ctrl+J |
| 238 | RADIO TWO FREQUENCY ADDER | `0` | TR4W.INI | Ctrl+J |
| 239 | RADIO TWO FT1000MP CW REVERSE | `FALSE` | TR4W.INI | Ctrl+J |
| 240 | RADIO TWO ICOM FILTER BYTE | `2` | TR4W.INI | Ctrl+J |
| 241 | RADIO TWO KEYER DTR | `CW` | TR4W.INI | Ctrl+J |
| 242 | RADIO TWO KEYER RTS | `PTT` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO TWO KEYER STOP BITS | `0` | TR4W.INI | Ctrl+J |
| 243 | RADIO TWO NAME | `Radio 2` | TR4W.INI | Ctrl+J |
| 244 | RADIO TWO RECEIVER ADDRESS | `0` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO TWO STARTUP COMAND | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** RADIO TWO STARTUP COMMAND | `NONE` | TR4W.INI | Ctrl+J |
| 245 | RADIO TWO TYPE | `NONE` | TR4W.INI | Ctrl+J |
| 246 | RADIO TWO WIDE CW FILTER | `FALSE` | TR4W.INI | Ctrl+J |
| 247 | RADIUS OF EARTH | `0.00` | TR4W.INI | Ctrl+J |
| 248 | RANDOM CQ MODE | `FALSE` | TR4W.INI | Ctrl+J |
| 249 | RATE DISPLAY | `QSOS` | TR4W.INI | Ctrl+J |
| 250 | RELAY CONTROL PORT | `NONE` | TR4W.INI | Ctrl+J |
| 251 | REMAINING MULT DISPLAY MODE | `HILIGHT` | TR4W.INI | Ctrl+J |
| 252 | REMINDER | `NONE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** REVERSE INITIAL EX | `FALSE` | TR4W.INI | Ctrl+J |
| 256 | ROTATOR PORT | `NONE` | TR4W.INI | Ctrl+J |
| 257 | ROTATOR TYPE | `NONE` | TR4W.INI | Ctrl+J |
| 258 | ROW COUNT | `5` | TR4W.INI | Ctrl+J |
| 262 | SAY HI ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 263 | SAY HI RATE CUTOFF | `200` | TR4W.INI | Ctrl+J |
| 264 | SCORE POSTING URL | `http://post.contestonlinescore.com/` | CONTEST.CFG | Ctrl+J |
| 265 | SCORE READING URL | `https://contestonlinescore.com/scoreboard/` | CONTEST.CFG | Ctrl+J |
| 266 | SCP COUNTRY STRING | `NONE` | TR4W.INI | Ctrl+J |
| 267 | SCP MINIMUM LETTERS | `0` | TR4W.INI | Ctrl+J |
| 268 | SEND COMPLETE FOUR LETTER CALL | `FALSE` | TR4W.INI | Ctrl+J |
| 269 | SERIAL PORT DEBUG | `FALSE` | TR4W.INI | Ctrl+J |
| 270 | SERVER ADDRESS | `LOCALHOST` | TR4W.INI | Ctrl+J |
| 271 | SERVER PASSWORD | `TR4WSERVER` | TR4W.INI | Ctrl+J |
| 272 | SERVER PORT | `1061` | TR4W.INI | Ctrl+J |
| 273 | SHIFT KEY ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 274 | SHORT 0 | `T` | TR4W.INI | Ctrl+J |
| 275 | SHORT 1 | `A` | TR4W.INI | Ctrl+J |
| 276 | SHORT 2 | `2` | TR4W.INI | Ctrl+J |
| 277 | SHORT 9 | `N` | TR4W.INI | Ctrl+J |
| 278 | SHORT INTEGERS | `FALSE` | TR4W.INI | Ctrl+J |
| 279 | SHOW DOMESTIC MULTIPLIER NAME | `FALSE` | TR4W.INI | Ctrl+J |
| 280 | SHOW FREQUENCY IN LOG | `TRUE` | TR4W.INI | Ctrl+J |
| 281 | SHOW GRIDLINES | `FALSE` | TR4W.INI | Ctrl+J |
| 282 | SHOW TYPED CALLSIGN | `TRUE` | TR4W.INI | Ctrl+J |
| 283 | SINGLE BAND SCORE | `All` | TR4W.INI | Ctrl+J |
| 284 | SINGLE RADIO MODE | `FALSE` | TR4W.INI | Ctrl+J |
| 285 | SKIP ACTIVE BAND | `FALSE` | TR4W.INI | Ctrl+J |
| 286 | SLASH MARK CHAR | `/` | TR4W.INI | Ctrl+J |
| 287 | SPACE BAR DUPE CHECK ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 288 | SPRINT QSY RULE | `FALSE` | TR4W.INI | Ctrl+J |
| 289 | START SENDING NOW KEY | `«'» (the open-single-quote key, not the apostrophe)` | TR4W.INI | Ctrl+J |
| 290 | STATIONS CALLSIGNS MASK | `NONE` | TR4W.INI | Ctrl+J |
| 291 | STEREO CONTROL PIN | `9` | TR4W.INI | Ctrl+J |
| 292 | STEREO CONTROL PORT | `NONE` | TR4W.INI | Ctrl+J |
| 293 | STEREO PIN HIGH | `FALSE` | TR4W.INI | Ctrl+J |
| 294 | SWAP PACKET SPOT RADIOS | `FALSE` | TR4W.INI | Ctrl+J |
| 295 | SWAP PADDLES | `FALSE` | TR4W.INI | Ctrl+J |
| 296 | SWAP RADIO RELAY SENSE | `FALSE` | TR4W.INI | Ctrl+J |
| 298 | TAIL END KEY | `]` | TR4W.INI | Ctrl+J |
| 301 | TELNET SERVER | `sk3w.se:8000` | TR4W.INI | Ctrl+J |
| 302 | TEN MINUTE RULE | `NONE` | TR4W.INI | Ctrl+J |
| 303 | TUNE ALT-D ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 304 | TUNE WITH DITS | `FALSE` | TR4W.INI | Ctrl+J |
| 305 | TWO RADIO MODE | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST ADDRESS | `127.0.0.1` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST ALL QSOS | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST APP INFO | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST CONTACT INFO | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST LOOKUP INFO | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST PORT | `12060` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST PORT APP INFO | `12060` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST PORT CONTACT | `12060` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST PORT LOOKUP | `12060` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST PORT RADIO | `12060` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST PORT SCORE | `12060` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST RADIO INFO | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST ROTOR | `FALSE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST ROTOR PORT | `12040` | TR4W.INI | Ctrl+J |
| — | **[NEW]** UDP BROADCAST SCORE | `FALSE` | TR4W.INI | Ctrl+J |
| 306 | UNKNOWN COUNTRY FILE ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 307 | UNKNOWN COUNTRY FILE NAME | `UNKNOWN.CTY` | TR4W.INI | Ctrl+J |
| 308 | USE CONTROL PORT | `FALSE` | TR4W.INI | Ctrl+J |
| 309 | USE RECORDED SIGNS | `FALSE` | TR4W.INI | Ctrl+J |
| 310 | USER INFO SHOWN | `NONE` | TR4W.INI | Ctrl+J |
| 311 | VHF BAND ENABLE | `FALSE` | CONTEST.CFG | Ctrl+J |
| 312 | WAIT FOR STRENGTH | `TRUE` | TR4W.INI | Ctrl+J |
| 313 | WAKE UP TIME OUT | `0` | TR4W.INI | Ctrl+J |
| 314 | WARC BAND ENABLE | `FALSE` | CONTEST.CFG | Ctrl+J |
| 315 | WEIGHT | `1.00` | TR4W.INI | Ctrl+J |
| 316 | WILDCARD PARTIALS | `TRUE` | TR4W.INI | Ctrl+J |
| 334 | WINDOW SIZE | `5` | TR4W.INI | Ctrl+J |
| 317 | WK AUTOSPACE | `FALSE` | TR4W.INI | Ctrl+J |
| 318 | WK CT SPACING | `FALSE` | TR4W.INI | Ctrl+J |
| 319 | WK DIT DAH RATIO | `50` | TR4W.INI | Ctrl+J |
| 320 | WK ENABLE | `FALSE` | TR4W.INI | Ctrl+J |
| 321 | WK FIRST EXTENSION | `0` | TR4W.INI | Ctrl+J |
| 322 | WK IGNORE SPEED POT | `TRUE` | TR4W.INI | Ctrl+J |
| 323 | WK KEYER COMPENSATION | `0` | TR4W.INI | Ctrl+J |
| 324 | WK KEYER MODE | `IAMBIC B` | TR4W.INI | Ctrl+J |
| 325 | WK LEADIN TIME | `0` | TR4W.INI | Ctrl+J |
| 326 | WK PADDLE ONLY SIDETONE | `FALSE` | TR4W.INI | Ctrl+J |
| 327 | WK PADDLE SWAP | `FALSE` | TR4W.INI | Ctrl+J |
| 328 | WK PADDLE SWITCHPOINT | `50` | TR4W.INI | Ctrl+J |
| 329 | WK PORT | `NONE` | TR4W.INI | Ctrl+J |
| 331 | WK SIDETONE ENABLE | `TRUE` | TR4W.INI | Ctrl+J |
| 330 | WK SIDETONE FREQUENCY | `800` | TR4W.INI | Ctrl+J |
| 332 | WK TAIL TIME | `0` | TR4W.INI | Ctrl+J |
| 333 | WK WEIGHT | `50` | TR4W.INI | Ctrl+J |
| — | **[NEW]** WSJT-X BROADCAST PORT | `2237` | TR4W.INI | Ctrl+J |
| — | **[NEW]** WSJT-X ENABLED | `TRUE` | TR4W.INI | Ctrl+J |
| — | **[NEW]** WSJT-X SEND HIGHLIGHTS | `TRUE` | TR4W.INI | Ctrl+J |
| 335 | ZONE MULTIPLIER | `NONE` | TR4W.INI | Ctrl+J |
| 37 | CALL OK NOW CW MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 38 | CALL OK NOW MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 39 | CALL OK NOW SSB MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 64 | CQ CW EXCHANGE NAME KNOWN | `(empty)` | CONTEST.CFG | Alt+P |
| 65 | CQ CW EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 66 | CQ EXCHANGE NAME KNOWN | `(empty)` | CONTEST.CFG | Alt+P |
| 67 | CQ EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 68 | CQ SSB EXCHANGE NAME KNOWN | `(empty)` | CONTEST.CFG | Alt+P |
| 69 | CQ SSB EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 85 | DVP ENABLE | `NONE` | TR4W.INI | Ctrl+J |
| 86 | DVP PATH | `NONE` | TR4W.INI | Ctrl+J |
| 87 | DVP RECORDER | `NONE` | TR4W.INI | Ctrl+J |
| 189 | QSL CW MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 190 | QSL MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 192 | QSL SSB MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 193 | QSO BEFORE CW MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 194 | QSO BEFORE MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 195 | QSO BEFORE SSB MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 210 | QUICK QSL CW MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 211 | QUICK QSL CW MESSAGE1 | `(empty)` | CONTEST.CFG | Alt+P |
| 214 | QUICK QSL MESSAGE 1 | `(empty)` | CONTEST.CFG | Alt+P |
| 215 | QUICK QSL MESSAGE 2 | `(empty)` | CONTEST.CFG | Alt+P |
| 216 | QUICK QSL SSB MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 253 | REPEAT S& P CW EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 254 | REPEAT S&P EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 255 | REPEAT S&P SSB EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 259 | S&P CW EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 260 | S&P EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 261 | S&P SSB EXCHANGE | `(empty)` | CONTEST.CFG | Alt+P |
| 297 | TAIL END CW MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 299 | TAIL END MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |
| 300 | TAIL END SSB MESSAGE | `(empty)` | CONTEST.CFG | Alt+P |

---

## Detailed Definitions

Parameters are listed in the order they appear in the current version (357 total). Legacy function-key message parameters from the v4.01 manual that are no longer tracked as separate configuration statements are listed at the end for reference.

### A

#### ADD DOMESTIC COUNTRY

**Values:** Valid country ID  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Valid country ID. When TR4W is treating some countries as domestic multipliers and the rest of the countries differently, you can add countries to the list of those that are being processed as domestic multipliers. Normally this list is set up by the CONTEST statement, but you can use this command multiple times to add as many countries to the domestic list as you want. You can clear out the default list by using the command ADD DOMESTIC COUNTRY = CLEAR first, and then adding the ones you want. Make sure the country IDs you add match the ones in your CTY.DAT file.

#### ALL CW MESSAGES CHAINABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Normally, when you press a function key memory when a CW message is already playing, the previous message will be aborted and the new message started. However, if you set this flag to TRUE, the new message will not start until the old one is complete. You can also do this for selected CW messages by placing a ctrl-D at the start of the message.

#### ALLOW AUTO UPDATE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Allow auto rescore of the log in networked mode after QSO edit.

#### ALT-D BUFFER ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command controls whether the alt-D buffer is enabled. When this flag is enabled, TR4W obtains calls and frequencies from the bandmap when performing a dupecheck on the second radio.

#### ALT-D CQ ENABLE

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** (SO2R) Setting this to true will enable a CQ to be automatically sent on the run rig upon completion of exchange on S&P rig.

#### ALWAYS CALL BLIND CQ

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This function is principally designed to be useful in contests like the Sprint when you are using TR4W with two rigs. In such a situation, you often want to send a CQ on the other rig while you are receiving the exchange from the station to whom you are about to cede the frequency. Normally you do this by pressing F7 or F8, which by default sends CQ on the inactive rig. Setting the ALWAYS CALL BLIND CQ function to TRUE causes that CQ to occur automatically as soon as the CQ EXCHANGE has been sent. (It sends whatever message is stored in Exchange memory F7.). Note that this does force you to be ready for that CQ by finding a clear frequency in time for it to be sent.

#### ASK FOR FREQUENCIES

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When using the bandmap or submitting packet spots in an environment in which you do not have a radio that communicates with TR4W, the program will normally ask you for the frequency of stations as you perform dupe checks. Setting this parameter to FALSE will stop TR4W from asking you for these frequencies.

#### AUTO CALL TERMINATE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When you are on CW and this parameter is TRUE, TR4W can automatically terminate callsigns that you enter in response to a CQ. When coupled with the START SENDING NOW KEY or the AUTO SEND CHARACTER COUNT commands, TR-LOG will assume that a call is complete when all the characters entered in the Call Window have been transmitted. For example, assume that 4U1ITU has answered your CQ. If you press the key identified by the START SENDING NOW KEY command after entering 4U1I, the program will start to send 4U1I. If you enter one or more additional characters before it completes sending, TR-LOG will send those characters as well. If there are no new characters to send, it will automatically send the CQ EXCHANGE. TR4W works the same way if the AUTO SEND CHARACTER COUNT function causes the program to start sending the callsign. In this case, it is possible to respond to a station by using the same number of keystrokes that are in its callsign.

#### AUTO DISPLAY DUPE QSO

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When you are working a duplicate QSO in CQ Mode and this parameter is TRUE, TR4W will automatically show you the log entries for the previous QSO(s) with that station. This command is nonfunctional if you set AUTO DUPE ENABLE CQ to FALSE.

#### AUTO DUPE ENABLE CQ

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter is now ignored. It did produce a 'QSO B4' message. Reference GitHub issue 556 for more information. 'QSO B4' message may be added to any F key if desired.

#### AUTO DUPE ENABLE S AND P

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If this parameter is TRUE, when you try to call a dupe with the <Enter> key in S&P Mode, TR4W will refuse to call the station. You might want to set this parameter to FALSE in contests like the Internet Sprint, in which you often call the same station on the same band and mode several times during the contest.

#### AUTO QSL INTERVAL

**Values:** Integer (QSO interval, 0=disabled)  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Normally when you press <Enter> to log a QSO, the QSL MESSAGE is transmitted. The AUTO QSL INTERVAL command can be used to send the QUICK QSL MESSAGE instead, except that once every AUTO QSL INTERVAL QSOs, the QSL MESSAGE is transmitted instead. This is typically used when dealing with a large pileup. If you set AUTO QSL INTERVAL to 3, then the QUICK QSL MESSAGE would be sent, except for every third QSO. A value of zero disables this feature, in which case the QSL MESSAGE is sent at the end of every QSO.

#### AUTO QSO NUMBER DECREMENT

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you have programmed an S&P exchange that includes a QSO number, you might find yourself in the situation in which you have just logged a station who is now asking for a repeat of the exchange you sent him. If you press F2, you will send the next QSO number, which will be one more than the one you sent the first time. To fix this problem, you can set AUTO QSO NUMBER DECREMENT to TRUE; this causes TR4W to decrement the QSO number when you press F2 when both the Call Window and the Exchange Window are empty.

#### AUTO RETURN TO CQ MODE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If this parameter is TRUE, then pressing <Enter> in S&P Mode when there is no information in either the Call Window or the Exchange Window will cause TR4W to return to CQ Mode.

#### AUTO S&P ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, TR4W will automatically jump into S&P Mode if it detects you have moved the VFO quickly. See also AUTO S&P See also AUTO S&P ENABLE SENSITIVITY.

#### AUTO S&P ENABLE SENSITIVITY

**Values:** 500  
**Default:** `500`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Controls how quickly you must move the VFO (in Hz/sec) in order for the program to jump automatically into S&P Mode if AUTO S&P ENABLE is TRUE.

#### AUTO SEND CHARACTER COUNT

**Values:** Integer (0=disabled, typically 3–5)  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** TR4W can start to send the callsign of a station responding to your CQ after you have typed a certain number of characters in the callsign of the calling station. This number of characters is controlled with the AUTO SEND CHARACTER COUNT command. For example, if you set AUTO SEND CHARACTER COUNT to 3 and 4U1ITU calls you, the program will start sending the call after you have typed 4U1. If you enable the AUTO CALL TERMINATE feature, the program will transmit the CQ EXCHANGE message when it has sent all the characters you have typed. When the AUTO SEND CHARACTER COUNT is non-zero, an arrow will appear above the Call Window to indicate the point at which TR4W will begin to transmit the callsign. You can disable this function with the Alt-- command. The arrow will then disappear. To re-enable it, press Alt-- again and the arrow will reappear. You can delete any unsent characters with the backspace key.

#### AUTO TIME INCREMENT

**Values:** Integer (0=disabled)  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you are entering a log by hand, the AUTO TIME INCREMENT feature can be very useful. Setting the value to a non-zero value n will cause the clock to increment by one after every n QSOs. A value of zero disables the feature.

#### AUTO-CQ DELAY TIME

**Values:** Integer (milliseconds)  
**Default:** `3000`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Time delay in milliseconds between automatic CQ repetitions when using the Auto-CQ function. Default is 3000 ms (3 seconds). Can be adjusted via Ctrl+J.

### B

#### BAND

**Values:** 160  
**Default:** `160`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+B / Alt+V  
**Description:** You can select the band on which TR4W will start if no contacts have yet been made. After the program is running, use alt-B or alt-V to change band. Some contests are single-band contests and may not let you change bands after a QSO has been made.

#### BAND MAP ALL BANDS

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If TRUE, the bandmap displays entries from all bands. If FALSE, the bandmap displays entries on the current band only. When the cursor is in the bandmap, the value of this flag may be toggled with the B key.

#### BAND MAP ALL MODES

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If TRUE, the bandmap displays entries from all modes. If FALSE, the bandmap displays those entries associated with the current mode only. When the cursor is in the bandmap, the value of this flag may be toggled with the M key.

#### BAND MAP CALL WINDOW ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this is TRUE, and you tune to a frequency that has a station in the bandmap, the callsign and exchange information of the station will be displayed in the Call Window. This allows you to renew the entry by simply pressing the space bar1. The exchange information is shown to help you to identify the station quickly. If you start entering a new callsign, the entry in the Call Window will first be erased.

#### BAND MAP CUTOFF FREQUENCY

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Allows you to change, on a band-by-band basis, the frequency below which the mode is assumed to be CW and above which it is assumed to be SSB. When you enter a frequency (in Hz), TR4W will automatically deduce the band for which you are defining a new cutoff frequency. To define new cutoff frequencies for multiple bands, simply include the command as many times as necessary in your *.CFG file, once per cutoff frequency.

#### BAND MAP DECAY TIME

**Values:** 60  
**Default:** `60`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This controls the number of minutes for which a new entry will remain visible on the bandmap. The value can be any positive integer less than 32,768. 1Renewing a station with QSX information in this manner will remove the QSX information.

#### BAND MAP DISPLAY CQ

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When FALSE, CQ entries will not appear in the band map.

#### BAND MAP DISPLAY LIMIT

**[NEW since v4.01]**

**Values:** 164  
**Default:** `164`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter allows you to limit the number of spots the bandmap will display. Above the limit the displayed spots will be centred on the operating frequency. The value must be an even number between 30 and 1000.

#### BAND MAP DUPE DISPLAY

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Controls whether the bandmap will dispay [D]upes.

#### BAND MAP ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Determines whether the bandmap is displayed. See section 6.13 for more information. If you start TR4W with the bandmap disabled, you will have to restart the program for it to be in the correct video mode to display the bandmap.

#### BAND MAP GUARD BAND

**Values:** Integer (Hz)  
**Default:** `200`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Integer (Hz). The bandmap will indicate if a displayed entry is near the frequency of your interfaced radio by causing the appropriate entry to highlight.

#### BAND MAP ITEM HEIGHT

**[NEW since v4.01]**

*Note: The v4.01 manual lists a similar parameter as **BANDMAP ITEM HEIGHT** (single word). The current version has both. BAND MAP ITEM HEIGHT (two words) is the preferred form. Values are percentage-based (100–200).*

**Values:** Percentage (100–200)  
**Default:** `14`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Height of band map items, expressed as a percentage relative to the base size. Range 100–200. Adjust in conjunction with BAND MAP SIZE.

#### BAND MAP ITEM WIDTH

**[NEW since v4.01]**

*Note: The v4.01 manual lists a similar parameter as **BANDMAP ITEM WIDTH** (single word). The current version has both. BAND MAP ITEM WIDTH (two words) is the preferred form.*

**Values:** Percentage (100–200)  
**Default:** `135`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Width of band map items, expressed as a percentage relative to the base size. Range 100–200. Change this in accordance with BAND MAP SIZE.

#### BAND MAP MULTS ONLY

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Only display multipliers.

#### BAND MAP SIZE

**[NEW since v4.01]**

**Values:** 0 (smallest) to 8 (largest)  
**Default:** `2`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values range between smallest (0) and largest (8). You need to adjust BAND MAP ITEM HEIGHT accordingly.

#### BAND MAP SPLIT MODE

**Values:** BY CUTOFF FREQ  
**Default:** `BY CUTOFF FREQ`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter allows you to handle properly the mode of stations that are on the bandmap and are operating split. The default value allows you to tailor the CW and PHONE ranges with the BAND MAP CUTOFF FREQUENCY command.

#### BANDMAP ITEM HEIGHT

*Note: This is the legacy single-word form from the v4.01 manual. The current preferred form is **BAND MAP ITEM HEIGHT** (two words). Both are functional.*

**Values:** Integer (pixels, default 17)  
**Default:** `17`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Height of item in the band map window. This is the legacy form; see BAND MAP ITEM HEIGHT for the current percentage-based form.

#### BANDMAP ITEM WIDTH

*Note: This is the legacy single-word form from the v4.01 manual. The current preferred form is **BAND MAP ITEM WIDTH** (two words). Both are functional.*

**Values:** Integer (pixels, default 139)  
**Default:** `139`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Width of item in the band map window. This is the legacy form; see BAND MAP ITEM WIDTH for the current percentage-based form.

#### BEEP ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When set to FALSE, all beeps generated on the PC speaker by TR4W are disabled.

#### BEEP EVERY 10 QSOS

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When set to TRUE, a short beep will be generated every tenth QSO. This is useful when entering a log by hand after the contest to make sure that you havent skipped any contacts.

#### BOLD FONT

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Set bold font in program windows.

#### BROADCAST ALL PACKET DATA

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is set to TRUE and you are using a multi network, all data coming from the TNC are sent to all the computers in the network, where the packet information is viewable with the ctrl-B command. Commands may also be sent from any computer on the network to the TNC. Beware that data are not sent to the TNC until <Enter> is pressed.

### C

#### CALL WINDOW SHOW ALL SPOTS

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, as you tune in S&P Mode, all calls that TR4W knows about will appear in the Call Window even if they do not appear in the bandmap. For example, if you have BAND MAP DUPE DISPLAY set to FALSE, dupes will not appear in the bandmap, but they still appear in the Call Window if CALL WINDOW SHOW ALL SPOTS is TRUE.

#### CALLSIGN UPDATE ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** When this parameter is set to TRUE, TR4W will parse the Exchange Window looking for callsigns; if it finds one, the program will act exactly as if the call had been changed in the Call Window. You must type in the complete call, and spaces must both precede and follow it. If this parameter is TRUE, ctrl-U will send the call in the Exchange Window (otherwise it sends the call in the Call Window).

#### CATEGORY-ASSISTED

**Values:** NON-ASSISTED  
**Default:** `NON-ASSISTED`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Used to generate Cabrillo file and for posting score to on-line score systems.

#### CATEGORY-BAND

**Values:** ALL  
**Default:** `ALL`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Used to generate Cabrillo file and for posting score to on-line score systems.

#### CATEGORY-MODE

**Values:** CW  
**Default:** `CW`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Used to generate Cabrillo file and for posting score to on-line score systems.

#### CATEGORY-OPERATOR

**Values:** SINGLE-OP  
**Default:** `SINGLE-OP`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Used to generate Cabrillo file and for posting score to on-line score systems.

#### CATEGORY-POWER

**Values:** HIGH  
**Default:** `HIGH`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Used to generate Cabrillo file and for posting score to on-line score systems.

#### CATEGORY-TRANSMITTER

**Values:** ONE  
**Default:** `ONE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Used to generate Cabrillo file and for posting score to on-line score systems.

#### CHECK LOG FILE SIZE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, TR4W will check the size of the log *.trw file to ensure it is the proper size for the number of contacts. This feature can alert you to a disk failure and prevent you from losing too much data. If this error occurs, you should stop the program, back up the files you have to a floppy, run a disk utility to see if you can recover any lost data, and then reboot your computer.

#### CLEAR DUPE SHEET

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Program will clear the dupesheet when this parameter is set to TRUE in a *.CFG file that is executed with the ctrl-V command. TR4W does nothing if the command is found in the *.CFG file during the start-up process.

#### CODE SPEED

**Values:** Integer (WPM)  
**Default:** `35`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Use this command to set the CW speed at which TR4W will start. While the program is running, you can use the alt-S command to set a new speed or use the Page-Up/Page-Down keys to change the code speed in increments of CW SPEED INCREMENT, which is 3 WPM by default. The changes instantly affect any CW being sent.

#### COLUMN DUPESHEET ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter controls the format of the visible dupesheet when it is displayed in VGA mode below the normal operating screen. When TRUE, TR4W will place each of the ten numerical call districts in its own column. This makes it easier to find a specific call quickly. If two columns each contain more than 25 calls, the display of the dupesheet reverts to its normal mode.

#### COMPLETE CALLSIGN MASK

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** A string defines a mask call, which will be inserted into the input box when you hit function key programmed with the command <03>COMPLETECALL<04>.

#### COMPUTER ID

**Values:** A to Z, or none  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: A to Z, or none. When the COMPUTER ID is set to a letter, that letter will be printed just after the QSO number in the log sheet. There is a command in POST that can be used to separate the logs by COMPUTER ID, which can be useful in multi-multi environments.

#### COMPUTER NAME

**Values:** New  
**Default:** `New`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The name of the computer in the TR4W network. The name will be displayed in the window "Network".

#### CONFIRM EDIT CHANGES

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter determines whether you are asked if you want to save the changes made after editing one of your five most recent QSOs (i.e., the QSOs in the editable log) using the alt-E command. Normally, TR4W will ask you whether you want to save changes before updating the LOG.TMP file. To stop TR4W from asking this question, set this parameter to FALSE.

#### CONNECTION AT STARTUP

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If the value is TRUE and if "DX-Cluster" window is opened the program will try to connect to telnet cluster at startup.

#### CONNECTION COMMAND

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Command determines the string that will be sent to telnet DX-cluster at connection.

#### CONTACTS PER PAGE

**Values:** Integer (contacts per page)  
**Default:** `50`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This controls the number of contacts printed on each page of the log.

#### CONTEST

**Values:** DUMMY CONTEST  
**Default:** `DUMMY CONTEST`  
**Stored in:** CONTEST.CFG  
**Changed by:** Statement  
**Description:** The CONTEST statement tells TR4W which contest you are going to operate.

#### CONTEST NAME

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Statement  
**Description:** This parameter specifies the name of the contest. TR4W adds your call and the year to generate the CONTEST TITLE.

#### CONTEST TITLE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Statement  
**Description:** The CONTEST TITLE is displayed at the top of the screen and in the header of the log pages.

#### COUNT DOMESTIC COUNTRIES

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Setting this parameter to TRUE causes TR4W to include domestic QSOs in the count of DX countries. (This is in addition to any domestic multiplier that the QSO might accrue.)

#### COUNTRY INFORMATION FILE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command allows you to specify a file that has up to five lines of text associated with a country (countries are defined by the CTY.DAT file). The text will be displayed in the editable log window when you work the station. The file format consists of the country ID character (as used in the CTY.DAT file) on the first line, followed by up to five lines of text. A blank line indicates the end of the data and can be followed by the next country ID. There is no limit to the file size or to the number of countries.

#### CUSTOM CARET

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If the value is TRUE in the callsign and exchange windows of the main window will be created rectangular carriage.

#### CUSTOM INITIAL EXCHANGE STRING

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This string defines how your initial exchange will be constructed if you set INITIAL EXCHANGE to the value CUSTOM. You may select any number of the following fields, and put them in any order: CHECK, CQZONE, FOC, GRID, ITUZONE, NAME, OLDCALL, QTH, SECTION, TENTEN, USER1, USER2, USER3, USER4 and USER5.

#### CUSTOM USER STRING

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This string defines how your user info will be shown if you set USER INFO SHOWN to the value CUSTOM. You may select any number of the following fields, and put them in any order: CHECK, CQZONE, FOC, GRID, ITUZONE, NAME, OLDCALL, QTH, SECTION, TENTEN, USER1, USER2, USER3, USER4 and USER5.

#### CW ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is FALSE, the computer is prevented from sending any CW, except CW sent from the paddle.

#### CW SPEED FROM DATABASE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is true, TR4W will look in the TRMASTER database for a CW Speed entry for the callsign you are working. If it finds one, it will send the CQ EXCHANGE at that speed. The CW speed will return to the previous value when sending the QSL MESSAGE or a new CQ (if the QSO is aborted).

#### CW SPEED INCREMENT

**Values:** Integer (WPM per Page Up/Down keypress)  
**Default:** `3`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The number of WPM by which the code speed changes when Page Up or Page Down is pressed. Default is 3 WPM.

#### CW TONE

**Values:** 700  
**Default:** `700`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The computer can send the CW over its speaker for the purpose of monitoring the transmission. This command allows you to select the pitch of that CW. Setting the value to zero disables sending the CW to the speaker (but the rig will still be keyed). The PADDLE MONITOR TONE command separately controls the tone frequency of CW sent with the paddle.

### D

#### DE ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This determines whether DE is sent before your callsign when using the F1 key in S&P Mode. If you dont want the program to put DE in front of your call (which is the case for most operators), set this flag to FALSE.

#### DEBUG LOG LEVEL

**[NEW since v4.01]**

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Normally set to NONE. Support may request the following options: NONE, FATAL, ERROR, WARN, INFO, DEBUG, and TRACE. Check TR4W directory for file named tr4w.log

#### DIGITAL MODE ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, you can select DIG as a mode when using the alt-M command. DIG is treated as a distinct mode, separate from CW and SSB. This feature is intended to allow you to log digital QSOs made during the ARRL Field Day.

#### DISPLAY REFRESH

**[NEW since v4.01]**

**Values:** Integer (1–10)  
**Default:** `1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Number of spots buffered in range of (1-10) before a screen refresh occurs. This reduces screen blinking but also reduces accuracy of spots as the spots buffer and screen display can get out of sync. When buffering spots, it is important to select spots as close to time of screen refresh as possible.

#### DISTANCE MODE

**Values:** KM  
**Default:** `KM`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter controls the display of the distance to the station you are working. The distance is shown along with the beam headings. The value of the distance depends on the value of RADIUS OF EARTH.

#### DIT DAH RATIO

**Values:** 3  
**Default:** `3`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Ratio dit/dah in CW.

#### DOMESTIC FILENAME

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command allows you to specify the name of the domestic multiplier file that will be used by the program. This is normally determined by TR4W automatically when you specify a certain contest with the CONTEST parameter. However, if you are creating your own domestic multiplier file and want the program to use yours instead, you can use this command. Make sure you also set the DOMESTIC MULTIPLIER parameter to the value DOMESTIC FILE, so that TR4W will know to look for a file.

#### DOMESTIC MULTIPLIER

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter defines which type of domestic multiplier the program will use.

#### DUPE CHECK SOUND

**Values:** DUPE BEEP  
**Default:** `DUPE BEEP`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When performing a dupe check with the space bar, TR4W will normally generate a beep if the station is a dupe. However, you can change the program to be silent, or to use the fanfare sound instead.

#### DUPE SHEET AUTO RESET

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE the program will automatically reset dupe sheet after each tour in multi-tours contests.

#### DVK ENABLE

**[NEW since v4.01]**

*Note: This parameter was named **DVP ENABLE** in the v4.01 manual. Both names refer to the same function; the DVK prefix is the current standard.*

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command determines whether the DVK is enabled.

#### DVK PATH

**[NEW since v4.01]**

*Note: This parameter was named **DVP PATH** in the v4.01 manual.*

**Values:** DVK  
**Default:** `DVK`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Configuration statement for DVK PATH.

#### DVK RECORDER

**[NEW since v4.01]**

*Note: This parameter was named **DVP RECORDER** in the v4.01 manual.*

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Configuration statement for DVK RECORDER.

#### DX MULTIPLIER

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command determines which type of DX multiplier the program will use.

### E

#### ESCAPE EXITS SEARCH AND POUNCE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, pressing <Esc> when in S&P Mode causes TR4W to revert to CQ Mode. When the parameter is FALSE, the only way to revert to CQ Mode is to press shift-Tab. However, the FALSE setting is ignored if you have a call ready for a QSO on the other rig. This allows you to abort a second-radio QSO with <Esc> even if this parameter is FALSE.

#### EXCHANGE MEMORY ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter allows you to control whether the TR4W exchange memory is used. The exchange memory is useful when working the same station on different bands or modes, and when the exchange contains either a class (e.g., ARRL Field Day), power (ARRL DX), age (All Asian), name, ITU Society name (IARU), zone, or Domestic QTH. If you have worked the station before in the contest, the constant information will appear without you having to re-enter it. Please note that this information is lost if you stop TR4W and the *.RST file is deleted.

#### EXCHANGE RECEIVED

**Values:** UNKNOWN  
**Default:** `UNKNOWN`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** This parameter tells TR4W what kind of exchange data to expect. It is normally controlled by the CONTEST statement in the.*.CFG file.

#### EXTERNAl LOGGER

**[NEW since v4.01]**

**Values:** Any valid value  
**Default:** `None`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The external logger type (currently DXKeeper, ACLog and HRD but ACLog andHRD are not yet implemented)

#### EXTERNAl LOGGER ADDRESS

**[NEW since v4.01]**

**Values:** IPv4 address  
**Default:** `127.0.0.1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** IP address of the external logger computer

#### EXTERNAl LOGGER ENABLED

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If TRUE, then contacts arer sent directly to the external logging program via a TCP/IP interface. Note loggers that use the N1MM UDP COntactInfo messages, can be used by just enabling UDP Broadcasts for the Contact (see below).

#### EXTERNAl LOGGER PORT

**[NEW since v4.01]**

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** TCP/IP port number used to connect to the external logger socket

### F

#### FARNSWORTH ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When slowing down the CW speed, it is often desirable to increase the space between letters. Turning on FARNSWORTH ENABLE will increase the spaces between letters exponentially as your speed decreases below the value of FARNSWORTH SPEED (default is 25 WPM). You can control this parameter dynamically while sending a CW message.

#### FARNSWORTH SPEED

**Values:** Integer (WPM)  
**Default:** `25`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Integer (WPM). Controls the CW speed at which the Farnsworth effect starts. As you decrease the code speed below this value, there will be exponentially more space added between characters. For increased Farnsworth effect at very slow speeds, increase the value of FARNSWORTH SPEED. You can also control this parameter dynamically within CW messages.

#### FLOPPY FILE SAVE FREQUENCY

**Values:** Integer (# of contacts)  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Integer (# of contacts). This command allows you to control how frequently TR4W saves the current log to another file. A value of 0 (which is the default) disables this feature.

#### FLOPPY FILE SAVE NAME

**Values:** C:\LOGBACK.TRW  
**Default:** `C:\LOGBACK.TRW`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command allows you to backup the *.TRW file periodically throughout the contest to another disk drive. To enable this fetaure, set the FLOPPY FILE SAVE FREQUENCY equal to the number of contacts you wish to make between backups. The name of the file to which the backup will be made is controlled by the FLOPPY FILE SAVE NAME command. The names of these commands are misleading: you can make backups to any drive; you can even make backups to the current working directory as long as the name of the backup file is something different from *.TRW.

#### FONT SIZE

**[NEW since v4.01]**

**Values:** 0 to 2  
**Default:** `2`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Adjust some font sizes down to '0' and upto '2'. This may affect other windows, like bandmap (See Band Map Size setting)

#### FOOT SWITCH MODE

**Values:** DISABLED  
**Default:** `DISABLED`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command determines what happens when you press a foot switch that is connected to pin 15 of the port specified by the FOOT SWITCH PORT command.

#### FOOT SWITCH PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Specifies the parallel or serial port to which the foot switch is connected. Use with FOOT SWITCH MODE.

#### FREQUENCY ADDER RADIO ONE

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Offset in Hz added to the frequency reported by Radio One. Useful to compensate for radios that report the carrier frequency rather than the suppressed-carrier frequency, or for other calibration offsets.

#### FREQUENCY ADDER RADIO TWO

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Offset in Hz added to the frequency reported by Radio Two. See FREQUENCY ADDER RADIO ONE.

#### FREQUENCY MEMORY

**Values:** Frequency (kHz)  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Frequency (kHz). When TR4W first switches to a band/mode, it has a frequency that it will go to as a default. Use this command if you would like to change the default value. Use this command once per band that you would like to change. If you are specifying a frequency that might be processed as a CW frequency but which you want to be used as an SSB frequency, put SSB in front of it (e.g.:FREQUENCY MEMORY = SSB 7050). Note that these defaults will be updated with actual frequencies used for later band/mode changes if you set FREQUENCY MEMORY ENABLE to TRUE.

#### FREQUENCY MEMORY ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When set to TRUE, this parameter will enable the frequency memory. This means that you will return to the frequency you were last using when returning to a band (even with the other radio).

#### FREQUENCY POLL RATE

**Values:** Integer 10 to 1000 (msec)  
**Default:** `10`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Integer 10 to 1000 (msec). This command tells TR4W how frequently to poll the rig for a new frequency. The value is in milliseconds, and the allowed values are in the range 10 to 1000.

### G

#### GRID MAP CENTER

**Values:** Four- or six-character grid reference  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Four- or six-character grid reference. This parameter will set the centre of a grid map that will show you at a glance the grids you have worked. The grid map will be displayed in VGA mode (if available). The ctrl-Left and ctrl-Right keys may be used to move the grid map sideways. (There is no way to move the grid map vertically.)

### H

#### HAMLIB PATH

**[NEW since v4.01]**

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This is the location of the HamLib rigctld executable and its associated DLL (libhamlib-4.dll)

#### HAMLIB RIGCTLD IP ADDRESS

**[NEW since v4.01]**

**Values:** IPv4 address  
**Default:** `127.0.0.1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** TR4W connects to rigctld via a TCP/IP socket. This is the IP address of the computer where rigctld is running. This will normally always be 127.0.0.1 but the option is here for special cases where the hamlib is running on a different computer.

#### HAMLIB RIGCTLD PORT

**[NEW since v4.01]**

**Values:** 4532  
**Default:** `4532`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** TR4W connects to rigctld via a TCP/IP socket. This is the socket that rigctld where listens for connections. The default in rigctld is 4532.

#### HAMLIB RIGCTLD RUN AT STARTUP

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This tells TR4W to launch the rigctld process when TR4W starts up and to shut it down when TR4W closes. In some case, one may want to use rigctld that was started previously. This should always be TRUE unless you have a very specific case and are well aware of what you are doing.This tells TR4W to launch the rigctld process when TR4W starts up and to shut it down when TR4W closes. In some case, one may want to use rigctld that was started previously. This should always be TRUE unless you have a very specific case and are well aware of what you are doing.

#### HAND LOG MODE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** When TRUE, TR4W operates in hand-log mode, where QSOs are entered manually without requiring a connected radio.

#### HF BAND ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** This parameter enables the HF bands below 30 MHz. It is automatically set to FALSE when you select a VHF contest.

#### HOUR DISPLAY

**Values:** THIS HOUR, LAST SIXTY MINUTES or BAND CHANGES  
**Default:** `THIS HOUR`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: THIS HOUR, LAST SIXTY MINUTES or BAND CHANGES. This parameter determines how the hour rate display works. In the THIS HOUR mode, it shows the number of QSOs made during the current hour (starting at 15:00, for example). In the LAST SIXTY MINUTES, it shows the number of contacts made during the last 60 minutes. The BAND CHANGES mode will count how many band changes have been made since the current hour began.

### I

#### IE SWITCH

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If TRUE, only spots matched to active InitialExhange and TRMaster File will display to BandMap.

#### IN BAND LOCKOUT

**[NEW since v4.01]**

**Values:** True/False  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** values:True/False. Default of TRUE prevents Band Map selection that would place both radios on a single band.

#### INCLUDE F-KEY NUMBER

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, the function key number is prepended to the CW message when a function key is pressed. This can be useful for debugging message programming.

#### INCREMENT TIME ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Determines whether the "increment time function" using Alt-1 to Alt-0 is enabled. If this flag is set to TRUE, the alt-1 to alt-0 keys will increment the time by 1 to 10 minutes respectively. This function can be useful when entering a log by hand after the contest.

#### INITIAL EXCHANGE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** This parameter controls the generation of an initial exchange based upon the callsign. All information except the zone must come from the TRMASTER.DTA database. The zone may come from the database, or if not found there, will be calculated based upon the callsign and the information found in the CTY.DAT country file. If this parameter is set to CUSTOM, your initial exchange will be built using the CUSTOM INITIAL EXCHANGE STRING parameter. This allows you to choose multiple data fields and place them in any order. You can program initial exchanges using the file specified by the INITIAL EXCHANGE FILENAME parameter. Initial exchanges can also come from the initial exchange memory if you have already worked the station once in the contest.

#### INITIAL EXCHANGE CURSOR POS

**Values:** AT START or AT END  
**Default:** `AT END`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Values: AT START or AT END. When an initial exchange is inserted into the Exchange Window, this command controls whether the cursor is placed at the start or at the end of the exchange.

#### INITIAL EXCHANGE FILENAME

**Values:** INITIAL.EX  
**Default:** `INITIAL.EX`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** This parameter allows you to specify the name of the initial exchange file. This file is used by TR4W to determine initial exchanges for the callsigns included in the file. The calls will also be used in the partial call list. The format for the file is: callsign, followed by a space, and then the initial exchange information as you want it to appear in the Exchange Window.

#### INITIAL EXCHANGE OVERWRITE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** If this parameter is TRUE, then pressing any key after an initial exchange has been entered into the Exchange Window by TR4W will cause the exchange to be erased, allowing you to insert a complete exchange manually.

#### INSERT MODE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command allows you to define the initial state of the insert mode, which controls whether characters are overwritten or inserted when editing a callsign or exchange. You can toggle the insert mode while TR4W is running with ctrl-V or the INSERT key.

#### INTERCOM FILE ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, all messages sent between computers during the contest will be logged to the file INTERCOM.TXT.

### K

#### KEYER RADIO ONE OUTPUT PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** These commands select which computer port is used for the CW and PTT outputs. You may specify serial ports in the range 1 to 4, and parallel ports in the range 1 to 3. When specifying a serial port for CPU keying, you can add the word INVERT to the port name (e.g., SERIAL 1 INVERT). This will invert the CW and PTT signals. This simplifies the interface to a radio which uses inverted signalling. Replace the NPN transistors shown in Appendix B with PNP transistors. Use clamp diodes to prevent the base from going positive.

#### KEYER RADIO TWO OUTPUT PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** These commands select which computer port is used for the CW and PTT outputs. You may specify serial ports in the range 1 to 4, and parallel ports in the range 1 to 3. When specifying a serial port for CPU keying, you can add the word INVERT to the port name (e.g., SERIAL 1 INVERT). This will invert the CW and PTT signals. This simplifies the interface to a radio which uses inverted signalling. Replace the NPN transistors shown in Appendix B with PNP transistors. Use clamp diodes to prevent the base from going positive.

#### KEYPAD CW MEMORIES

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, the keys 0 to 9 on the keypad will send CQ MEMORIES ctrl-F1 to ctrl-F10 respectively.

### L

#### LATEST CONFIG FILE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Stores the path of the most recently used configuration file, allowing TR4W to reload it on next startup.

#### LEADING ZERO CHARACTER

**Values:** T  
**Default:** `T`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter allows you to customize the character used as a leading zero when generating serial numbers and LEADING ZEROS has a value greater than zero. Normally, the character is T. However, you might prefer the number 0 or the letter O. If you use the ctrl-J menu to access this parameter, it will let you cycle among those three characters.

#### LEADING ZEROS

**Values:** 3  
**Default:** `3`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you want your serial number to be a certain length by adding leading zeros, you can specify the length with this command. A value of zero disables the addition of any leading zeros. You can set the character used for leading zeros with the LEADING ZERO CHARACTER command.

#### LEAVE CURSOR IN CALL WINDOW

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, the cursor will remain in the Call Window instead of moving automatically to the Exchange Window during the QSO process. Some people prefer this mode in contests where a zone is displayed as the initial exchange and you rarely need to change it.

#### LITERAL DOMESTIC QTH

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Normally, TR4W will filter the domestic QTH that you type, and log the QTH as shown in the domestic file. If you would rather log exactly what you type, set this parameter to TRUE.

#### LOG FREQUENCY ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, the serial number will be replaced with the frequency of the QSO (without the leading Megahertz part of the value). The band and mode will still be written at the start of the log entry. This feature is only useful if you have an interfaced radio.

#### LOG RS SENT

**Values:** 59  
**Default:** `59`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The outbound signal report that appears in your log can be changed from the default of 59 or 599. Note that the [ character in your CW exchange allows you to enter the strength of the RST transmitted, and this value will be placed in your log instead of the default.

#### LOG RST SENT

**Values:** 599  
**Default:** `599`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The outbound signal report that appears in your log can be changed from the default of 59 or 599. Note that the [ character in your CW exchange allows you to enter the strength of the RST transmitted, and this value will be placed in your log instead of the default.

#### LOG SUB TITLE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Use this command if you want a subtitle to appear at the top of each printed log page.

#### LOG WITH SINGLE ENTER

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If this parameter is TRUE, the QSO will be logged as soon as you press the initial <Enter> (to send the exchange). In other words, it behaves as if you have pressed <Enter> followed by ctrl-Enter.

#### LOOK FOR RST SENT

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, a transmitted RST may be entered into the Exchange Window by preceding it with S. For example, typing S57 would place 57 into the log as the transmitted exchange for this QSO.

#### LPT1 BASE ADDRESS

**Values:** 888  
**Default:** `888`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The base address of parallel port LPT1 (PARALLEL 1).

#### LPT2 BASE ADDRESS

**Values:** 632  
**Default:** `632`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The base address of parallel port LPT2 (PARALLEL 2).

#### LPT3 BASE ADDRESS

**Values:** 956  
**Default:** `956`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The base address of parallel port LPT3 (PARALLEL 3).

### M

#### MAIN CALLSIGN

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Sets the main callsign used for network identification when MY CALL is not yet set. Normally MY CALL takes precedence.

#### MAIN FONT

**Values:** Arial  
**Default:** `Arial`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The command specifies the name of the font to be used when displaying the information in the main program window.

#### MESSAGE ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command determines whether the various messages located in the alt-P menu are sent. If you disable them by setting this parameter to FALSE, messages such as the CQ EXCHANGE and QSL MESSAGE will not be sent. This command would be used if you want to send these messages manually.

#### MINITOUR DURATION

**Values:** integer from 5 to 60  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Value: integer from 5 to 60. Specifies in minutes tour duration in multi-tours contests.

#### MISSINGCALLSIGNS FILE ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, TR4W generates a file listing callsigns that were in your initial exchange file but were not worked during the contest. Useful for follow-up after the contest.

#### MMTTY ENGINE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Specifies the path to the MMTTY engine DLL used for RTTY decoding. TR4W integrates MMTTY for digital mode operation.

#### MODE

**[NEW since v4.01]**

**Values:** CW, SSB, or DIGI  
**Default:** `CW`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** You can use this command to select the mode in which TR4W will start when no QSOs have been made. Normally, you would just use alt-M to select the desired mode.

#### MP3 PATH

**Values:** MP3  
**Default:** `MP3`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The directory where the MP3 files will be saved. By default this is [tr4w_directory][contest_directory][mp3] folder.

#### MP3 PLAYER

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Player to be used for MP3 files playback.

#### MP3 RECORDER BITRATE

**Values:** Integer (kbps)  
**Default:** `16`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** MP3 recorder bitrate.

#### MP3 RECORDER DURATION

**Values:** EACH QSO  
**Default:** `EACH QSO`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Controls when MP3 recording segments are split. Default EACH QSO creates a new file for each QSO.

#### MP3 RECORDER ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If the value is TRUE MP3 recording starts immediately after opening the "MP3 Recorder" window.

#### MULT BY BAND

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** These commands determine whether multipliers can be counted again on different bands or modes. These parameters are configured when the CONTEST statement is executed and normally do not require any changes.

#### MULT BY MODE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** These commands determine whether multipliers can be counted again on different bands or modes. These parameters are configured when the CONTEST statement is executed and normally do not require any changes.

#### MULT REPORT MINIMUM BANDS

**Values:** Integer in range 2 to 4  
**Default:** `4`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Integer in range 2 to 4. These commands are synonymous. When executing the ctrl-O command, you will be shown DX multipliers that you have worked on a certain number, but not all, bands. This parameter sets the minimum number of bands on which the country must have been worked in order to appear on this report.

#### MULTI INFO MESSAGE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you are using a computer network for a multi operation, this command will determine whether all QSOs are passed around the network, or only those that are new multipliers.

#### MULTI MULTS ONLY

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you are using a computer network for a multi operation, this command will determine whether all QSOs are passed around the network, or only those that are new multipliers.

#### MULTIPLE BANDS

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** These commands control the ability to change bands or modes while working the contest. If you are working a single mode or single band contest, it is recommended that the corresponding flag be set to FALSE. This will prevent you from changing band or mode accidentally during the contest. Before you make your first QSO, you will be able to set the band and mode regardless of the value of these parameters.

#### MULTIPLE MODES

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** These commands control the ability to change bands or modes while working the contest. If you are working a single mode or single band contest, it is recommended that the corresponding flag be set to FALSE. This will prevent you from changing band or mode accidentally during the contest. Before you make your first QSO, you will be able to set the band and mode regardless of the value of these parameters.

#### MY CALL

**Values:** Your callsign  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Your callsign. This must be the first statement of your *.CFG file. You should include any portable designation. The ctrl-J menu allows you to view the value of MY CALL, but not to edit it.

#### MY CHECK

**Values:** Any string  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any string. This command is mandatory when operating the Sweepstakes contest. If CONTEST is set to SWEEPSTAKES, TR4W will prompt you for this value if it is not already set.

#### MY CONTINENT

**Values:** AF, AS, EU, NA, OC or SA  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: AF, AS, EU, NA, OC or SA. Normally, your continent is determined by your callsign. However, if you want the program to place you in a different continent, use this command. It is best to put this command before the CONTEST statement in your *.CFG file so that TR4W can configure the contest correctly. The ctrl-J menu allows you to view the value of MY CONTINENT, but not to dit it.

#### MY COUNTRY

**Values:** Any valid country ID  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any valid country ID. Normally, your country is determined by your callsign. However, if you want the program to place you in a different country, use this command. It is best to put this command before the CONTEST statement in your *.CFG file so that TR4W can configure the contest correctly. The ctrl-J menu allows you to view the value of MY COUNTRY, but not to edit it.

#### MY FD CLASS

**Values:** Any valid ARRL Field Day class  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any valid ARRL Field Day class. This is used to set your station class for ARRL Field Day (e.g., 1A). If you are operating the Field Day, TR4W will prompt you for this value if it is not already set

#### MY GRID

**Values:** Four- or six-character grid identifier  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Four- or six-character grid identifier. This parameter identifies the grid from which you are operating. This is used to generate beam heading from your location. It is also used to determine QSO points when using a QSO point method that computes points based upon distance. Use GRID MAP CENTER to set separately the center of the grid map.

#### MY IOTA

**Values:** IOTA designator  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: IOTA designator. This is used to set the IOTA identifier of the island from which you are operating (e.g., EU-006).

#### MY NAME

**Values:** Any string  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any string. Use this command before the CONTEST statement if you are operating a contest that uses your name as part of the exchange. In contests where the exchange includes the name received in the prior QSO (using the special CW character (), TR4W will use this value as the name that is sent in the first QSO.

#### MY POSTAL CODE

**Values:** Any string  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any string. Used in the RSGB ROPOCO (Rotating Post Code) contest as the postcode sent in the first QSO.

#### MY PREC

**Values:** A, B, M, Q, S or U  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: A, B, M, Q, S or U. This command is mandatory when operating Sweepstakes. If you are operating Sweepstakes, TR4W will prompt you for this value if it is not already set.

#### MY QTH

**Values:** Any string  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any string. This is a synonym for MY STATE.

#### MY SECTION

**Values:** Any string  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any string. This is mandatory when operating Sweepstakes or ARRL Field Day. If your chosen contest requires this information, TR4W will prompt you for this value if it is not already set.

#### MY STATE

**Values:** Any string  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any string. In some of the contests where a state or province is part of the exchange, TR4W will automatically configure the CW messages to include your location. This command allows you to tell the program what state (or province) to use in these messages. This command is also used to determine your state for various state QSO parties. Use the ordinary United States Postal Service two-letter state abbreviation to set your state. It is best to put this command before the CONTEST statement in your *.CFG file so that the information is processed correctly.

#### MY ZONE

**Values:** Integer Normally, your zone is determined by your callsign  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Integer Normally, your zone is determined by your callsign. However, if you want TR4W to place you in a different zone, use this command. It is best to put this command before the CONTEST statement in your *.CFG file, so that TR4W will configure the contest properly. However, the relationship between what happens when the contest executes the MY ZONE command and when it executes the CONTEST command is complex, and under some circumstances (for example, the IARU contest) the MY ZONE command should appear after the CONTEST command. The most common symptom of having these commands in the incorrect order is that TR4W will score the contest as if you were in a different zone from the one in which you are actually located. If you see that TR4W does not seem to be scoring the contest properly, you should try switching

### N

#### NAME FLAG ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, an asterisk is shown in the log when you make a QSO with a station whose name is known.

#### NET STATUS UPDATE INTERVAL

**Values:** 5000  
**Default:** `5000`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Time interval in milliseconds between network status updates in a multi-computer TR4W network. Default is 5000 ms (5 seconds).

#### NO BORDER

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, removes the window border from the main TR4W window for a cleaner display.

#### NO CAPTION

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If the value is TRUE after startup all windows except the main will not have a title.

#### NO COLUMN HEADER

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, suppresses the column header row in the log display.

#### NO LOG

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you want to disable a computer on the network from logging any QSOs, set this parameter to TRUE.

#### NO POLL DURING PTT

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, TR4W will not poll the radio for frequency information during the time the PTT signal is active.

### O

#### ORION PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command is used to select a serial port on which to communicate with an Orion rotator control. To send the rotator to the direction for the country of a callsign in the Call Window, use the ctrl-P command Rotator control.

### P

#### PADDLE MONITOR TONE

**Values:** 700  
**Default:** `700`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The computer speaker monitor is normally used when you send with a paddle connected to the parallel port. This command controls the frequency of the generated sidetone. A value of zero disables the tone.

#### PADDLE PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Specifies the port used for the hardware CW paddle. Use PARALLEL 1, PARALLEL 2, or PARALLEL 3 for a parallel port paddle.

#### PADDLE PTT HOLD COUNT

**Values:** Integer (dit counts)  
**Default:** `13`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command controls the delay between when you stop sending CW with the paddle and when the PTT is released. The delay is measured in dit counts.

#### PADDLE SPEED

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command Controls the speed of CW sent with the paddle. A value of zero causes the paddle to send at the same speed as TR4W.

#### PARTIAL CALL ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command allows you to control the partial call function. This is a separate feature from the super check partial (which uses the TRMASTER.DTA database). The callsigns used by the partial call function come from the dupesheet and initial exchange file. When this function is enabled, partial calls will be shown on the bottom of the screen after the second character of a call has been typed into the Call Window. A partial call is defined to be any call that starts with the same letters as those in the Call Window. The WILDCARD PARTIALS parameter determines whether the partial call must appear at the start of

#### POLL RADIO ONE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, TR4W polls Radio One for frequency information at the rate set by FREQUENCY POLL RATE.

#### POLL RADIO TWO

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, TR4W polls Radio Two for frequency information at the rate set by FREQUENCY POLL RATE.

#### POSSIBLE CALL ACCEPT KEY

**Values:** Any character  
**Default:** `;`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The key that accepts (copies to Call Window) the highlighted entry from the possible-calls list.

#### POSSIBLE CALL LEFT KEY

**Values:** Any character  
**Default:** `,`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The key that moves the cursor left in the possible-calls list.

#### POSSIBLE CALL MODE

**Values:** NAMES or ALL  
**Default:** `NAMES`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: NAMES or ALL. The possible calls that come from the TRMASTER.DTA file can either come from all of the calls or only those with names associated with them. When set to NAMES, the operation is identical to older versions of TR4W which used the name database for possible calls.

#### POSSIBLE CALL RIGHT KEY

**Values:** Any character  
**Default:** `.`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any character. When you are using the PARTIAL CALL ENABLE or the POSSIBLE CALLS feature, you are shown a list of calls in the bottom of the operating screen. The first call shown will have a cursor around it (like this: <G4AMJ>). You can transfer the callsign with the cursor around it to the Call Window with the POSSIBLE CALL ACCEPT KEY. You can move the cursor to the left and the right with the POSSIBLE CALL LEFT KEY and the POSSIBLE CALL RIGHT KEY.

#### POSSIBLE CALLS

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, the possible call feature is enabled. This causes TR4W to display similar calls from the TRMASTER.DTA database and from your dupesheet when you are working a new station.

#### PREFIX MULTIPLIER

**Values:** NONE or PREFIX  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: NONE or PREFIX. This command instructs TR4W how to handle the prefix multiplier. It is normally set by the CONTEST statement in the file *.CFG.

#### PTT ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command controls whether the PTT signal is active. The PTT signal is intended to be used to turn on your transmitter just before a CW message starts and to turn it off as soon as the message being sent has concluded. If you are using break-in (QSK), you should disable this signal.

#### PTT LOCKOUT

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Ñommand determines whether or not to use the PTT lockout in networked mode.

#### PTT TURN ON DELAY

**Values:** Integer (× 1.7 ms, 0=disabled)  
**Default:** `15`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter controls the amount of time that elapses between the assertion of the PTT signal and the start of the first transmitted CW character. The value is multiplied by 1.7 milliseconds. A value of zero disables the feature.

#### PTT VIA COMMANDS

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Send PTT command to rig via CAT interface.

### Q

#### QSL MODE

**Values:** STANDARD, QSL AND LOG, or QSL BUT NO LOG  
**Default:** `STANDARD`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: STANDARD, QSL AND LOG, or QSL BUT NO LOG. This command can be used to change the criteria used to QSL an exchange and to log it when you are in CQ Mode. Normally, TR4W requires the complete exchange to be entered before you can QSL and log the contact. However, if you select QSL BUT NO LOG, the QSL message will be sent even if the exchange information is not completed, but you need to finish entering the exchange and hit <Enter> again before it will be logged. QSL AND LOG will totally eliminate any syntax checking on the exchange and log whatever you have entered. This mode is NOT recommended in normal operations.

#### QSO BY BAND

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** These parameters determine whether QSOs can be counted again if they occur on different bands or modes. The parameters are set up automatically when the CONTEST statement in your *.CFG file is executed, and normally do not require any changes.

#### QSO BY MODE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** These parameters determine whether QSOs can be counted again if they occur on different bands or modes. The parameters are set up automatically when the CONTEST statement in your *.CFG file is executed, and normally do not require any changes.

#### QSO NUMBER BY BAND

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When set to TRUE, the QSO numbers that are displayed on the screen, those that are sent in a CW message with the # character, and those shown in the log will be calculated from the total number of contacts on the active band. This is useful in a multi-transmitter situation where QSO numbers are being sent (e.g., the CQ WPX contest).

#### QSO POINT METHOD

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Controls how QSO points are calculated. Set automatically by the CONTEST statement. Values include NONE, STANDARD, and contest-specific methods.

#### QSO POINTS DOMESTIC CW

**Values:** -1  
**Default:** `-1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** These parameters allow you to control the QSO point values for the class of QSOs indicated. These will over-ride any existing QSO point method for the contacts in the category indicated.

#### QSO POINTS DOMESTIC PHONE

**Values:** -1  
**Default:** `-1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** These parameters allow you to control the QSO point values for the class of QSOs indicated. These will over-ride any existing QSO point method for the contacts in the category indicated.

#### QSO POINTS DX CW

**Values:** -1  
**Default:** `-1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** These parameters allow you to control the QSO point values for the class of QSOs indicated. These will over-ride any existing QSO point method for the contacts in the category indicated.

#### QSO POINTS DX PHONE

**Values:** -1  
**Default:** `-1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** These parameters allow you to control the QSO point values for the class of QSOs indicated. These will over-ride any existing QSO point method for the contacts in the category indicated.

#### QSX ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter determines whether QSX information is decoded from packet spots. You might want to disable this feature if you are a DX station and are not interested in split spots.

#### QTC ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This is normally turned on automatically when a WAE is being configured. When you have enabled QTCs, you will need to remember that ctrl-Q is the magic key to send (if you are not in EU) or receive (if you are in EU) QTCs. TR4W will automatically ensure that you do not send a QTC containing the call of the station to whom you are sending the QTC. On CW, both the ctrl-Enter and alt-K keys work as usual even when QTCs are being sent.

#### QTC EXTRA SPACE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, extra spaces are inserted between the elements of a QTC.

#### QTC MINUTES

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, the QTC function will send only the minutes of QTC times that are in the same hour as the time previously sent.

#### QTC QRS

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, TR4W will send QTCs with the CW. speed approximately 6% slower than the normal sending speed.

#### QUESTION MARK CHAR

**Values:** Any key  
**Default:** `?`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any key. Some keyboards require the use of a shift key to type the question mark. This command can be used to assign the ? key to another key2. This allows 2The author finds it useful to assign the = character with this command. operation without pressing the shift key, which may be inconvenient, or may change the rig frequency if your rig is interfaced to the computer.

#### QUICK QSL KEY 1

**Values:** Any key  
**Default:** `NONE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Values: Any key. When you finish a contact while running on CW, normally you press <Enter> to log the contact and send the QSL MESSAGE. If you want to send the QUICK QSL MESSAGE 1 instead, you press the QUICK QSL KEY1 instead of <Enter>.

#### QUICK QSL KEY 2

**Values:** Any key  
**Default:** `=`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Values: Any key. When you finish a contact while running on CW, normally you press <Enter> to log the contact and send the QSL MESSAGE. If you want to send the QUICK QSL MESSAGE 2 instead, you press the QUICK QSL KEY2 instead of <Enter>.

#### QZB RANDOM OFFSET ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, enables a random frequency offset for the QZB (Quiet Zone Beacon) feature.

### R

#### R150S MODE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If TRUE calculation of contriyes-multipliers will be based on R-150-S list.

#### RADIO ONE BAND OUTPUT PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Specifies the parallel port used to output band-change signals for Radio One, allowing external antenna switches or bandpass filters to be automatically switched when changing bands.

#### RADIO ONE BAUD RATE

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command controls the baud rate between the computer and the connected rigs.

#### RADIO ONE CAT DTR

**Values:** OFF  
**Default:** `OFF`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Sets the state of the DTR control line on the Radio One CAT serial port. Values: ON, OFF. Used when the radio requires a specific voltage on DTR to enable CAT communication.

#### RADIO ONE CAT RTS

**Values:** OFF  
**Default:** `OFF`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Sets the state of the RTS control line on the Radio One CAT serial port. Values: ON, OFF.

#### RADIO ONE CONTROL PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Use these commands to specify the serial port to use for each connected rig.

#### RADIO ONE CW BY CAT

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If supported by the radio, this uses the CAT commands to send CW instead of RTS or a WinKeyer. Radios known to support this are the Elecraft K3/KX3, and Icom 9100, 7700, 7800, 7850, and 7851. You can check your radio manual under the CI-V commands for command 17. If present, the radio supports this feature. Please note that Yaesu does NOT support this feature in its command set.

#### RADIO ONE CW SPEED SYNC

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When the CW speed is adjusted in the program, this sends a CAT command to the attached radio to change the speed of the internal keyer. As this goes with the CW BY CAT command, this is only implemented for Elecraft and Icom radios.

#### RADIO ONE FREQUENCY ADDER

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Synonym for FREQUENCY ADDER RADIO ONE — an Hz offset added to the displayed frequency for Radio One.

#### RADIO ONE FT1000MP CW REVERSE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you have connected a Yaesu FT100, FT817, FT847, FT857, FT897, FT920 or FT1000MP to the computer, this parameter determines whether the rig uses normal or reverse mode for CW. FALSE=CW, TRUE = CW(R).

#### RADIO ONE HAMLIB ID

**[NEW since v4.01]**

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Each different radio that HamLib controls has a unique ID. In the case where HamLib has added a new radio before TR4W has added it to the radio drop-down, this allows (using the tr4w.ini file) to set the radio ID for HamLib. Just select HamLib-Any in the radio drop-down, check the box for HamLib control and set the HAMLIB ID to the HamLib ID (obtained by entering rigctld -i) and you can talk to that radio type.

#### RADIO ONE ICOM FILTER BYTE

**Values:** 2  
**Default:** `2`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Set width of the rig`s filter. 0 - disable filter width control; 1,2,3 - Wide, Normal, Narrow filters. Applicable only for ICOM`s rigs.

#### RADIO ONE KEYER DTR

**Values:** CW  
**Default:** `CW`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When using RADIO ONE with Serial CW (real RS232 or USB), this controls the function of the DTR pin. Note by convention, DTR is typically used for CW.

#### RADIO ONE KEYER RTS

**Values:** PTT  
**Default:** `PTT`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When using RADIO ONE with Serial CW (real RS232 or USB), this controls the function of the RTS pin. Note by convention, RTS is typically used for PTT.

#### RADIO ONE KEYER STOP BITS

**[NEW since v4.01]**

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When using RADIO ONE with Serial CW (real RS232 or USB), this controls the number of stop bits used when initializing the port. This should not be necessary to set unless you have an issue. If so, try setting it to 2.

#### RADIO ONE NAME

**Values:** Any text string  
**Default:** `Radio 1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any text string.

#### RADIO ONE RECEIVER ADDRESS

**Values:** Any integer (base 10)  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any integer (base 10). These two commands allow you to specify the receiver address when connecting to an Icom or Ten-Tec rig. The rig will have a specific receiver address that TR4W needs to know in order to communicate with it. The number must be entered in base 10.

#### RADIO ONE SCORE

**[NEW since v4.01]**

*Note: The help text in the current codebase for RADIO ONE SCORE appears to be a copy of the RADIO ONE STARTUP COMMAND description. The actual function of this parameter is **per-radio score tracking** — it allows the score display to be limited to a single radio in a two-radio setup. The description below reflects the apparent intent rather than the inaccurate help text.*

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** After the radio is connected, this comamnd is sent to initialize the radio to any settings the operator wishes. This can be used to set IF SHift, default CW speed, or other commands. This only works for Kenwood, Elecraft and Yaesu radios at this time.

#### RADIO ONE STARTUP COMMAND

**[NEW since v4.01]**

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** After the radio is connected, this comamnd is sent to initialize the radio to any settings the operator wishes. This can be used to set IF SHift, default CW speed, or other commands. This only works for Kenwood, Elecraft and Yaesu radios at this time. Example: to CENTER IF Shift enter 'IS 9999;' (-without the quotes).

#### RADIO ONE TYPE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Type of radio one you have connected.

#### RADIO ONE USE HAMLIB

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This tells TR4W to use the Hamlib library for rig control. Even if the radio is normally used directly by TR4W, this exclusively uses HamLib for all radio control.

#### RADIO ONE WIDE CW FILTER

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Set width of CW filter. Actual for FT747GX, FT840, FT890, FT900, FT990, FT1000 rigs.

#### RADIO TCP SERVER PORT

**[NEW since v4.01]**

**Values:** 52002  
**Default:** `52002`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This is the port that TR4W listens for input to interact with the radio it is controlling. This implements the DXLab Commander protocol so OTHER programs may control the radio TR4W is using. Note this is NOT a connection to allow TR4W to control a radio via DXLab's Commander. This is an inbound connection mainly for WSJT-X to control TR4W's current radio.

#### RADIO TWO BAND OUTPUT PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Specifies the parallel port used to output band-change signals for Radio Two.

#### RADIO TWO BAUD RATE

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command controls the baud rate between the computer and the connected rigs.

#### RADIO TWO CAT DTR

**Values:** OFF  
**Default:** `OFF`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Sets the state of the DTR control line on the Radio Two CAT serial port. Values: ON, OFF.

#### RADIO TWO CAT RTS

**Values:** OFF  
**Default:** `OFF`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Sets the state of the RTS control line on the Radio Two CAT serial port. Values: ON, OFF.

#### RADIO TWO CONTROL PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Use these commands to specify the serial port to use for each connected rig.

#### RADIO TWO CW BY CAT

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If supported by the radio, this uses the CAT commands to send CW instead of RTS or a WinKeyer. Radios known to support this are the Elecraft K3/KX3, and Icom 9100, 7700, 7800, 7850, and 7851. You can check your radio manual under the CI-V commands for command 17. If present, the radio supports this feature. Please note that Yaesu does NOT support this feature in its command set.

#### RADIO TWO CW SPEED SYNC

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When the CW speed is adjusted in the program, this sends a CAT command to the attached radio to change the speed of the internal keyer. As this goes with the CW BY CAT command, this is only implemented for Elecraft and Icom radios.

#### RADIO TWO FREQUENCY ADDER

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Synonym for FREQUENCY ADDER RADIO TWO — an Hz offset added to the displayed frequency for Radio Two.

#### RADIO TWO FT1000MP CW REVERSE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you have connected a Yaesu FT100, FT817, FT847, FT857, FT897, FT920 or FT1000MP to the computer, this parameter determines whether the rig uses normal or reverse mode for CW. FALSE=CW, TRUE = CW(R).

#### RADIO TWO ICOM FILTER BYTE

**Values:** 2  
**Default:** `2`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Set width of the rig`s filter. 0 - disable filter width control; 1,2,3 - Wide, Normal, Narrow filters. Applicable only for ICOM`s rigs.

#### RADIO TWO KEYER DTR

**Values:** CW  
**Default:** `CW`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When using RADIO TWO with Serial CW (real RS232 or USB), this controls the function of the DTR pin. Note by convention, DTR is typically used for CW.

#### RADIO TWO KEYER RTS

**Values:** PTT  
**Default:** `PTT`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When using RADIO TWO with Serial CW (real RS232 or USB), this controls the function of the RTS pin. Note by convention, RTS is typically used for PTT.

#### RADIO TWO KEYER STOP BITS

**[NEW since v4.01]**

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When using RADIO TWO with Serial CW (real RS232 or USB), this controls the number of stop bits used when initializing the port. This should not be necessary to set unless you have an issue. If so, try setting it to 2.

#### RADIO TWO NAME

**Values:** Any text string  
**Default:** `Radio 2`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any text string.

#### RADIO TWO RECEIVER ADDRESS

**Values:** Any integer (base 10)  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any integer (base 10). These two commands allow you to specify the receiver address when connecting to an Icom or Ten-Tec rig. The rig will have a specific receiver address that TR4W needs to know in order to communicate with it. The number must be entered in base 10.

#### RADIO TWO STARTUP COMAND

**[NEW since v4.01]**

*Note: This is a known typo in the codebase — the parameter name is missing the letter 'M' (should be COMMAND). **Both spellings are accepted** by TR4W: `RADIO TWO STARTUP COMAND` and `RADIO TWO STARTUP COMMAND`. Use `RADIO TWO STARTUP COMMAND` (correct spelling) for new configurations.*

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** After the radio is connected, this comamnd is sent to initialize the radio to any settings the operator wishes. This can be used to set IF SHift, default CW speed, or other commands. This only works for Kenwood, Elecraft and Yaesu radios at this time.

#### RADIO TWO STARTUP COMMAND

**[NEW since v4.01]**

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** After the radio is connected, this comamnd is sent to initialize the radio to any settings the operator wishes. This can be used to set IF SHift, default CW speed, or other commands. This only works for Kenwood, Elecraft and Yaesu radios at this time.

#### RADIO TWO TYPE

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Type of radio two you have connected.

#### RADIO TWO WIDE CW FILTER

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Set width of CW filter. Actual for FT747GX, FT840, FT890, FT900, FT990, FT1000 rigs.

#### RADIUS OF EARTH

**Values:** Any number  
**Default:** `0.00`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any number. This parameter can be used to override the internal value of the Earths radius that is used for distance calculations. Enter the new radius in kilometers. A value of 0 causes TR4W to use the default internal value (which is 6378.1370 km3).

#### RANDOM CQ MODE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, the Auto-CQ function will behave differently when selecting CQ MEMORY F1. Instead of always playing the message recorded in F1, the Auto-CQ procedure will randomly pick CQs from memories F1 through F4. This allows you to sound like you are awake. Blank messages in F1 through F4 are ignored.

#### RATE DISPLAY

**Values:** QSOS or QSO POINTS  
**Default:** `QSOS`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: QSOS or QSO POINTS. The rate display can show either the rate at which you are making QSOs, or the rate at which your QSO points are increasing.

#### RELAY CONTROL PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Specifies the parallel port used to drive an external antenna relay or other switching device based on the active band or radio.

#### REMAINING MULT DISPLAY MODE

**Values:** NONE, ERASE, HILIGHT  
**Default:** `HILIGHT`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: NONE, ERASE, HILIGHT. This command allows you to control how the remaining multiplier display function will work. If it is set to NONE, there will not be any display of remaining multipliers. If set to ERASE, the multipliers will be removed from the list as they are worked. If set to HILIGHT, multipliers that you have not worked yet will be highlighted.

#### REMINDER

**Values:** —  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Reminders are messages that are programmed to be displayed at certain times or when certain events occur.

#### REVERSE INITIAL EX

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Turning REVERSE INITIAL EX on to TRUE will reverse the search order so that TRMASTER is searched before Initial.Ex

#### ROTATOR PORT

**Values:** SERIAL 1 to SERIAL 6  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: SERIAL 1 to SERIAL 6. This command is used to choose a serial port over which commands will be sent to the rotator control (which may be set with the ROTATOR TYPE command). To send the rotator to the direction for the country of a callsign in the Call Window, use the ctrl-P command.

#### ROTATOR TYPE

**Values:** DCU1, ORION or YAESU  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: DCU1, ORION or YAESU. Sets the type of the rotator control.

#### ROW COUNT

**Values:** Integer (1–20)  
**Default:** `5`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Number of log lines displayed in the main window.

### S

#### SAY HI ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you have programmed CW messages that include names from the TRMASTER database, SAY HI ENABLE will determine whether the names are actually used. This allows you to program the messages with the names included, but to disable them all without having to edit each message.

#### SAY HI RATE CUTOFF

**Values:** Integer (QSOs/hour threshold)  
**Default:** `200`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If SAY HI ENABLE is TRUE, TR4W will cease to greet the other station when your rate exceeds the value of SAY HI RATE CUTOFF.

#### SCORE POSTING URL

**Values:** Full URL string  
**Default:** `http://post.contestonlinescore.com/`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Post to Online Scoreboard

#### SCORE READING URL

**Values:** https://contestonlinescore.com/scoreboar  
**Default:** `https://contestonlinescore.com/scoreboard/`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** Read Online Scoreboard

#### SCP COUNTRY STRING

**Values:** Comma-separated list of country prefixes  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Comma-separated list of country prefixes. This command allows you to limit the stations that are displayed by the Super Check Partial function. Entering a comma-separated list of country prefixes (e.g., K, VE, KL7, KH6, KP2, KP4) causes only stations from those countries to be displayed when performing the Super Check Partial function. The default is to list stations from all countries. If you place a ! or - in front of the list of countries, then only stations in countries not in the list will be displayed by Super Check Partial.

#### SCP MINIMUM LETTERS

**Values:** 0, 3, 4, or 5  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: 0, 3, 4, or 5. When this parameter is non-zero, it enables the automatic Super Check Partial function. When you enter the number of characters specified, partial calls will be automatically displayed. You must have a TRMASTER.DTA file available for the program for this feature to work.

#### SEND COMPLETE FOUR LETTER CALL

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The } character in a CW message will send the prefix or suffix of a corrected callsign. If you set this parameter to TRUE, it will send the complete callsign if it is only four characters in length.

#### SERIAL PORT DEBUG

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, enables debug logging for serial port communications. Used for troubleshooting radio interface issues.

#### SERVER ADDRESS

**Values:** Hostname or IP address  
**Default:** `LOCALHOST`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The name or IP address of the computer that is running TR4WSERVER.

#### SERVER PASSWORD

**Values:** 10 chars length string  
**Default:** `TR4WSERVER`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Value: 10 chars length string. Password for connection to TR4WSERVER.

#### SERVER PORT

**Values:** 1061  
**Default:** `1061`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Ethernet port number, which will used connection with TR4WSERVER.

#### SHIFT KEY ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The shift keys can be used to adjust the frequency of Kenwood, Flex, Icom and some Yaesu rigs. To disable this feature, set this parameter to FALSE.

#### SHORT 0

**Values:** Any character  
**Default:** `T`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any character. Defines the character to be sent instead of a 0 in a QSO number if SHORT INTEGERS is TRUE.

#### SHORT 1

**Values:** Any character  
**Default:** `A`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any character. Defines the character to be sent instead of a 1 in a QSO number if SHORT INTEGERS is TRUE.

#### SHORT 2

**Values:** Any character  
**Default:** `2`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any character. Defines the character to be sent instead of a 2 in a QSO number if SHORT INTEGERS is TRUE.

#### SHORT 9

**Values:** Any character  
**Default:** `N`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any character. Defines the character to be sent instead of a 9 in a QSO number if SHORT INTEGERS is TRUE.

#### SHORT INTEGERS

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, TR4W will allow short abbreviations for some integers when they are sent as part of a QSO number. The actual abbreviations that are used can be programmed using the Alt-P command or the SHORT 0, SHORT 1, SHORT 2, and SHORT 9 commands.

#### SHOW DOMESTIC MULTIPLIER NAME

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, displays the full name of the domestic multiplier (e.g., state or section name) alongside the abbreviation in the operating display.

#### SHOW FREQUENCY IN LOG

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If the value is TRUE in Cabrillo log will substitute the actual frequency of QSO.

#### SHOW GRIDLINES

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, displays grid lines in the log display for easier reading.

#### SHOW TYPED CALLSIGN

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If TRUE typed callsign in callsign window will displayed in "Network" window.

#### SINGLE BAND SCORE

**Values:** All  
**Default:** `All`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command can be used to force the score calculator to use the QSOs for only a single band. If you change the value of the SINGLE BAND SCORE parameter during a contest, you will need to delete your *.RST file before restarting TR4W.

#### SINGLE RADIO MODE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, TR4W will not switch rigs when you use the alt-R command.

#### SKIP ACTIVE BAND

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you are using two rigs and SKIP ACTIVE BAND is TRUE, TR4W will skip over the band to which the other rig is tuned when switching bands using the alt-B or alt-V commands.

#### SLASH MARK CHAR

**Values:** Any character  
**Default:** `/`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any character. If you wish to use a different keyboard character to make the / mark, use this command to specify it. This is handy for some European keyboards.

#### SPACE BAR DUPE CHECK ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Normally when you press <Space> when a callsign is present in the Call Window, TR4W will perform a dupe check on the displayed callsign. If you press <Space> without a callsign in the window, you will be put into S&P Mode and your callsign will be sent. If you set SPACE BAR DUPE CHECK ENABLE to FALSE, you will always go into S&P Mode and send your call, even if a call is present in the Call Window.

#### SPRINT QSY RULE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If this parameter is TRUE, TR4W will automatically enter CQ Mode after completing a QSO in S&P Mode. This parameter is automatically set to TRUE when the Sprint contest is selected. See subsection 6.18.1 for more information on operating the Sprint. You should not set this variable to TRUE unless you are operating the Sprint. For similar (but not quite identical) behaviour in other contests, see the AUTO S&P ENABLE command.

#### START SENDING NOW KEY

**Values:** Any key  
**Default:** `«'» (the open-single-quote key, not the apostrophe)`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any key. If you are running stations on CW and a station that has answered you has already finished sending his call, but you have not yet finished typing his call, you can press the START SENDING NOW KEY. This will send the characters you have already typed, and also the ones that you type after hitting the key, until you press <Enter>. After pressing <Enter>, the normal exchange will be sent. You may set the START SENDING NOW KEY to the <Space> key with the command: START SENDING NOW KEY = SPACE If the cursor is in the Call Window, then the space bar only causes sending to begin if there is at least one character in the window.

#### STATIONS CALLSIGNS MASK

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Defines a mask for filtering which callsigns are displayed in the station callsign window. Leave as NONE to display all callsigns.

#### STEREO CONTROL PIN

**Values:** 5 or 9  
**Default:** `9`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: 5 or 9. This command sets the number of the pin to be used for controlling stereo on the STEREO CONTROL PORT. If you use pin 5, then you cannot use the same port for controlling a DVK; if you use pin 9 then you cannot use the same port for band output.

#### STEREO CONTROL PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Specifies the parallel port used to control headphone stereo switching. See STEREO CONTROL PIN and STEREO PIN HIGH.

#### STEREO PIN HIGH

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command sets the state of the STEREO CONTROL PIN on the STEREO CONTROL PORT. The value may be toggled with the function key command TOGGLESTEREOPIN.

#### SWAP PACKET SPOT RADIOS

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, TR4W reverses which rig receives a packet spot when ctrl-U and the left/right cursor keys are used. This is useful if your station is configured such that your rig number 2 is physically on the left.

#### SWAP PADDLES

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter swaps the dit and dah inputs on the paddle port. This is handy if your paddle is wired backwards.

#### SWAP RADIO RELAY SENSE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When this parameter is TRUE, TR4W reverses the polarity of the relay for controlling the radio.

### T

#### TAIL END KEY

**Values:** Any key  
**Default:** `]`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any key. The TAIL END KEY allows you to respond to tail enders when finishing a CQ mode QSO.

#### TELNET SERVER

**Values:** hostname:port  
**Default:** `sk3w.se:8000`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Address of default telnet cluster.

#### TEN MINUTE RULE

**Values:** NONE or TIME OF FIRST QSO  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: NONE or TIME OF FIRST QSO. This parameter selects the mode for the ten minute rule. The TIME OF FIRST QSO mode will cause the elapsed time since your first QSO on the active band to be displayed.

#### TUNE ALT-D ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If this parameter is TRUE, then the following behaviour occurs: if you are in CQ Mode on the active radio, then as you tune the inactive radio, calls from the bandmap (if not dupes) are automatically entered so that they can be worked with the alt-D command. This saves you from having to enter the calls manually.

#### TUNE WITH DITS

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If this parameter is TRUE, TR4W sends a string of dits at 75 WPM when ctrl-Left-Shift is pressed

#### TWO RADIO MODE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: TRUE or FALSE. When this parameter is TRUE, TR4W is in two radio mode.

### U

#### UDP BROADCAST ADDRESS

**[NEW since v4.01]**

**Values:** IPv4 address (e.g., 127.0.0.1 or subnet broadcast)  
**Default:** `127.0.0.1`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The IPv4 address to which UDP messages are sent. Note that using 127.0.0.1 sends the message to the local computer. If a device is listening on a different system, then the IP address with 255 in the last octet should be used. For example, if the log computer has IP address 192.168.1.10, then 192.168.1.255 would broadcast to any listening devices on the entire subnet.

#### UDP BROADCAST ALL QSOS

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If true, contacts received from the network are also broadcast via UDP. This allows a single computer to feed all QSOs to the network. Please note that if this option is TRUE, then the other computers on the network should not also have this option OR UDP BROADCAST CONTACT INFO set lest a broadcast storm is created.

#### UDP BROADCAST APP INFO

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If true, TR4W sends an XML broadcast with the application information to any programs listening. Note this is compatible with the N1MM format UDP broadcast so programs such as qsorder, ClubPi and N1MM to DXKeeper Gateway can use this function.

#### UDP BROADCAST CONTACT INFO

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If true, TR4W sends an XML broadcast of relevent contacting information to any programs listening. Note this is compatible with the N1MM format UDP broadcast so programs such as qsorder, ClubPi and N1MM to DXKeeper Gateway can use this function.

#### UDP BROADCAST LOOKUP INFO

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If true, TR4W sends an XML broadcast of relevent contacting information to any programs listening. This is sent BEFORE th econtact is logged. Specifically it is sent if a call is typed in the call window and the spacebar is pressed.

#### UDP BROADCAST PORT

**[NEW since v4.01]**

**Values:** 12060  
**Default:** `12060`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** *** DEPRECATED *** The UDP broadcast port to which all data is sent (except the rotor information). Do not use this one any more. Use the individual ports below.

#### UDP BROADCAST PORT APP INFO

**[NEW since v4.01]**

**Values:** 12060  
**Default:** `12060`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The UDP broadcast port to which the APPINFO packet is sent.

#### UDP BROADCAST PORT CONTACT

**[NEW since v4.01]**

**Values:** 12060  
**Default:** `12060`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The UDP broadcast port to which all CONTACT data is sent.

#### UDP BROADCAST PORT LOOKUP

**[NEW since v4.01]**

**Values:** 12060  
**Default:** `12060`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The UDP broadcast port to which the LOOKUP INFO packet is sent.

#### UDP BROADCAST PORT RADIO

**[NEW since v4.01]**

**Values:** 12060  
**Default:** `12060`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The UDP broadcast port to which all RADIO data is sent.

#### UDP BROADCAST PORT SCORE

**[NEW since v4.01]**

**Values:** 12060  
**Default:** `12060`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The UDP broadcast port to which all SCORE data is sent.

#### UDP BROADCAST RADIO INFO

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If true, TR4W sends an XML broadcast whenever the radio changes frequency. This is compatible with the N1MM broadcast so programs such as 2Tone as well as hardware that listens for this data (such as Palstar's HF-Auto) will function.

#### UDP BROADCAST ROTOR

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If true, TR4W sends an XML broadcast of a request to turn a rotor controlled by an external rotor control program such as N1MM Rotator Control or PstRotator. Note this is broadcast on the Rotor Port (default=12040)

#### UDP BROADCAST ROTOR PORT

**[NEW since v4.01]**

**Values:** 12040  
**Default:** `12040`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The UDP broadcast port to which rotor control messages are sent.

#### UDP BROADCAST SCORE

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If true, TR4W sends an XML broadcast of the score to the network as defined by the UDP BROADCAST PORT SCORE. This is most often used for the WRTC score computer. Note this is broadcast on the Rotor Port (default=12060)

#### UNKNOWN COUNTRY FILE ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter controls the generation of the unknown country file. This file will list all the QSOs with callsigns for which TR4W cannot determine the country. This is a good way to find calls that might be new multipliers for you. By default, the file is named UNKNOWN.CTY, but you can change the name of the file with the UNKNOWN COUNTRY FILE NAME command. You can also find unknown countries after the contest using the Multiplier Check procedure in POST.

#### UNKNOWN COUNTRY FILE NAME

**Values:** Any valid filename  
**Default:** `UNKNOWN.CTY`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: Any valid filename. TR4W will save log entries for QSOs with unknown countries to the named file if UNKNOWN COUNTRY FILE ENABLE is TRUE.

#### USE CONTROL PORT

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, enables use of the radio control port as defined by RADIO ONE CONTROL PORT or RADIO TWO CONTROL PORT.

#### USE RECORDED SIGNS

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, TR4W uses recorded audio signs (DVK messages) for SSB operation where applicable.

#### USER INFO SHOWN

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The values correspond to fields in the TRMASTER database. Any one of these can be viewed in a window just below the Call Window for the station you are working. If you choose CUSTOM, your initial exchange will be built using the CUSTOM USER STRING. This allows you to choose multiple data fields and display them in any order.

### V

#### VHF BAND ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** When set to TRUE, TR4W will allow the selection of the VHF and UHF bands using the alt-B and alt-V keys.

### W

#### WAIT FOR STRENGTH

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When you use the [ character in a CW message, TR4W will allow you to enter the strength of an RST report by pressing a single numeric key. If WAIT FOR STRENGTH is TRUE, the program will wait for you to enter the strength before continuing the CW message. If WAIT FOR STRENGTH is FALSE and you havent pressed a key by the time the program is ready to send the strength, it will act as if you had pressed the 9 key and proceed with the message.

#### WAKE UP TIME OUT

**Values:** 0  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** TR4W can keep track of how many minutes have passed since your last QSO. If this number reaches a programmable limit, an alarm will sound once a minute until you work somebody. This is useful for long contests where you operate until brain death and need 20 or 30 minutes to become functional again. Since this is a dangerous time to try to set an alarm, the program will automatically start counting the minutes. The wake up time out alarm is disabled if the alarm has been set.

#### WARC BAND ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** CONTEST.CFG  
**Changed by:** Ctrl+J  
**Description:** This command allows you to operate on 30, 17 and 12 metres. The default is FALSE, unless you are in General QSO mode.

#### WEIGHT

**Values:** 0  
**Default:** `1.00`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Values: 0.5 to 1.5. This command controls the weight of the CW generated by the computer. For example, a value of 1.05 will add 5 percent to the duration of each dot and dash.

#### WILDCARD PARTIALS

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This command controls the working of the partial call function. When this parameter is FALSE, only calls that start with the input call will be shown. When set to TRUE (the default), the input call can appear anywhere within the partial call. This allows you to perform a partial call check with the prefix or the suffix, instead of only with the prefix. If your partial call function is working too slowly, you might try setting this flag to FALSE. This flag only affects the partial call display from the dupesheet. The super check partial display always will use wildcard partials.

#### WINDOW SIZE

**Values:** Integer (1–15)  
**Default:** `5`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** The relative ratio of 1 to 15, which determines the size of the main program window.

#### WK AUTOSPACE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If you pause for more than one dit time between a dit or dah Winkeyer2 will interpret this as a letter-space and will not send the next dit or dah until full letter-space time has been met.

#### WK CT SPACING

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Winkeyer2 supports contest spacing which reduces the wordspace time by one dit. Instead of 7 dits per wordspace, WK CT SPACING=TRUE selects six dits per wordspace.

#### WK DIT DAH RATIO

**Values:** Integer (default 50 = 1:3 ratio)  
**Default:** `50`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Modifies the ratio of dit time to dah time, the standard being 1:3 (dit:dah). The formula to determine dah/dit ratio is: DAH/DIT = 3*(nn/50). A value of 50 selects 1:3, a value of 33 would select 1:2, and a value of 66 would select 1:4.

#### WK ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Use Winkeyer instead of internal program keyer.

#### WK FIRST EXTENSION

**Values:** integer in the range of (0 to 250) * 1 mSecs  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Value: integer in the range of (0 to 250) * 1 mSecs. Winkeyer2 addresses a problem often encountered when keying older transceivers that have a slow breakin response. Due to a slow receive to transmit changeover time, the first dit or dah of a letter sequence can be chopped and reduced in length. Adding a fixed amount to the first element of a sequence can compensate for this.

#### WK IGNORE SPEED POT

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** If TRUE then TR4W will ignore change of Winkeyer speed spot position.

#### WK KEYER COMPENSATION

**Values:** integer in the range of (0 to 250) * 1 mSecs  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Value: integer in the range of (0 to 250) * 1 mSecs. Keying Compensation allows a fixed amount to be added to the length of all dits and dahs. QSK keying on modern transceivers can cause shortening of the dit and dah elements which is especially noticeable at high speeds. Winkeyer2 allows the length of the dit and dah elements to be increased uniformly to compensate for this. The adjustments are made in units of one-millisecond steps. The maximum adjustment is 250 mSecs. Key compensation is very similar to Weighting in that any adjustment added to the dits and dahs is subtracted from the spacing so the speed is not changed. The difference between weighting and compensation is that compensation is independent of speed, so if 10 msec of key compensation is selected 10 msec will be always be added regardless of speed.

#### WK KEYER MODE

**Values:** IAMBIC B  
**Default:** `IAMBIC B`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** In iambic mode Winkeyer2 makes both dits and dahs automatically based on which paddle you press. In bug mode Winkeyer2 makes the dits and you make the dahs. You also can use bug mode to operate in straight key mode or if you want to key through Winkeyer2 with a different keyer, simply set bug mode and use the dah input to key Winkeyer2. In either iambic mode, alternating dits and dahs are sent while both paddles are held closed. In mode B an extra alternate dit or dah is sent after both paddles are released. In Ultimatic mode when both paddles are pressed the keyer will send a continuous stream of whichever paddle was last pressed.

#### WK LEADIN TIME

**Values:** integer in the range of (0 to 250) * 10 mSecs  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Value: integer in the range of (0 to 250) * 10 mSecs. Time delay between when PTT is asserted and when CW keying will start.

#### WK PADDLE ONLY SIDETONE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** In WK2 you can choose to only use sidetone for paddle entry and mute it for CW sourced from the host port.

#### WK PADDLE SWAP

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Feature for right or left handed ops.

#### WK PADDLE SWITCHPOINT

**Values:** integer in the range of 10 - 90%  
**Default:** `50`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Value: integer in the range of 10 - 90%. This controls when Winkeyer2 will start looking for a new paddle press after sensing the current one. If there is not enough delay the keyer will send unwanted dits or dahs, if there is too much delay it bogs you down because you can't get ahead of the keyer. The default value is one dit time (50) and is adjustable in percent of a dit time. The delay is calculated with this formula: DELAY_TIME = (SWITCHPOINT*DIT_TIME)/50 where SWITCHPOINT is a value between 10 and 90.

#### WK PORT

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Serial port to which Winkeyer is connected.

#### WK SIDETONE ENABLE

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Specifies whether Winkeyer sidetone is enabled.

#### WK SIDETONE FREQUENCY

**Values:** 800  
**Default:** `800`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Define one of the WK2 sidetone frequency. These frequencies are slightly different than WK1.

#### WK TAIL TIME

**Values:** integer in the range of (0 to 250) * 10 mSecs  
**Default:** `0`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Value: integer in the range of (0 to 250) * 10 mSecs. Define how long the transmitter will stay in transmit after keying has stopped.

#### WK WEIGHT

**Values:** integer in the range of 10 - 90%  
**Default:** `50`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** Value: integer in the range of 10 - 90%. This command allows a proportional amount to be either added or subtracted from the length of all dits and dahs sent. A value of 50 selects no weighting adjustment. Values less than 50 reduce weighting and values greater than 50 increase weighting. Note that weighting does not affect sending speed because any increase in keyed time is subtracted from spacing time. Reduction in weighting results in a thinner sounding keying while increased weighting results in a heavier sound. Since weighting tracks speed, a given weighting will sound the same at all speeds.

#### WSJT-X BROADCAST PORT

**[NEW since v4.01]**

**Values:** 2237  
**Default:** `2237`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When running with an integrated WSJT-X instance, this is the UDP port on which TR4W listens for broadcasts from WSJT-X. If you change this from the default, you have to ensure the corresponding entry is changed on the WSJT-X Settings...Reporting tab under UDP Server. This will also work to accept broadcasts for the JT-Alert Last QSO API (but not at the same time as WSJT-X to avoid duplicate log entries).

#### WSJT-X ENABLED

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When true, TR4W will offer the UDP server on the WSJT-X Broadcast Port. This option allows one to set this to false so TR4W does not interfere with JT-Alert or other listeners on the broadcast port. It also saves TR4W from processing commands if there is no need for it to do so.

#### WSJT-X SEND HIGHLIGHTS

**[NEW since v4.01]**

**Values:** TRUE or FALSE  
**Default:** `TRUE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** When TRUE, as CQ messages are decoded in WSJT-X, the call is highlighted in the QSOB4 or MULT colors based on the callsign's status in the TR4W log. This can be set to FALSE if a user would prefer to use the native WSJT-X colors such as when using the GENERAL LOG.

### Z

#### ZONE MULTIPLIER

**Values:** Any valid value  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** This parameter tells TR4W how to handle the zone multipliers. It is normally set up by the CONTEST statement in your *.CFG file.

### C

#### CALL OK NOW CW MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** CW message sent when the operator confirms the callsign of a station calling during a CQ QSO by pressing the call-ok-now key. Programmed via Alt+P.

#### CALL OK NOW MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Phone message sent when the operator confirms the callsign of a station calling during a CQ QSO. Programmed via Alt+P.

#### CALL OK NOW SSB MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** SSB message sent when the operator confirms the callsign of a station calling during a CQ QSO. Programmed via Alt+P.

#### CQ CW EXCHANGE NAME KNOWN

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Alternate CQ CW exchange message sent when the name of the calling station is known from the TRMASTER database. Programmed via Alt+P.

#### CQ CW EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The CW message sent as your CQ exchange when operating in CQ Mode. This is typically set to your standard contest exchange, and is programmed via Alt+P or as a function key. The # character inserts the QSO number; the @ character inserts your callsign.

#### CQ EXCHANGE NAME KNOWN

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Alternate CQ phone exchange message sent when the name of the calling station is known. Programmed via Alt+P.

#### CQ EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The phone/SSB message sent as your CQ exchange when operating in CQ Mode. Programmed via Alt+P.

#### CQ SSB EXCHANGE NAME KNOWN

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Alternate CQ SSB exchange message sent when the name of the calling station is known. Programmed via Alt+P.

#### CQ SSB EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The SSB voice message sent as your CQ exchange. Programmed via Alt+P. For DVK/SSB operation, this specifies the audio file to play.

### D

#### DVP ENABLE

**Values:** TRUE or FALSE  
**Default:** `FALSE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** **Note: renamed to DVK ENABLE in current versions.** Enables the Digital Voice Keyer for SSB message playback.

#### DVP PATH

**Values:** Directory path  
**Default:** `DVP`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** **Note: renamed to DVK PATH in current versions.** Directory path for DVK audio message files.

#### DVP RECORDER

**Values:** Any valid device name  
**Default:** `NONE`  
**Stored in:** TR4W.INI  
**Changed by:** Ctrl+J  
**Description:** **Note: renamed to DVK RECORDER in current versions.** Specifies the recording device for the DVK.

### Q

#### QSL CW MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The CW message sent to confirm (QSL) a completed QSO when logging in CQ Mode. Programmed via Alt+P. Typically includes your callsign and a TU or similar.

#### QSL MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The phone message sent to confirm a completed QSO. Programmed via Alt+P.

#### QSL SSB MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The SSB voice message sent to confirm a completed QSO. Programmed via Alt+P.

#### QSO BEFORE CW MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** CW message sent before the QSO exchange in CQ Mode — typically not used in standard operation. Programmed via Alt+P.

#### QSO BEFORE MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Phone message sent before the QSO exchange. Programmed via Alt+P.

#### QSO BEFORE SSB MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** SSB voice message sent before the QSO exchange. Programmed via Alt+P.

#### QUICK QSL CW MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Short CW acknowledgement message used instead of the full QSL MESSAGE when the AUTO QSL INTERVAL is active or when the QUICK QSL KEY is pressed. Programmed via Alt+P.

#### QUICK QSL CW MESSAGE1

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Alternate short CW acknowledgement message (Message 1). Programmed via Alt+P.

#### QUICK QSL MESSAGE 1

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Short phone acknowledgement message 1, sent when QUICK QSL KEY 1 is pressed instead of Enter. Programmed via Alt+P.

#### QUICK QSL MESSAGE 2

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Short phone acknowledgement message 2, sent when QUICK QSL KEY 2 is pressed. Programmed via Alt+P.

#### QUICK QSL SSB MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Short SSB voice acknowledgement message. Programmed via Alt+P.

### R

#### REPEAT S& P CW EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** CW exchange message sent when repeating your exchange in Search and Pounce mode (note: the space before P is intentional in this legacy name). Programmed via Alt+P.

#### REPEAT S&P EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Phone exchange message sent when repeating your exchange in S&P mode. Programmed via Alt+P.

#### REPEAT S&P SSB EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** SSB exchange message sent when repeating your exchange in S&P mode. Programmed via Alt+P.

### S

#### S&P CW EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The CW exchange message sent in Search and Pounce mode. This is separate from the CQ exchange to allow different content when calling a station. Programmed via Alt+P.

#### S&P EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The phone exchange message sent in S&P mode. Programmed via Alt+P.

#### S&P SSB EXCHANGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** The SSB voice exchange message sent in S&P mode. Programmed via Alt+P.

### T

#### TAIL END CW MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** CW message sent when the TAIL END KEY is pressed, typically a partial exchange to grab a tail-ender calling just as you finish a QSO. Programmed via Alt+P.

#### TAIL END MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** Phone tail-end message. Programmed via Alt+P.

#### TAIL END SSB MESSAGE

**Values:** —  
**Default:** `(empty)`  
**Stored in:** CONTEST.CFG  
**Changed by:** Alt+P  
**Description:** SSB voice tail-end message. Programmed via Alt+P.

---

## Notes

### DVP → DVK Rename
The v4.01 manual documents parameters named **DVP ENABLE**, **DVP PATH**, and **DVP RECORDER**. These were renamed to **DVK ENABLE**, **DVK PATH**, and **DVK RECORDER** to better reflect that TR4W uses a Digital Voice Keyer (DVK) rather than the older DOS-era DVP hardware. Old configuration files using the DVP names continue to work.

### Function Key Messages
Several parameters listed in the v4.01 manual table — including CQ EXCHANGE, QSL MESSAGE, S&P EXCHANGE, TAIL END MESSAGE, and their CW/SSB variants — are not tracked as configuration statements in `TR4W.INI` or `.CFG` files in the usual sense. They are **function key memory contents** programmed via Alt+P and stored within `CONTEST.CFG`. They appear in this reference for completeness because they appeared in the original manual's configuration statement table.

### BANDMAP ITEM HEIGHT / BANDMAP ITEM WIDTH vs BAND MAP ITEM HEIGHT / BAND MAP ITEM WIDTH
The v4.01 manual lists **BANDMAP ITEM HEIGHT** and **BANDMAP ITEM WIDTH** (single word BANDMAP). The current version also has **BAND MAP ITEM HEIGHT** and **BAND MAP ITEM WIDTH** (two words, matching the other BAND MAP parameters). Both sets are present in `TR4W.INI`. The two-word forms (**BAND MAP ITEM HEIGHT/WIDTH**) are the preferred current names and accept a percentage range of 100–200. The single-word legacy forms (**BANDMAP ITEM HEIGHT/WIDTH**) remain functional.

### RADIO TWO STARTUP COMAND (Typo)
A known typo exists in the TR4W codebase: **RADIO TWO STARTUP COMAND** (missing 'M'). TR4W accepts both the misspelled form and the correct **RADIO TWO STARTUP COMMAND**. Use the correctly spelled form in new configuration files.

### RADIO ONE SCORE
The description in the help file for **RADIO ONE SCORE** appears to be a copy-paste error from **RADIO ONE STARTUP COMMAND**. Based on context, RADIO ONE SCORE is used for per-radio score tracking in two-radio setups.

### New Parameters (54 since v4.01)
The following 54 parameters were added after the v4.01 manual was written:

- ALT-D CQ ENABLE
- BAND MAP DISPLAY LIMIT
- BAND MAP ITEM HEIGHT
- BAND MAP ITEM WIDTH
- BAND MAP SIZE
- DEBUG LOG LEVEL
- DISPLAY REFRESH
- DVK ENABLE
- DVK PATH
- DVK RECORDER
- EXTERNAl LOGGER
- EXTERNAl LOGGER ADDRESS
- EXTERNAl LOGGER ENABLED
- EXTERNAl LOGGER PORT
- FONT SIZE
- HAMLIB PATH
- HAMLIB RIGCTLD IP ADDRESS
- HAMLIB RIGCTLD PORT
- HAMLIB RIGCTLD RUN AT STARTUP
- IE SWITCH
- IN BAND LOCKOUT
- MODE
- RADIO ONE CW BY CAT
- RADIO ONE CW SPEED SYNC
- RADIO ONE HAMLIB ID
- RADIO ONE KEYER STOP BITS
- RADIO ONE SCORE
- RADIO ONE STARTUP COMMAND
- RADIO ONE USE HAMLIB
- RADIO TCP SERVER PORT
- RADIO TWO CW BY CAT
- RADIO TWO CW SPEED SYNC
- RADIO TWO KEYER STOP BITS
- RADIO TWO STARTUP COMAND
- RADIO TWO STARTUP COMMAND
- REVERSE INITIAL EX
- UDP BROADCAST ADDRESS
- UDP BROADCAST ALL QSOS
- UDP BROADCAST APP INFO
- UDP BROADCAST CONTACT INFO
- UDP BROADCAST LOOKUP INFO
- UDP BROADCAST PORT
- UDP BROADCAST PORT APP INFO
- UDP BROADCAST PORT CONTACT
- UDP BROADCAST PORT LOOKUP
- UDP BROADCAST PORT RADIO
- UDP BROADCAST PORT SCORE
- UDP BROADCAST RADIO INFO
- UDP BROADCAST ROTOR
- UDP BROADCAST ROTOR PORT
- UDP BROADCAST SCORE
- WSJT-X BROADCAST PORT
- WSJT-X ENABLED
- WSJT-X SEND HIGHLIGHTS
