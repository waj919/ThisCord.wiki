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


