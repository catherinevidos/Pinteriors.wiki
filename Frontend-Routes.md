- Root
  - App
    - NavBar
    - (main component)
    - Footer


The following routes, defined in App, will be children of the Main Component.

- `/`
  - `- Splash`

- Modal 
  - `/login`
  - `- SessionForm`
  - `/signup`
  - `- SessionForm`

`/feed`
`- DiscoverNewPins`

`/users/:userId`

`- ProfileComponent`

`- BoardIndex`

`-BoardIndexItem`

`/users/boards`

`- NewBoardForm`

`/users/pins`

`- PinIndex`

`-PinIndexItem`

`-CreatePin`


`/users/pins/:pinId`

`- EditPin`

`- DeletePin`

`/users/followers`

`- ShowFollower`

`/users/following`

`- ShowFollowing`

