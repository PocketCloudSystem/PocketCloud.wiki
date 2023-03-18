You can choose between **tmux** and **screen** as a start method.

```json
{
    "cloudPort": 3656,
    "debugMode": true,
    "restAPI": {
        "enabled": true,
        "port": 8000,
        "auth-key": "4KPJRMFZK8"
    },
    "startCommands": {
        "server": "bin/php7/bin/php %SOFTWARE_PATH%PocketMine-MP.phar --no-wizard",
        "proxy": "java -jar %SOFTWARE_PATH%Waterdog.jar"
    },
    "startMethod": "tmux"
}
```