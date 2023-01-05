## Connecting to the Channel and Bus Select surface
The surface listens on port `10023` and responds on the clients preferred port number. Note that the listen port is the same port as the X32 and X-Edit will try and connect to it with a non-standard packet.

## /info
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
## Button bank 1
Button bank 1 is used for the selected button in the channel strip. It's value can be 0-8.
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
