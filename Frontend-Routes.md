# Organization for Frontend Components:
* Root 
  * App
    * `NavLinks`
    * `ServersSidebar`
    * [Main Component]


The following routes will be defined in the `App` Component, and will render the components as the [Main Component] above.


# Logged In
* `/servers/home`
  * `ServersIndex`
  * `NewServerForm`
* `/channels/:serverId/:channelId`
  * `ServerSettings`
  * `Channels`
    * `ChannelsIndex`
       * `ChannelsIndexItem`
  * `TextChannels`
    * `TextChannelItem`
    * `ChatIndex`
      * `ChatIndexItem`
      * `MessageForm`
        * `NewMessageItem`
        * `EditMessageIndex`
* `/servers/all`
  * `JoinServerIndex` 
* `/servers/:@me`
  * `DMIndex`
    * `DMIndexItem`
    * `MessageForm`
      * `NewMessageItem`
      * `EditMessageIndex`




# Not Logged In

* `/`
  * `SplashContent`
* `/login`
  * `LoginForm`
* `/signup`
  * `SignupForm`

# Modals:
* Settings
* Log In
* Create Invite
* Profile




  


 



  

