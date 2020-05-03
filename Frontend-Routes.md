#### Components Tree:
* `Root`
  - `App`
    - `Nav Bar`
    - (main component goes here)



#### Routes:
* `/`
  - `Splash`
* `/channels/@me`
  - `Friends Bar`
    - `Direct Messages`
  - `Friends Nav Bar` to see online friends, all friends, pending friends, blocked friends, and an add friend button
  - `component` that renders content depending on which tab is clicked above
* `/channels/@me/:serverId/:channelId`
  - `server`
  - `channel`
    - `Channel Messages`
  - `online/offline members`
* `/channels/@me/:userId`
  - `Direct Messages` with user specified by id
