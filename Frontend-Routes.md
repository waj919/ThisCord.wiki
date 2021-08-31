# Organization for Frontend Components:
* Root 
  * App
    * `NavLinks`
    * `ServersSidebar`
    * [Main Component]
    * `Footers`


The following routes will be defined in the `App` Component, and will render the componenets as the [Main Component] above.


# Logged In
* `/server/:server_id`
  * `ServerSettings`
  * `Channels`
  
* `/channel/channel_id`
  * `TextChannels`
    * `TextChannelItem`
  * `ChatIndex`
    * `ChatIndexItem`

* `dm/:dm_id`
  * `MessagesIndex`
     * `MessagesIndexItem`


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




  


 



  

