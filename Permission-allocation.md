# Setup issues?
* Did you enable permissions in the config? ([See this](https://github.com/CodingAir/TradeSystem/wiki/Permission-allocation#permission-hint))
* Did you add all permissions on your **spigot** (fork) **server**?
* Are all permissions **added correctly** (spelling mistakes, context mistakes, group mistakes)?

# Permission hint
All **permissions are enabled** by _default_ if the plugin has to create a new Config.yml file. This means, that the default permissions used for trading will be activated and every user need them in order to use the plugin.  
Permissions can be **disabled** in the _Config.yml_.   

# Permissions
| Permission                 | Description                                      |
|----------------------------|--------------------------------------------------|
| TradeSystem.Notify         | Notify players when there is an update available |
| TradeSystem.Modify         | Manage the trade system and its layouts          |
| TradeSystem.Log            | Access created logs                              |
| TradeSystem.Trade          | Allow accepting and denying trade requests       |
| TradeSystem.Trade.Initiate | Allow sending trade requests                     |