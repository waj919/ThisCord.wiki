# Backend Routes

# `HTML` 
* `GET /` `StaticPagesController#root`
 
# API Endpoints

# `Session`

* `POST /api/session` logs in the user
* `DELETE /api/session` logs out the user from current session and resets session token

# `Users`

* `GET /api/users/:id` returns the user's information for when you click on a user profile
* `GET /api/users/:id/servers` returns all servers that a user is a part of
* `POST /api/users` signs up the users, adds them to the database, logs them in 
* `UPDATE/api/users/:id` edits the users information only when they are logged in and and updates database 
* `DELETE /api/users/:id` deletes the user and their information

# `Server`

* `GET /api/servers` returns all the servers
* `GET /api/servers/:id` gets the servers members and channels
* `POST /api/servers` creates a new server, and adds it to the database
* `UPDATE /api/servers/:id` edits server settings, and updates database 
* `DELETE /api/servers/:id` deletes the server

# `Channel`

* `GET /api/channels/:id` gets the channel information and its messages
* `POST /api/channels` creates a new channel and adds it to the database
* `UPDATE /api/channels/:id` edits channel settings and updates database 
* `DELETE /api/channels/:id` deletes the channel

# `Messages`

* `POST /api/messages` creates a new message, and adds it to the database
* `UPDATE /api/messages/:id` edits the message and updates database 
* `DELETE /api/messages/:id` deletes the message

