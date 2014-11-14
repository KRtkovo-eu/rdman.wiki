Database file is text file where each node is on one line with all its fields separated by semicolon. Syntax is like CSV file.

## Example:
sources.rdman
>     New node;127.0.0.1;3389;FALSE;FALSE;1024;768;Other;unknown system;Example of remote node stored in Remote Desktop Manager.
    Web server #01;127.0.0.1;3389;False;False;1024;768;Linux;unknown system;Node description
    Web server #02;127.0.0.1;3389;False;False;1024;768;Linux;unknown system;Node description
    Office computer;127.0.0.1;3389;False;False;1024;768;Windows;unknown system;Node description
    Tablet;127.0.0.1;3389;False;False;1024;768;Android;unknown system;Node description
    Laptop;127.0.0.1;3389;False;False;1024;768;MacOS;unknown system;Node description

Database file containes fields:
* nodeName
* nodeIP
* nodePort
* nodeFullscreen
* nodeMultimon
* nodeWidth
* nodeHeight
* nodeSystem
* nodeSystemVersion
* nodeDescription
* nodeConnectOver
* nodeViewerPath
* nodeViewerArgs

