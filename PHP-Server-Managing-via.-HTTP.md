> **Legacy:** this page is about the old PHP version of PocketCloud (branch [`v4`](https://github.com/PocketCloudSystem/PocketCloud/tree/v4)). The Java version is documented on [Home](Home).

# Start Server
```php
# "count" is optional and set to 1 by default
createRequest("server/start/", "POST", ["template" => "Lobby", "count" => 1]);
```

# Stop Server
```php
# With "identifier" you can provide "server" to stop a specific server, "template" to stop a specific template and "all" to stop every server
createRequest("server/stop/", "POST", ["identifier" => "Lobby-1"]);
```

# Save Server
```php
createRequest("server/save/", "POST", ["server" => "Lobby-1"]);
```

# Send command to server
```php
createRequest("server/execute/", "POST", ["server" => "Lobby-1", "command" => "/kick WOGrex L"]);
```

# Get details about a server
```php
# With "identifier" you can provide "server" to get details about a specific server and "template" to get details about every server with the given template
createRequest("server/get/", "GET", ["identifier" => "Lobby-1"]);
```

# List all servers
```php
createRequest("server/list/", "GET");
```

# List all servers with a given template
```php
createRequest("server/list/", "GET", ["template" => "Lobby"]);
```
