# Libraries Used
The server connection was made using the FizzySteamworks, Steamworks, and Mirror libraries.

# Custom Network Manager
The server connection is established through the CustomNetworkManager which uses Fizzy Steamworks to establish the connection to the Steam EXE and from there a connection to the Steam Server. It puts the players into a list so other connections can determine who they are connected to. It also set's the players Steam related variables like their player name, player ID, and connection ID. It also contains a way to change scenes and distribute that to other players.
[CustomNetworkManager.txt](https://github.com/DarthCooper/FBLA-Computer-Game-And-Simulation-2023-2024/files/12709376/CustomNetworkManager.txt)

# Steam Lobby
Here is how players make lobbies and join lobbies. It ensures that the Steam EXE is running and then creates a series of callbacks. These callbacks are called by the Steam server and then returned to the user, granting them a series of useful variables like the connection ID, lobby ID, connection status, Host Address (not really necessary but helpful), etc. The methods do exactly as what the name suggests, but they all focus on allowing the user to be able to communicate to the Steam servers and having those servers respond.
[SteamLobby.txt](https://github.com/DarthCooper/FBLA-Computer-Game-And-Simulation-2023-2024/files/12709415/SteamLobby.txt)

# Lobbies List Manager
This is used to display all of the open lobbies on the steam server. It gets the list of lobbies from the SteamLobby file, which gets it from a callback. It then runs through like 120 of the found lobbies (Not sure why 120 just seemed like a good number, we all love those little magic numbers right) creating a new object for each lobby. It then sets some variables in the newly created lobby. All this one does is find lobby and display said lobby. 
[LobbiesListManager.txt](https://github.com/DarthCooper/FBLA-Computer-Game-And-Simulation-2023-2024/files/12709430/LobbiesListManager.txt)

# Lobby Data Entry
This one is simple -- it takes the variables given from the LobbiesListManager, and then displays it. It also lets a button be clicked to join the lobby this is representing. That's it. That's its sole purpose. 
[LobbyDataEntry.txt](https://github.com/DarthCooper/FBLA-Computer-Game-And-Simulation-2023-2024/files/12709435/LobbyDataEntry.txt)

# Lobby Controller
Now onto the actual lobby. It looks intimidating but is actually quite simple. It displays the lobby info to the player, so the player can see the name and ID of the lobby (I don't actually show ID, but the variable is set). From here the player items are created for each connection. The script starts off with creating the host object and setting its variables, then checks the client's connection and if that's secure it sets their variables. From here the player stats are displayed so other players can see each other's gamertag, and profile picture. This script also goes into effect when a player leaves resulting in them being removed from all instances and their player object being destroyed. Since there are multiple players now, we need to be able to find the local player which this script does. The local player has a distinct name which we use in this script to separate it from the others.
[LobbyDataEntry.txt](https://github.com/DarthCooper/FBLA-Computer-Game-And-Simulation-2023-2024/files/12709446/LobbyDataEntry.txt)

# Player Object Controller
This script contains the player variables, creates the displays, and is the link from the player to the server and vise-versa. Creates a new object to display the desired player stats, and allows the server to recognize when the player is "Ready".
[PlayerObjectController.txt](https://github.com/DarthCooper/FBLA-Computer-Game-And-Simulation-2023-2024/files/12709455/PlayerObjectController.txt)

# Player List Item
This script is used to display the players username and steam icon. The variables are given from the Player Object Controller and then displayed in the TMP_Text prefabs (these are just a way to display strings). The player image is displayed as a Texture 2d. No idea how this works, stole it from GitHub. 
[PlayerListItem.txt](https://github.com/DarthCooper/FBLA-Computer-Game-And-Simulation-2023-2024/files/12709464/PlayerListItem.txt)



