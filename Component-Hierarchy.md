# Component Hierarchy

### Log In ( /login )
![login](https://i.imgur.com/HZIaETS.jpg)
* App
  * Session Form Container
    * Session Form

### User/PM Page ( /@me/channelId )
![userpage](https://i.imgur.com/JpeYVuK.png)
* App
  * ServersContainer
    * Servers
  * PMListContainer
    * SearchUser Form
    * PMs
  * PMContainer
    * Nav
    * PM View
    * PM Input Form

### Server/Channel Page ( /serverId/channelId )
![serverpage](https://i.imgur.com/ejXeWUI.png)
* App 
  * ServersContainer 
    * Servers
  * ChannelsContainer
    * CurrentChannel
    * Chanels
  * ChatContainer
    * Nav
    * Chat View
    * Chat Input Form
  * UsersContainer
    * CurrentUsers
