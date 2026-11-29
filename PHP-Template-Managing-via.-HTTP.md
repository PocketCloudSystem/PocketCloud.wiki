> **Legacy:** this page is about the old PHP version of PocketCloud (branch [`v4`](https://github.com/PocketCloudSystem/PocketCloud/tree/v4)). The Java version is documented on [Home](Home).

# Create a template
```php
# Every key is optional except of "name"
createRequest("template/create/", "POST", [
    "name" => "TEST", "type" => "SERVER", "lobby" => false, "maintenance" => true,
    "static" => false, "maxPlayerCount" => 10, "minServerCount" => 1, "maxServerCount" => 2,
    "startNewWhenFull" => true, "autoStart" => false
]);
```

# Remove a template
```php
createRequest("template/remove/", "DELETE", ["name" => "TEST"]);
```

# Edit a template
```php
createRequest("template/edit/", "PATCH", ["name" => "TEST", "key" => "lobby", "value" => true]);
```

# Get details about a template
```php
createRequest("template/get/", "GET", ["name" => "TEST"]);
```

# List all templates
```php
createRequest("template/list/", "GET");
```