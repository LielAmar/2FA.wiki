# 2FA Developer API
Using the Two Factor Authentication API is extremely easy and even new developers can do it!
<br>All you need to do is to call the plugin's events, just as you would call any other Spigot event .

----------------------------------

### Spigot Examples

<ins>PlayerStateChangeEvent</ins> (Called whenever a player's authentication state changes)

```java
public class PlayerStateChangeEventExample implements Listener {

    @EventHandler
    public void onStateChange(PlayerStateChangeEvent event) {
        if(event.getAuthState() == AuthHandler.AuthState.PENDING_LOGIN) {
            event.getPlayer().sendMessage(ChatColor.GREEN + "We are waiting for you to authenticate!");
        }
    }
}
```

<ins>PlayerFailedAuthenticationEvent</ins> (Called whenever a player fails to authenticate)
```java
public class PlayerFailedAuthenticationEventExample implements Listener {

    @EventHandler
    public void onFail(PlayerFailedAuthenticationEvent event) {
        if(event.getFailedAttempts() >= 3) {
            event.getPlayer().kickPlayer(ChatColor.RED + "You failed the authentication too many times!");
        }
    }
}
```


### Buneecord

<ins>PlayerStateChangeEvent</ins> (Called whenever a player's authentication state changes)
```java
public class BungeePlayerStateChangeEventExample implements Listener {

    @EventHandler
    public void onStateChange(PlayerStateChangeEvent event) {
        if(event.getAuthState() == AuthHandler.AuthState.AUTHENTICATED) {
            event.getPlayer().connect(ProxyServer.getInstance().getServerInfo("lobby"), ServerConnectEvent.Reason.PLUGIN);
        }
    }
}
```

----------------------------------

**Go back to [Home Page](https://github.com/LielAmar/2FA/wiki)**