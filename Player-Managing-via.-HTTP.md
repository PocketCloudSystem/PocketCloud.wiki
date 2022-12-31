# Kick a player
```php
# "reason" is optional and default set to an empty string
createRequest("player/kick/", "POST", ["identifier" => "PLAYERNAME", "reason" => "Loser"]);
```

# Text a player [TEXT TYPES](https://github.com/PocketCloudSystem/PocketCloud/blob/main/src/pocketcloud/network/packet/impl/types/TextType.php)
```php
createRequest("player/text/", "POST", ["identifier" => "PLAYERNAME", "text" => "Loser", "text_type" => "TEXT_TYPE"]);
```

# Get details about a player
```php
createRequest("player/get/", "GET", ["identifier" => "PLAYERNAME"]);
```

# List all players
```php
createRequest("player/list/", "GET");
```