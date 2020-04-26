### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
#### users
* `GET /api/users/currentUser` - show's current user's info
* `POST /api/users` - sign up
* `GET /api/users/find` - finds a user by username
* `PATCH /api/users/:userId` - edit an existing user
* `DELETE /api/users/:userId` - delete an existing user

#### session
* `POST /api/session` - login user
* `DELETE /api/session` - logout user

#### servers
* `POST /api/servers` - create a server
* `DELETE /api/servers/:serverId` - destroy a server
* `GET` /api/servers` - gets all servers
* `GET` /api/servers/:serverId - gets a server

#### channels
* `POST /api/channels` - create a channel
* `DELETE /api/channels/:channelId` - destroys a channel
* `PATCH /api/channels/:channelId` - edits a channel (eg. `channelName`)

#### messages
* `POST /api/channelMessages/new`

#### direct messages
