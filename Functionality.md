The MEDSN Server runs entirely in the Windows Command Prompt, allowing the user to manage the server and interact with Clients that are connected to it.

***
When starting the MEDSN Server program (referred to as the Server), it starts off being closed, where no connections can be made to the Server.
At all times, the user interacts the Server by typing strings into the Command Line. Plain text can be typed, and when the Server is open for connections (referred to as being _Open_), the text will be sent both to the Server chat and, and it will be relayed to every Client that is currently connected to the Server. **Before the Server can be opened, the admin password must be set**.

If you type `Hello world!`, the server will send the following string to each connected Client `SERVER: Hello world!`.

Aside from typing messages, the user has access to Commands which are typed starting with a "/" slash followed by the command name (followed by arguments/parameters depending on the command). As owner of the Server, the user has access to all server commands that Clients and Admin Clients have access to. There are also some Server-owner commands that are exclusive to the user that runs the Server application.
When accessing Client commands as Server-owner, the Server will act as a Client with the name "SERVER", and the command will be processed by the Server as if it were from a client (with admin privileges).

Aside from command results called by the Server Owner being displayed in the Server's own chat window, the Server also displays a log output for every command accessed by connected Clients. This means if a Client uses a command the result of which is not broadcast to the rest of the Server, it will be logged in the Server's own chat with a description of whether the command failed or ran successfully, as well as which Client called it and what the attempted parameters were.

***
Server-owner commands:
These commands are exclusive to the Server Owner and rank higher than admin privileges.
* **/help**: Displays a list of the Server Owner commands.
* **/exit** or **/quit**: Used to quit the Server and close the program. This is used instead of clicking the "close window" button at the top right of the window frame, as otherwise the connected Clients may not be properly informed that the Server has been closed.
* **/open**: Used to open the Server. Note that the Server can not open if an admin password has not been set, or if the Server is already opened.
* **/close**: Used to close the Server. Note that the Server can not close if it is already closed.
* **/setadminpass**: Used to set the admin password for the server. This should be done at least once before the Server is opened.
* **/state**: Used to get the current state of the server, whether it is Open or Closed (or Opening and Closing).

***
Server-side commands:
* **/serverhelp**: Displays a list of the Server-side commands for the Client that called the command.
* **/listclients**: Returns a list of all the Clients (by username) that are currently connected to the server for the Client that called the command.
* **/say**: Used to express a feeling or state of being. For example, as Server-owner, typing `/say feels triumphant` will display the message as `SERVER feels triumphant` to all Clients on the Server.

***
Admin commands:
These commands are only accessible if the Client that calls them is connected to the Server as an admin (by having connected with the correct admin password). The commands are used to police the Server, for example by being able to disconnect certain Clients (kicking them) or banning them from the server entirely (which will reject them from reconnecting to the Server)
* **/kickname**: Used to kick a Client from the Server (granted the given Client is connected to the server) by providing their username.
* **/kickip**: Used to kick a Client from the Server (granted the given Client is connected to the server) by providing their IP address.
* **/banname**: Used to ban a Client from the Server by providing their username. The resulting username is then banned from appearing on the Server.
* **/banip**: Used to ban a Client from the Server by providing their IP address. The resulting IP address is then banned from appearing on the Server.
* **/pardonname**: Used to pardon (unban) a Client from the Server by providing their username.
* **/pardonip**: Used to pardon (unban) a Client from the Server by providing their IP address.
* **/clientip**: Used to acquire the IP address of a connected Client by providing their username.
