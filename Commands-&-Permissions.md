## Kingdoms commands & permissions

***

* [Admin Commands](#admin-commands-kingdomsadmin-top)
* [User Commands](#user-commands-top)
* [Permissions](#signs-top)

[Addons](#addons-top)
* [ChatColor](#chatcolor-commands-top)

### Admin Commands (kingdoms.admin.*) [(top)](#kingdoms-command--permissions)
| Admin Commands | Description | Permission | 
| :--- | :--- | :--- |
| /kdadmin help <page> | Display the help pages | kingdoms.admin.help |
| /kdadmin kingdoms | List all kingdoms | kingdoms.admin.list |
| /kdadmin createkigndom <kingdom> | Create a kingdom | kingdoms.admin.createkingdom |
| /kdadmin removekingdom <kingdom> | Remove a kingdom | kingdoms.admin.removekingdom |
| /kdadmin info <kingdom> | Show all info about the kingdom | kingdoms.admin.info |
| /kdadmin setking <player> <kingdom> | Set the king for the kingdom | kingdoms.admin.setking |
| /kdadmin addduke <player> <kingdom> | Add a duke for the kingdom | kingdoms.admin.addduke | 
| /kdadmin addgeneral <player> <kingdom> | Add a general for the kingdom | kingdoms.admin.addgeneral |
| /kdadmin addsoldier <player> <kingdom> | Add a soldier for the kingdom | kingdoms.admin.addsoldier | 
| /kdadmin addpeasant <player> <kingdom> | Add a peasant for the kingdom | kingdoms.admin.addpeasant |
| /kdadmin removeduke <player> <kingdom> | Remove a duke for the kingdom | kingdoms.admin.removeduke |
| /kdadmin removegeneral <player> <kingdom> | Remove a general for the kingdom | kingdoms.admin.removegeneral |
| /kdadmin removesoldier <player> <kingdom> | Remove a soldier for the kingdom | kingdoms.admin.removesoldier |
| /kdadmin removepeasant <player> <kingdom> | Remove a peasant for the kingdom | kingdoms.admin.removepeasant |
| /kdadmin setprefix <prefix> <kingdom> | Set the prefix for the kingdom | kingdoms.admin.setprefix |
| /kdadmin setkingprefix <prefix> | Set the king prefix | kingdoms.admin.setkingprefix |
| /kdadmin setdukeprefix <prefix> | Set the duke prefix | kingdoms.admin.setdukeprefix |
| /kdadmin setgeneralprefix <prefix> | Set the general prefix | kingdoms.admin.setgeneralprefix |
| /kdadmin setsoldierprefix <prefix> | Set the soldier prefix | kingdoms.admin.setsoldierprefix |
| /kdadmin setmessageprefix <prefix> | Set the message prefix | kingdoms.admin.setmessageprefix |
| /kdadmin addally <ally> <kingdom> | Add an ally for the kingdom | kingdoms.admin.addally |
| /kdadmin addenemy <enemy> <kingdom> | Add an enemy for the kingdom | kingdoms.admin.addenemy |
| /kdadmin removeally <ally> <kingdom> | Remove an ally for the kingdom | kingdoms.admin.removeally |
| /kdadmin removeenemy <enemy> <kingdom> | Remove an enemy for the kingdom | kingdoms.admin.removeenemy |
| /kdadmin about | Show all information about the plugin | - |
| /kdadmin reload | Reload the configuration files | kingdoms.admin.reload |

## User commands [(top)](#kingdoms-commands--permissions)
| User commands | Description | Rank |
| :--- | :--- | :--- |
| /kd help <page> | Show the help pages | - |
| /kd invite <player> | Invite a player to your kingdom | King |
| /kd kick <player> | Kick a player out of your kingdom | King |
| /kd info | Show all info about your kingdom | King |
| /kd leave | Leave your current kingdom | - |
| /kd makeking <player> | Make the player the king of your kingdom | King |
| /kd makeduke <player> | Make the player a duke of your kingdom | King |
| /kd makegeneral <player> | Make the player a general of your kingdom | King |
| /kd makesoldier <player> | Make the player a soldier of your kingdom | King |
| /kd makepeasant <player> | Make the player a peasant of your kingdom | King |
| /kd requestally <kingdom> | Request to be ally with the kingdom | King |
| /kd acceptally <kingdom> | Accept the ally request | King |
| /kd denyally <kingdom> | Deny the ally request | King |
| /kd declareenemy <kingdom> | Make the kingdom an enemy | King |
| /kd setspawn | Set the kingdom spawn | King |
| /kd neutral <kingdom> | Make the kingdom neutral | King |
| /kd acceptinvite <kingdom> | Accept the invitation | - | 
| /kd denyinvite <kingdom> | Deny the invitation | - |
| /kd spawn | Telepor to the kingdom spawn | - |

### Permissions [(top)](#kingdoms-commands--permissions)
| Description | Permission |
| :--- | :--- |
| Create teleport signs | kingdoms.admin.sign.create |
| Open protected chests | kingdoms.admin.chest.protected |
| Teleport permission (teleport to all kingdoms | kingdoms.sign.teleport |

## Addons [(top)](#kingdoms-commands--permissions)
### ChatColor Commands [(top)](#kingdoms-commands--permissions)
| ChatColor Commands | Description | Permission |
| :--- | :--- | :--- |
| /chatcolor | Open the gui menu | kingdoms.chatcolor |
|  | Allow bold modifier | kingdoms.chatcolor.bold |
|  | Allow underlined modifier | kingdoms.chatcolor.underlined |
