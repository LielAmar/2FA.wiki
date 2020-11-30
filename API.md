Using the Two Factor Authentication is very simple and is done with events

**Spigot**

<ins>PlayerStateChangeEvent</ins>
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

<ins>PlayerStateChangeEvent</ins>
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


**Buneecord**

<ins>PlayerStateChangeEvent</ins>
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