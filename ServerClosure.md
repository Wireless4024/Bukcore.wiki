# Server Closure
## example
```kotlin
import com.wireless4024.mc.bukcore.utils.*

server {
    // `this` is same as `Bukkit.getServer()`

    defaultGameMode = GameMode.CREATIVE
    // same as 
    // Bukkit.getServer().defaultGameMode = GameMode.CREATIVE
    val playerName = "playerabc"

    // you can also return a value from a block
    val level:Int? = player(playerName){
        // this block will execute if player is found
        kill() // kill him if found
        level // return player level from this block
    }
    
    // if you want to apply something to all player in server
    player {
        // give 10 level to all player in server
        giveExpLevels(10)
    }
}
```