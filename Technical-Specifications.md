

# Web Services
## Communication
The board and the server communicate using **API** calls
There are two main type of API communications:

 - **Board to Server**: is the most common and is the board that asks the server for information like email or configuration information;+
 - **Server to Board**: is less common, the server asks the board for information like the running configuration of the board;
 - **General**: general access API calls, everyone can make this calls, and are used to get information about the animation system of a user;

## Board to Server
Communications started by the board to the server asking for something
All these communications have some shared data sent:

 - code: the code of the request, later defined;
 - board_id: the id of the board;
 - token: the access token of the user;
<hr>

### Code
The code is a integer value that specifies what requested by the board to the server
Here is the list of the codes and the relative request
|Code|Name|Description|
|--|--|--|
|0x0001|board_server_next_animation|The board is requesting the next animation to play|
|0x0003|board_server_send_sync|The board is sending is it's configuration information in order to sync to the server store information|
|0x0005|board_server_specific_animation|The board is requesting a specific animation ( not the next one )|
|0x0007|board_server_get_sync|The board is requesting to get it's configuration to the server|
<hr>

### ( 0x0001 ) board_server_next_animation
The board sends the following data using a **GET** request

 - code: 0x0001;
 - board_id;
 - token;
The server will respond with the **JSON** of the animation like specified

**Example**
http://sleds.com:81/?code=1&board_id=1&token=648801b60d1395da07cb1cd506a5d64a83984455

<hr>

### ( 0x0003 ) board_server_send_sync
The board sends the following data using a **GET** request

 - code: 0x0003;
 - board_id;
 - token;
The other information that the board will send change based on witch configuration datum is being synced. This data can be:
 - led: the number of the led of the board

**Example**
<hr>

### ( 0x0005 ) board_server_specific_animation
The board sends the following data using a **GET** request

 - code: 0x0005;
 - board_id;
 - animation_name: the name of the animation that the board is requesting;
 - token;
The server will respond with the **JSON** of the animation like specified

**Example**
http://sleds.com:81/?code=7&board_id=1&animation_name=Test_two&token=648801b60d1395da07cb1cd506a5d64a83984455

<hr>

### ( 0x0007 ) board_server_get_sync
The board sends the following data using a **GET** request

 - code: 0x0005;
 - board_id;
 - token;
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
## General
Communications that can be started by the board, the server or any other terminal.
With this API the client requests he's information about the animation system, like requiring he's sub-playlists or animations.
All this calls have some shared data sent:

 - code: the code of the request, later defined;
 - token: the access token of the user;

### Code
The code is an integer value that specifies what requests by the client to the server
Here is the list of the codes and the relative request
|Code|Name|Description|
|--|--|--|
|0x2001|general_get_sub_playlists|The client is requesting all the he's sub-playlist
|0x2003|general_get_animations_of_sub_playlist|The client is requesting all the animation of one of he's sub-playlists

<hr>

### ( 0x2001 ) general_get_sub_playlists
The client sends the following data using a **GET** request

 - code: 0x2001;
 - token;

The server will responds with a **JSON** containing an dictionary of the sub-playlists with pairs of key:value like following: *"sub_playlist_id": "sub_playlist_name"*

**Example**

<hr>

### ( 0x2003 ) general_get_animations_of_sub_playlist
The client sends the following data using a **GET** request

 - code: 0x2003;
 - sub_playlist_id: the id of the sub_playlist where to get the animations;
 - token;

The server will responds with a **JSON** containing an dictionary of the animations with pairs of key:value like following: *"animation_id": "animation_name"*

**Example**

<hr>

### Errors
The server may also respond with a **ERROR JSON**, containing the reason of the error.
If the error can contain sensitive information a **EMPTY JSON** will be returned.

<hr>
