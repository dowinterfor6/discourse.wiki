# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### **`users`**
* `GET /api/users` - returns a list of all users within a channel (?)
* `POST /api/users` - sign up
### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### **`servers`**
* `GET /api/servers` - returns list of servers that `current_user` is in
* `GET /api/servers/:id` - returns server information (list of channels)
* `POST /api/servers` - creates a server with `current_user` as the owner
* `PATCH /api/servers/:id` - edit a server where the `current_user` is the owner
* `DELETE /api/servers/:id` - remove a server where the `current_user` is the owner
### **`channels`**
* `POST /api/servers/:server_id/channels` - add a channel to server
* `DELETE /api/servers/:server_id/channels` - remove a channel from server

Note: channels do not need a `GET` route because it can only exist within servers, and information will be rendered with `api/servers/show.json.jbuilder` view. 
### **`messages`**
* `GET /api/messages` - returns all messages sent to and from `current_user`, grouped by sender/groups
* `POST /api/messages` - creates a new message connection between `current_user` and specified recipient(s)

Note: messages will be routed in this manner until evaluation of Action Cable has been made.