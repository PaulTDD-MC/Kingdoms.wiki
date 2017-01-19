## Kingdoms files
Get an explanation of the files
***

* [Config file](#config-file-top)
* [Kindgoms file](#kingdom-file-top)
* [Messages file](#messages-file-top)
* [Users file](#users-file-top)


### Config file [(top)](#kingdoms-files)
```
# Default config for Kingdoms
# 
# Kingdoms
settings:
  use-kingdoms-prefix: true
  
  # Enabled worlds
  enabled-worlds:
  - world
  - world_nether
  - world_the_end
  
  # Sign lines
  signs:
    teleport:
      line-one: '&3[Kingdoms]'
      line-two: '&7%kingdom%'
    protect:
      line-one: '&3[Kingdoms]'
      line-two: '&9%allowance%'
      line-three: '&8%player%'
      
  # Configurable rank names
  rank-names:
    king: king
    duke: duke
    general: general
    soldier: soldier
    peasant: peasant
    
  # Scoreboard update time in seconds
  scoreboard-update: 6
  
  # Date format, for user file
  date-format: dd-MM-yyyy HH:mm:ss
  
  # Playtime format for on the scoreboard
  playtime-format: '%days%d, %hours%h, %minutes%m'
  
  # Cooldown section in seconds
  cooldowns:
    kd-spawn: 3600
  
  # Chests section
  chests:
    # Enable protected chests
    allow-protected-chests: true
    automatic-chest-protection: false
    # amount of chests per rank, -1 for infinite
    max-amount:
      king: -1
      duke: 5
      general: 4
      soldier: 2
      peasant: 0
      default: 0
      
requests: []
invites: []

```


### Kingdom file [(top)](#kingdoms-file)
```
# Here are all kingdoms stored

kingdoms:
  # Kingdom name
  kingdom:
    king: ''
    dukes: ''
    generals: ''
    soldiers: ''
    users: ''
    prefix: ''
    allies: ''
    enemies: ''
```

### Messages file [(top)](#kingdoms-file)
```
# Messages file for Kingdoms
# by: PaulTDD
#
# Placeholders:
# %kingdom% = target Kingdom
# %ally% = ally
# %enemy% = enemy
# %player% = player
# %prefix% = prefix
# Not all placeholders are compatible with all messages!
messages:
    kingdom-created: "&aKingdom %kingdom% has succesfully been created!"
    kingdom-removed: "&cKingdom %kingdom% has succesfully been removed!"
    kingdom-already-exists: "&cKingdom %kingdom% already exists!"

    # Rank set
    king-set: "&a%player% has been set as king for %kingdom% succesfully"
    duke-set: "&a%player% has been set as duke for %kingdom% succesfully"
    general-set: "&a%player% has been set as general for %kingdom% succesfully"
    soldier-set: "&a%player% has been set as soldier for %kingdom% succesfully"
    peasant-set: "&a%player% has been set as peasant for %kingdom% succesfully"

    # Interaction set
    ally-set: "&aAlly %ally% has been set for %kingdom% succesfully"
    enemy-set: "&aEnemy %enemy% has been set for %kingdom% succesfully"
    enemy-declared: "&aSuccesfully made %kingdom% as an enemy"

    # Already rank
    player-already-duke: "&c%player% is already a duke"
    player-already-general: "&c%player% is already a general"
    player-already-soldier: "&c%player% is already a soldier"
    player-already-peasant: "&c%player% is already a peasant"
    player-already-rank: "&c%player% already has a rank"

    # Already interaction
    kingdom-already-ally: "&c%ally% is already an ally"
    kingdom-already-enemy: "&c%enemy% is already an enemy"

    # Not rank
    player-not-duke: "&c%player% isn't a duke"
    player-not-general: "&c%player% isn't a general"
    player-not-soldier: "&cT%player% isn't a soldier"
    player-not-peasant: "&c%player% isn't a peasant"

    # Not interaction
    kingdom-not-ally: "&cKingdom %kingdom% isn't an ally"
    kingdom-not-enemy: "&cKingdom %kingdom% isn't an enemy"

    # Removed rank
    duke-removed: "&aDuke %player% has been removed for %kingdom% succesfully"
    general-removed: "&aGeneral %player% has been removed for %kingdom% succesfully"
    soldier-removed: "&aSoldier %player% has been removed for %kingdom% succesfully"
    peasant-removed: "&aPeasant %player% has been removed for %kingdom% succesfully"

    # Removed interaction
    ally-removed: "&aAlly %ally% has been removed succesfully"
    enemy-removed: "&aEnemy %enemy% has been removed 

    # New rank
    new-rank-king: "&aYou are the king of %kingdom% now"
    new-rank-duke: "&aYou are a duke of %kingdom% now"
    new-rank-general: "&aYou are a general of %kingdom% now"
    new-rank-soldier: "&aYou are a soldier of %kingdom% now"
    new-rank-peasant: "&aYou are a peasant of %kingdom% now"
    player-is-king: "&cYou are the king, use '/kd makeking' first"

    # Requests
    request-send: "&aYou have send an request to %kingdom%"
    request-accepted: "&aYour request has been accepted by %kingdom%"
    request-accepting: "&aYou have accepted %kingdom%'s request"
    request-denied: "&cYour request has been denied by %kingdom%"
    request-deniing: "&aYou have denied %kingdom%'s request"
    request-ally-recieved: "&aKingdom %kingdom% has send you an ally request"
    cannot-request-self: "&cYou can not request your own kingdom"
    already-requesting: "&cYou already send a request to %kingdom%"
    already-inviting: "&cYou already send a request to %player%"
    request-not-found: "&cYou haven't recieved an request from %kingdom%"
    kingdom-neutral: "&aSuccesfully made %kingdom% neutral"
    joined-kingdom: "&aYou have joined %kingdom%"
    kicked-player: "&aSuccesfully kicked %player%"
    kicked: "&cYou have been kicked from the kingdom %kingdom%"
    not-allowed-to-wear: "&cYou are not allowed to wear this"
    not-allowed-to-craft: "&cYou are not allowed to craft this"
    left: "&aYou left %kingdom% succesfully"
    not-in-kingdom: "&cYou are not in a kingdom"

    # Spare messages
    prefix-set: "&aPrefix has been set succesfully to %prefix%"
    kingdom-not-found: "&cKingdom %kingdom% couldn't be found!"
    player-not-found: "&c%player% couldn't be found!"
    insufficient-arguments: "&cInsufficient arguments!"
    no-permission: "&cYou are not allowed to use this command."
    command-does-not-exist: "&cThis command doesn't exist"
    must-be-king: "&cYou must be the king of %kingdom% to use this command"
    player-not-in-same-kingdom: "&c%player% must be in the same kingdom as you (%kingdom%)"
    player-already-in-kingdom: "&c%player% is already in the kingdom %kingdom%"
    inviting: "&aYou have invited %player% to %kingdom%"
    invited: "&aYou have been invited by %kingdom%"
    changed-chat-color: "&aYou changed your chat color to %color%this"
    sign-created: "&aYou have succesfully created a sign"
    sign-no-kingdom: "&cYou must insert a kingdom on line 2"
    teleported: "&aYou have been teleported to the spawn of %kingdom%"
    on-cooldown: "&cThis command is on cooldown &e(%cooldown% minutes)"
    spawnpoint-set: "&aSpawnpoint for %kingdom% has been set to %location%"
    spawn-not-set: "&cThe spawn for %kingdom% hasn't been set yet"
    spawnpoint-removed: "&aThe spawnpoint for the kingdom %kingdom% has been removed"
    chest-protected: '&cThis chest is protected'
    chest-removed: "&aChest removed"
    nickname-set: "&aYour nickname has been set to %nickname%"    
    max-chests: "&cYou have reached the max amount of protected chests"

# Prefixes
prefixes:
    king: '&f[&3&lKing&f]&8'
    duke: '&f[&3&lDuke&f]&8'
    general: '&f[&3&lGeneral&f]&8'
    soldier: '&f[&3&lSoldier&f]&8'
    message: '&f'
```

### Users file [(top)](#kingdoms-file)
```
# Users file

users:
  PaulTDD:
    Player-UUID: 63ccd124-160e-417f-85a7-fea1eb1a31aa
    rank: peasant
    kingdom: kingdom
    last-logout: 14-01-2017 13:33:00
    logout-location: world, -81, 83, 192
    total-play-time:
      minutes: 0
      hours: 0
      days: 0
    prefix: '&f'
    message-prefix: '&f'
    chests: 0
```