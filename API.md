# Events
Please go to the [event directory](https://github.com/CodingAir/TradeSystem/tree/develop/TradeSystem-Spigot/src/main/java/de/codingair/tradesystem/spigot/events) to get a list of all available events.

# Custom Trade Icons
1. Add `TradeSystem` as `loadbefore` in your plugin.yml
2. Create a listener during onEnable of your plugin like below:
```java
Bukkit.getPluginManager().registerEvents(new Listener() {

    @EventHandler
    public void onInit(TradeIconInitializeEvent e) throws TradeIconException {
        e.registerIcon(
                plugin,             // your plugin
                ExpPointIcon.class, // the icon class
                new EditorInfo(
                        "Exp point icon",  // The name that will be displayed in the layout editor.
                        Type.ECONOMY,             // The layout editor tab
                        (editor) -> new ItemBuilder(XMaterial.EXPERIENCE_BOTTLE),  // The item for the layout editor.
                        false  // Whether this item must be added to the layout or not.
                )
        );

        // Note that you link your preview icon to your main icon. This means you have to register your main icon before.
        e.registerIcon(
                plugin,
                ShowExpPointIcon.class,
                new TransitionTargetEditorInfo(    // Use a transition instance for your preview icons to trans
                        "Exp point preview icon",  // Again the name for the layout editor
                        ExpPointIcon.class         // The icon that should be linked by this preview icon.
                )
        );
    }

}, plugin);  // your plugin
```
3. To get a closer look on how to create icons. Please refer to [ExpPointIcon](https://github.com/CodingAir/TradeSystem/blob/develop/TradeSystem-Spigot/src/main/java/de/codingair/tradesystem/spigot/trade/gui/layout/types/impl/economy/exp/ExpPointIcon.java) and [ShowExpPointIcon](https://github.com/CodingAir/TradeSystem/blob/develop/TradeSystem-Spigot/src/main/java/de/codingair/tradesystem/spigot/trade/gui/layout/types/impl/economy/exp/ShowExpPointIcon.java)