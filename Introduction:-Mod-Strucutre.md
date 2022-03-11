## An introduction to the structure of this Forge mod
### Config Files



### Packages and core Classes
#### Main Java Class

The main Java class is logically `me.mcforgesample.Main`. Here the initial functions executed on startup / initialisation of the mod are defined. The key part is what is in `public void init(FMLInitializationEvent event)`. Here commands - using `ClientCommandHandler.instance.registerCommand()` - and event handlers - using `MinecraftForge.EVENT_BUS.register()` - are registered.

#### Event Handlers

**The core event handler** is the `me.mcforgesample.HypixelEventHandler`. This one subscibes to standard Forge events like `ClientChatReceivedEvent`, `GuiScreenEvent.InitGuiEvent.Post`, `PlaySoundEvent`. If these events fulfill special criteria, they are used to trigger custom events listed in `me.mcforgesample.event` using `MinecraftForge.EVENT_BUS.post()`.

Custom event handlers in `me.mcforgesample.eventhandler` then subscribe to custom events. This then is where the action happens.

#### Commands

Commands are found in `me.mcforgesample.command`. One of those would be the `TestCommand` which when triggered responds with a simple text in chat.

#### Utils

`me.mcforgesample.util` contains all sorts of Java files that provide some kind of - more or less universal - functionality. Some also provide functionality used in more than one event like the `HypixelEntityExtractor` that extracts and summarizes the stacked armor stands Hypixel - among other servers - likes so much.
