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
| tradesystem.notify         | Notify players when there is an update available |
| tradesystem.modify         | Manage the trade system and its layouts          |
| tradesystem.log            | Access created logs                              |
| tradesystem.trade          | Allow accepting and denying trade requests       |
| tradesystem.trade.initiate | Allow sending trade requests                     |