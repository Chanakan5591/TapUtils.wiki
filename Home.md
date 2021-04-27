# TapUtils Wiki

Welcome to the wiki, you can find documentation related to TapUtils library on how to use it and what is includes. It is still not finished So please be patient as I am continuously writing up the pages.

## Table of Contents

- [MiscUtils](https://github.com/Chanakan55991/TapUtils/wiki/MiscUtils)
- [MathUtils](https://github.com/Chanakan55991/TapUtils/wiki/MathUtils)
- [GroundUtil](https://github.com/Chanakan55991/TapUtils/wiki/GroundUtils)
- [PlayerUtils](https://github.com/Chanakan55991/TapUtils/wiki/PlayerUtils)
- [BlockUtils](https://github.com/Chanakan55991/TapUtils/wiki/BlockUtils)

## Getting Started
after putting dependencies into maven, please initialize this library by putting below code in your main class:

```java
@Override
public void onEnable() {
    TapUtils.setPlugin(this);
    TapUtils.setPluginName("PluginName"); //This is use as a prefix for sending message
    TapUtils.setPrefixColor(ChatColor.GREEN); //Change this to any color you like for prefix
}
```
