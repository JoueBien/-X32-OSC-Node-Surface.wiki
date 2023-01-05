## Connecting to the Channel and Bus Select surface
The surface listens on port `10023` and responds on the clients preferred port number. Note that the listen port is the same port as the X32 and X-Edit will try and connect to it with using non-standard arguments.

# /info
The `/info` Address is used to get info about the surface component. It retunes 4 strings in the same format the X32 uses:
- serverVersion
- serverName
- console
- version
```
It will return in the following format:
/info
[
  {
    "type":"s",
    "value":"V0.0.1"
  },
  {
    "type":"s",
    "value":"Physical Control Surface"
  },
  {
    "type":"s",
    "value":"Z32"
  },
  {
    "type":"s",
    "value":"0.0.1"
  }
]
```
# Button bank 1
Button bank 1 is used for the selected button in the channel strip. It's value can be 0-8. Where the currently value indicates which button is selected and LED turned on.
```
0: Unselect (All off)
1: Gain
2: Ø Polarity
3: Channel Link
4: Pan
5: Gate
6: EQ
7: Compressor
8: Sends
```

## Get button bank 1
We can get the current selected channel option with an address of 
```
/button/bank/01
```
Which will return a single integer in the following format
```
[
  {
    "type":"i",
    "value":0
  }
]
``` 

## Set button bank 1
We can set the the current selected channel option with an address of
```
/button/bank/01
```
and passing a single integer as an argument 
```
[
  {
    "type":"i",
    "value":0
  }
]
```

After the command handled is it will reply with the new value in the following format
```
[
  {
    "type":"i",
    "value":0
  }
]
```  


---

# Button bank 2
Button bank 2 is used for the selected button in the fader bank select. It's value can be 0-10. Where the currently value indicates which button is selected and LED turned on. Up to two banks can be selected at a time.
```
0: Unselect (All off)
1: Bus 1-8
2: Bus 9-16
3: Master (L/R Mono Matrix)
4: DAC 1-8
5: Ch 1-8
6: Ch 9-16
7: Ch 7-24
8: Ch 25-32
9: Aux Returns 1-8
10 Fx Returns 1-8
```

## Get button bank 2
We can get the current selected channel option with an address of 
```
/button/bank/02
```
Which will return a two integers in the following format
```
[
  {
    "type":"i",
    "value":0
  },
  {
    "type":"i",
    "value":0
  }
]
``` 

## Set button bank 2
We can set the the current selected channel option with an address of
```
/button/bank/01
```
and passing a two integer as an argument.
```
[
  {
    "type":"i",
    "value":0
  },
  {
    "type":"i",
    "value":0
  }
]
```

After the command is handled is it will reply with the new value in the following format
```
[
  {
    "type":"i",
    "value":0
  },
  {
    "type":"i",
    "value":0
  }
]
```  

