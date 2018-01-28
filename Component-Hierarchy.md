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
    * @me button
    * Servers
    * Server form button
  * DMListContainer
    * SearchUser Form
    * DM index
    * logout button
  * DMContainer
    * Nav
    * Channel view
    * Message input form

### Server/Channel Page ( /serverId/channelId )
![serverpage](https://i.imgur.com/ejXeWUI.png)
* App 
  * ServersContainer 
    * @me button
    * Servers
    * Server form button
  * ServerContainer
    * Server Info button
    * Channels index
    * logout button
  * ChannelContainer
    * Nav
    * Channel view
    * Message input Form
  * Server's user index

