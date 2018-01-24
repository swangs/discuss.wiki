# Component Hierarchy

### Log In ( /login )
![login](https://i.imgur.com/HZIaETS.jpg)
* App
  * Session Form Container
    * Session Form

### User/PM Page ( /@me/pmId )
![userpage](https://i.imgur.com/JpeYVuK.png)
* App
  * ServerContainer
    * Servers
  * PMListContainer
    * PMs
  * PMContainer
    * PM View
    * PM Input Form

### Server/Channel Page ( /servId/chanId )
![serverpage](https://i.imgur.com/ejXeWUI.png)
* App 
  * ServerContainer 
    * Servers
  * ChannelContainer
    * Chanels
  * ChatContainer
    * Chat View
    * Chat Input Form
