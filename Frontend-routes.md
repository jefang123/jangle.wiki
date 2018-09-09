* Root 
  * App 
    * Nav
    * Components

## Component Routes
* "/"
  * HomeServer (depends on current user)
* "/login"
  * SessionForm
* "home"
  * ServerIndex
  * ServerIndexItem 
  * ChannelIndex 
  * ChannelIndexItem 
  * MessageIndex 
  * MessageIndexItem
  * UserIndex 
  * UserIndexItem
* "/signup"
  * SessionForm
* "/channel/new"
  1. ChannelForm
* "/server/new"
  1. ServerForm
* "/user/:userid"
  1. UserShow
