# Compatibility

| Plugin version | SimHub versions | ACC versions    |
|----------------|-----------------|-----------------|
| 1.4.0 ..       | 8.3.0 ..        | 1.x.x ..        |
| 1.3.2 .. 1.3.3 | 8.3.0 ..        | 1.x.x .. 1.9.5  |
| 1.3.0 .. 1.3.1 | 8.3.0 ..        | 1.x.x .. 1.9.2  |
| .. 1.2.3       | .. 8.2.3        | 1.x.x .. 1.8.21 |

# Other

- No data available
    - Check the property `DynLeaderboardsPlugin.IsBroadcastClientConnected`
    - If it's `False` then the plugin couldn't connect to ACC and you need to leave and rejoin the session. This can sometimes happen if you close SimHub and reopen it without leaving the session. 
    - If it's `True` then the plugin haven't just recieved the first update and you need to wait a bit.