# Frontend Routes
Components will be organized as such: 
* `Root`
  * `App`
    * `SideBar` (server list)
    * (main component)
The following routes, defined in `App`, will render components that make up the main component.
* `/`
  * Landing page
* `/login`
  * SessionForm
* `/signup`
  * SessionForm
* `/discords`
  * `ServerIndex`
    * `ServerIndexItem`
* `/user/:userId`
  * `ProfileComponent`
  * `ServerIndex`
    * `ServerIndexItem`
* `/server/new`
  * `ServerForm`
* `/server/:serverId`
  * `ServerShow`
* `/server/:serverId:edit`
  * `ServerForm`