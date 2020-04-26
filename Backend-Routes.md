### HTML
* `GET /` `StaticPagesController#root`


### API Endpoints
#### `users`
* Custom Routes
  - `GET /api/users/currentUser` - get current user's info
  - `GET /api/users/find/{username}` - finds a user by username

* Restful Routes
  - `POST /api/users` - sign up a new user
  - `PATCH /api/users/:userId` - edit an existing user
  - `DELETE /api/users/:userId` - delete an existing user

#### `session`
* `POST /api/session` - login user
* `DELETE /api/session` - logout user

#### `servers`
* `POST /api/servers` - create a server
* `DELETE /api/servers/:serverId` - destroy a server
* `GET` /api/servers` - gets all servers
* `GET` /api/servers/:serverId - gets a server by serverId

#### `channels`
* `POST /api/channels` - create a channel
* `DELETE /api/channels/:channelId` - destroys a channel
* `PATCH /api/channels/:channelId` - edits a channel (eg. `channelName`)

#### `channelMessages`
* `POST /api/channelMessages` - posts a message on channel
* `GET /api/channelMessages` - gets all of a channel's messages

#### `direct messages`
* `POST /api/directMessages` - sends a message to another user
* `GET /api/directMessages` - gets all of the messages between two users