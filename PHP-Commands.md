> **Legacy:** this page is about the old PHP version of PocketCloud (branch [`v4`](https://github.com/PocketCloudSystem/PocketCloud/tree/v4)). The Java version is documented on [Home](Home).

## NOTE: **BOLD** Arguments = Required (Cloud)
| Usage                                            | Description                                       | Area        |
|--------------------------------------------------|---------------------------------------------------|-------------|
| exit                                             | Stops the cloud & the running servers             | General     |
| help                                             | Get a list of all commands                        | General     |
| list                                             | Get a list of all servers, players & templates    | General     |
| create **[name]** [type (server, proxy): server] | Create a template                                 | Template    |
| delete **[template]**                            | Delete a template                                 | Template    |
| edit **[template]** **[key]** **[value]**        | Create a template                                 | Template    |
| maintenance **[add, remove, list]** [player]     | Add/Remove a player to/from the maintenance list  | Maintenance |
| start **[template]** [count: 1]                  | Start a server                                    | Server      |
| stop **[template, server, all]**                 | Stop a server, template or all servers            | Server      |
| save **[server]**                                | Copy the server files to the template             | Server      |
| execute **[server]** **[commandLine]**           | Send a command to a server                        | Server      |
| enable **[plugin]**                              | Enable a plugin                                   | Plugin      |
| disable **[plugin]**                             | Disable a plugin                                  | Plugin      |
| plugins                                          | Get a list of all plugins                         | Plugin      |
| kick **[player]** [reason]                       | Kick a player                                     | Player      |

## NOTE: **BOLD** Arguments = Required (CloudBridge)
| Usage                                | Description                             | Permission                   |
|--------------------------------------|-----------------------------------------|------------------------------|
| /cloud **[start, stop, save, list]** | Manage the servers in-game              | pocketcloud.command.cloud    |
| /cloudnotify                         | Activate/Deactivate your notifications  | pocketcloud.command.notify   |
| /transfer **[server]** [player]      | Transfer a player to a server           | pocketcloud.command.transfer |