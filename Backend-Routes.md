## Backend Routes

# HTML 
* `GET /` `StaticPagesController#root`
 
# API Endpoints

# `Session`

* `POST /api/session` logs in the user
* `DELETE /api/session` logs out the user from current session and resets session token

# `Users`

* `GET /api/users/:id` returns the user's information, their direct messages, their friends, and servers they are in
* `POST /api/users` signs up the users and logs them in
* `UPDATE/api/users/:id` edits the users information when logged in
* `DELETE /api/users/:id` deletes the user and their information

# `Server`

* `GET /api/servers` gets all servers from database
* `GET /api/servers/:id` gets the servers members, channels and all its information
* `POST /api/servers` creates a new server
* `UPDATE /api/servers/:id` edits server settings 
* `DELETE /api/servers/:id` deletes the server

# `Channel`

* `GET /api/channels/:id` gets the channel information and its messages
* `POST /api/channels` creates a new channel
* `UPDATE /api/channels/:id` edits channel settings 
* `DELETE /api/channels/:id` deletes the channel

# `Messages`

* `POST /api/messages` creates a new message 
* `UPDATE /api/messages/:id` edits the message
* `DELETE /api/messages/:id` deletes the message

# `Direct Messages`

* `POST /api/dms` creates a new direct message
* `GET /api/dms/:id` returns the messages in that specific direct message
* `DELETE /api/dms/:id` deletes the direct message 


