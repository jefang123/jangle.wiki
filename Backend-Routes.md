## HTML
* `GET /` StaticPagesController#root

## API Endpoints

### `users`
* `GET /api/users` -for displaying current users in server
* `POST /api/users` -sign up 
* `GET /api/users/:userid` -show user

### `session`
* `POST /api/session` -login
* `DELETE /api/session` -logout

### `servers`
* `POST /api/servers` -new server/join server 
* `DELETE /api/servers` -leave server 
* `PATCH /api/servers/:serverid` -edit server(name)
* `GET /api/servers` -index of servers
* `GET /api/servers/:serverid` -show server

### `channels`
* `POST /api/channels` - new channel 
* `DELETE /api/channels/:channelid` - delete channel
* `PATCH /api/channels/:channelid` - edit channel(name)
* `GET /api/channels` -index of channels
* `GET /api/channels/:channelid` -show channel

### `messages`
* `POST /api/messages` -new message
* `DELETE /api/messages/:messageid` -delete message
* `PATCH /api/messages/:messageid` -edit messages
* `GET /api/messages` -index of messages 
* `SHOW /api/messages/:messageid` -show message