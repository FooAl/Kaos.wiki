## Frontend Routes

The components exist like this
* Root
  * App
    * ServerList
    * ChannelList
    * Chat
    * UserList

The routes here render on the screen
* /

* /login

* /register

* /me

* /servers
  * ServerIndex
    * ServerIndexItem

* /servers/:server_id
  * ServerHeader

* /servers/:server_id/users
  * ServerUserIndex
    * ServerUserIndexItem

* /channel/:server_id/:channel_id
  * ServerChannelIndex
    * ServerChannelIndexItem
