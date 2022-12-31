# Enable a plugin
```php
createRequest("plugin/enable/", "POST", ["plugin" => "YourPlugin"]);
```

# Disable a plugin
```php
createRequest("plugin/disable/", "POST", ["plugin" => "YourPlugin"]);
```

# Get details about a plugin
```php
createRequest("plugin/get/", "GET", ["plugin" => "YourPlugin"]);
```

# List all plugins
```php
createRequest("plugin/list/", "GET");
```
