## Welcome to the Bukcore wiki!

### API
+ `com.wireless4024.mc.bukcore.api`
  - `CommandBase : CommandExecutor, TabCompleter`
    > an interface extending `CommandExecutor` and `TabCompleter`
  - [`KotlinPlugin : JavaPlugin`](https://github.com/Wireless4024/Bukcore/wiki/KotlinPlugin)
    > a abstract class allow to use kotlin feature to make plugin development easier
  - `PlayerCommandBase : CommandBase`
    > an interface extending `CommandBase` ensure executor is a player
+ `com.wireless4024.mc.bukcore.utils`
  - `Cooldown`
    > a class used store a cooldown time based on key 
  - `LoreWrapper`
    > a class used to `add/replace/remove` lore in an item when having [Formatting codes](https://minecraft.gamepedia.com/Formatting_codes)
  - `SortedArrayList<T : Comparable<T>> : ArrayList<T>`
    > a class extending `ArrayList` but values will always sorted
  - `UniqueSortedArrayList<T : Comparable<T>> : SortedArrayList<T>, Set<T>`
    > a class use to store unique value and values will be sorted
+ `com.wireless4024.mc.bukcore.utils.blocks`
  - `Region3D`
    > a class used to select region and get all blocks in a region