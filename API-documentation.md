# CPM Api documentation
Table of contents:
* [Setup](#setup)
* [Create your Plugin](#create-your-plugin)
* [Client API](#client-api)
* [Common API](#common-api)

## Setup
Add the CPM api to your gradle build script (`build.gradle`):  

### Manual
Download the api from [Releases](https://github.com/tom5454/CustomPlayerModels/releases/tag/0.4.0a)
and put it into your mod dev folder.  
Add it to your gradle file

```
dependencies {
	implementation files("CustomPlayerModels-API-0.4.0.jar");
}
```

### Repositories (TODO)

```
repositories {
  maven {
    name = "tom5454 maven"
    url = ""
  }
}
```

### Dependencies using FG2 (TODO)
```
dependencies {
  provided ""
  runtime ""
}
```

### Dependencies using FG3 (TODO)

```
dependencies {
  /* minecraft dependency is here */

  compileOnly ""
  runtimeOnly fg.deobf("")
}
```

### Dependencies using Fabric (TODO)

```
dependencies {
  /* minecraft dependency is here */
  
  compileOnly ""
  modRuntime("")
}
```

## Create your Plugin

Create a class implementing `ICPMPlugin`.

```
public class CPMCompat implements ICPMPlugin {
	public void initClient(IClientAPI api) {
		//Init client
	}
	
	public void initCommon(ICommonAPI api) {
		//Init common
	}
	
	public String getOwnerModId() {
		return "example_mod";
	}
}
```

### Forge 1.12 and lower
Send an IMC message with your plugin class location.  
`FMLInterModComms.sendMessage("customplayermodels", "api", "com.examplemod.mod.CPMCompat");`

### Forge 1.16 and up
Send an IMC message.  
`InterModComms.sendTo("cpm", "api", () -> (Supplier<?>) () -> new CPMCompat());`

### Fabric
Register your plugin class as entry point in your fabric.mod.json as such:

```
"entrypoints": {
    "cpmapi": [ "com.example.mod.CPMCompat" ]
}
```

## Client API

### Voice animation
Register a voice level supplier.  
`IClientAPI:registerVoice(Player.class, player -> voiceLevel);`  
The `Player.class` is dependent on your minecraft version and mod loader.  
Minecraft forge 1.12 and lower: `EntityPlayer.class`  
Minecraft forge 1.16 and fabric: `PlayerEntity.class`  
Minecraft forge 1.17 and up: `Player.class` from `net.minecraft.*`  

### Rendering API
//TODO

## Common API
No features currently