# Two Factor Authentication Configuration
2FA contains two configuration files
* [Config.yml File](#configyml)
* [Config.yml File (Bungeecord Version)](#configyml-bungeecord-version)
* [Messages.yml File](#messagesyml)

2FA also support HEX color codes besides the default Minecraft colors.
* Usage: ```&#{HEX_CODE}```
* Examples: ```&#FFFFFF, &#009DFF```

## Config.yml
Main configuration file of the plugin for Spigot servers.

[Default Configuration File](https://github.com/LielAmar/2FA/blob/master/src/main/resources/config.yml)

### Features
* Control QR-Code service
* Check for plugin updates
* Customize QR-Code display in authentication applications
* Define IP hashing method
* Different latencies workaround
* Control disabled events
* Define Whitelisted & Blacklisted commands
* Define events to require authentication on
* Define database connection & settings

## Config.yml (Bungeecord Version)
Main configuration file of the plugin for Proxy servers.

[Default Configuration File](https://github.com/LielAmar/2FA/blob/master/src/main/resources/bungeeconfig.yml)

### Features
* Control disabled events for proxy
* Define Whitelisted & Blacklisted commands

## Messages.yml
Messages configuration file.

[Default Configuration File (English)](https://crowdin.com/project/2fa/content/strings)

### Features
* Change every message sent by the plugin