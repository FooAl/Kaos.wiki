## HTML
* GET / StaticPagesController#root

## API Endpoints

# users
* GET /api/users - user list
* GET /api/user/:user_id - user profile
* PATCH /api/user/:user_id - edit user profile
* POST /api/users - sign up

# session
* POST /api/session - log in
* DELETE /api/session - log out

# servers
* GET /api/servers - list of servers
* GET /api/servers/:server_id - show a server
* POST /api/servers - create server
* DELETE /api/servers - delete server
* PATCH /api/servers/:server_id - edit a server's info

# channels
* GET /api/server/:server_id/channels - list of channels on server
* GET /api/server/:server_id/channel/:channel_id - render channel
* PATCH /api/server/:server_id/channel/:channel_id - edit channel
* POST /api/server/:server_id/channels - create channel
* DELETE /api/server/:server_id/channel/:channel_id - delete channel

# messages
* GET /api/server/:server_id/channel/:channel_id/messages - list of messages in channel
* PATCH /api/server/:server_id/channel/:channel_id/message/:message_id - edit message
* DELETE /api/server/:server_id/channel/:channel_id/message/:message_id - delete message

# user_server_links
* POST /api/user_server_links - add user to server
* DELETE /api/user_server_links - remove user from server

# friends_links
* POST /api/friend_links - make two users friends
* DELETE /api/friend_links - make two users not friends

# roles *Bonus*
* GET /api/server/:server_id/roles - list of roles on a server
* GET /api/server/:server_id/role/:role_id - role information
* POST /api/server/:server_id/roles - create a new role
* DELETE /api/server/:server_id/roles - delete a role
* PATCH /api/server/:server_id/role/:role_id - edit a role


# user_roles_links *Bonus*
* POST /api/user_role_links - assign a role to a user
* DELETE /api/user_role_links - remove a role from a user