

# Web Services
## Communication
The board and the server communicate using **API** calls
There are two main type of API communications:

 - **Board to Server**: is the most common and is the board that asks the server for information like email or configuration information;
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
This type of communication **does not consist in starting HTTP/S communications** with the boards, but with **notifying an already connecting board** ( with a board-server communication ) that the server want's a board to make a specific request.
This is made adding the "**Asking**" key in a response JSON of a board-server request.
Inside this key's value there will be another 2 key-value containing the code of the requests that the board has to make and the id of the board that has to make the request.
Here is how the JSON will be composed:

    {
	    "Asking": [ {
		    "Code": board_server_request_code,
		    "Board": board_id
	    } ]
    }

When a board finds this "Asking" key will first check if the "Board" values is the same of it's id, in this case the board will make the request corresponding to the value of "Code", otherwise the board will **broadcast** the request. The boards that receive the broadcasted message will check the value of "Board" with theirs' code and if it is the same will respond, otherwise they will ignore it.
When a board is responding to this kind of message will add a "Responding" parameter to the GET request. In this will be stored the code of the request that the board is making ( redundant ).
When the server receives a call containing that parameter will detect that the board has not to be notified anymore.
If no board responds to the previous steps that server will add once more the "Asking" element until it has boards to notify.
This element is only sent to the boards of the same cluster.
The "Asking" element is an array because the server may need to notify more boards.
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

The server will responds with a **JSON** containing an dictionary of the sub-playlists with pairs of key:value like following:

    {
	    [
		    {
			    "id": "sub_playlist_id",
			    "name": "sub_playlist_name"
		    }
	    ]
    }

**Example**

<hr>

### ( 0x2003 ) general_get_animations_of_sub_playlist
The client sends the following data using a **GET** request

 - code: 0x2003;
 - sub_playlist_id: the id of the sub_playlist where to get the animations;
 - token;

The server will responds with a **JSON** containing an dictionary of the animations with pairs of key:value like following:

    {
	    [
		    {
			    "id": "animation_id",
			    "name": "animation_name"
		    }
	    ]
    }

**Example**

<hr>

### Errors
The server may also respond with a **ERROR JSON**, containing the reason of the error.
If the error can contain sensitive information a **EMPTY JSON** will be returned.

<hr>
