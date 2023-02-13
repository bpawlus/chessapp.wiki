This page describes how websocket server-client communication works.  
Legend:  
* `<data>` - indicates required data in message
* `[data]` - indicates optional data in message
* `(...)` - indicates repetitive data in schema. Default separator is space

# Authorization

## Logging in
Client to server:  
`L:<login> P:<password>`  
  
Server response:  
`L OK` - if user was successfully logged in,  
otherwise, websocket connection will be closed by server.

## Logging out
Client to server:  
`LO:<reason>`  
There is no server response - websocket connection will be closed.

# Game management

## Find game request
Client to server:  
`FG`  
Response (when game is found):  
`GS: ST You will be playing vs <opponent_login>`

## Giving up game
Client to server:  
`GM GO`  
Response:  
`todo`

## Getting opponent's details
Client to server:  
`GM ED`  
Response:  
`GMES:User name - <opponent_login> User description - <opponent_description>`

# Game commands

## Board data
Server to client:  
`GBRD: (<figure_number,row_number,column_number>)`  

Figure numbers:
1. Pawn
1. Rook
1. Knight
1. Bishop
1. Queen
1. King
  
Negative number indicates black figures, positive - white.  
  
Response is not required.  
Example: `GBRD: -2,0,0 -3,0,1 -4,0,2 -5,0,3 -6,0,4 -4,0,5 -3,0,6 -2,0,7 -1,1,0 -1,1,1 -1,1,2 -1,1,3 -1,1,4 -1,1,5 -1,1,6 -1,1,7 1,6,0 1,6,1 1,6,2 1,6,3 1,6,4 1,6,5 1,6,6 1,6,7 2,7,0 3,7,1 4,7,2 5,7,3 6,7,4 4,7,5 3,7,6 2,7,7`

## Player start position
Server to client:  
`GPOSTOP: <data>`  
Indicates if game board data should be inverted.  
Possible `<data>`:
* `T` - yes
* `F` - false
  
Response is not required. 

## Player turn
Server to client:  
`GTRN: <data>`  
Data can be:
* `T` - it is client turn
* `F` - it is opponent turn  
  
Response is not required. 

## Getting possible moves
Client to server:  
`GM R:<row_number> C:<column_number>`  
Response:  
`GMOV: (<row_number>,<column_number>)`