# Component Hierarchy

### Log In ( /login )
![login](https://i.imgur.com/HZIaETS.jpg)
* App
  * Session Form Container
    * Session Form

### User DM Page ( /@me/channelId )
![userpage](https://i.imgur.com/JpeYVuK.png)
* App
  * Servers Container
    * @me Button
    * Servers Index
    * Server Form Button
  * DM Index Container
    * User Search Container
      * User Search Form
    * DM Index
    * Logout Button
  * Messages Container
    * Nav
    * Messages Index
    * Messages Form

### Server/Channel Page ( /serverId/channelId )
![serverpage](https://i.imgur.com/ejXeWUI.png)
* App 
  * Servers Container 
    * @me Button
    * Servers Index
    * Server Form Button
  * Channels Container
    * Server Info Button
    * Channels Index
    * Logout Button
  * Messages Container
    * Nav
    * Messages Index
    * Message Form
    * Server's User Index