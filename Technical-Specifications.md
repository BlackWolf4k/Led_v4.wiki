
# Technical Specifications
## Communication
The board and the server communicate using **API** calls
There are two main type of API communications:

 - **Board to Server**: is the most common and is the board that asks the server for information like email or configuration information
 - **Server to Board**: is less common, the server asks the board for information like the running configuration of the board

## Board to Server
Communications started by the board to the server asking for something
All these communications have some shared data sent:

 - code: the code of the request, later defined
 - board_id: the id of the board
 - token: the access token of the user
<hr>

### Code
The code is a integer value that specify what requested by the board to the server
Here is the list of the code and the relative request
|Code|Name|Description|
|--|--|--|
|0x0001|board_server_next_animation|The board is requesting the next animation to play|
|0x0003|board_server_send_sync|The board is sending is it's configuration information in order to sync to the server store information|
|0x0005|board_server_specific_animation|The board is requesting a specific animation ( not the next one )|
|0x0007|board_server_get_sync|The board is requesting to get it's configuration to the server|

<hr>

### ( 0x0001 ) board_server_next_animation
The board sends the following data using a **GET** request

 - code: 0x0001
 - board_id
 - token
The server will respond with the **JSON** of the animation like specified

**Example**
http://192.136.60.75:81/?code=1&board_id=1&token=648801b60d1395da07cb1cd506a5d64a83984455

<hr>

### ( 0x0003 ) board_server_send_sync
The board sends the following data using a **GET** request

 - code: 0x0003
 - board_id
 - token
The other information that the board will send change based on witch configuration datum is being synced. This data can be:
 - led: the number of the led of the board

**Example**
<hr>

### ( 0x0005 ) board_server_specific_animation
The board sends the following data using a **GET** request

 - code: 0x0005
 - board_id
 - animation_name: the name of the animation that the board is requesting
 - token
The server will respond with the **JSON** of the animation like specified

**Example**
http://sleds.com:81/?code=7&board_id=1&animation_name=Test_two&token=648801b60d1395da07cb1cd506a5d64a83984455

<hr>

### ( 0x0007 ) board_server_get_sync
The board sends the following data using a **GET** request

 - code: 0x0005
 - board_id
 - token
The server will respond with a **JSON** containing the configuration of the board

**Example**
http://sleds.com:81/?code=7&board_id=1&token=648801b60d1395da07cb1cd506a5d64a83984455

### Errors
The server may also respond with a **ERROR JSON**, containing the reason of the error.
If the error can contain sensitive information a **EMPTY JSON** will be returned.
<hr>

## Special Communication 

### Responding
The board GET request may containing a "responding" parameter.
If this parameter is set to a **code** it means that the board is making this request because has received the message by the server ( maybe shared by other boards ) to make the request of that specific code

## Server to Board
