## Frontend Routes

The components exist like this
* Root
  * App

The routes here render on the screen

* /servers
  * ServerIndex
    * ServerIndexItem

* /servers/:server_id
  * ServerHeader

* /servers/:server_id/users
  * ServerUserIndex
    * ServerUserIndexItem

* /servers/:server_id/channels
  * ServerChannelIndex
    * ServerChannelIndexItem

* /servers/:server_id/channel/:channel_id/messages
  * ChannelMessageIndex
    * ChannelMessageIndexItem

* /servers/:server_id/channel/:channel_id/messages/new
  * MessageForm