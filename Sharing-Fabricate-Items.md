# Exporting Items

# Exporting Custom Items

Saved custom items are located in a subdirectory in your game folder called `custom`. This folder is split into further subfolders named after the types of items they hold. In each folder, there will be two files corresponding to your item whose name is equivalent to that item 's ID: a JSON file containing the actual data, and a PNG file containing the item 's image.
- {path to your STS installation}/custom/augments: Contains custom augments
- {path to your STS installation}/custom/blights: Contains custom blights
- {path to your STS installation}/custom/cards: Contains custom cards
- {path to your STS installation}/custom/potions: Contains custom potions
- {path to your STS installation}/custom/powers: Contains custom powers
- {path to your STS installation}/custom/relics: Contains custom relics

There are additional subfolders in this folder that contain auxiliary information used by the items listed above
- {path to your STS installation}/custom/flag: Contains custom flags used by custom cards
- {path to your STS installation}/custom/loadout: Contains custom sets used by custom cards
- {path to your STS installation}/custom/preset: Contains starting loadout configurations used by characters that support them (e.g. The ___)

All JSON files in this directory are read when the game is first loaded, when clicking on the "Reload Items" button on the custom card/relic selection screen, or when the reloadcustoms Basemod console command is used. If the latter two options are used, items that are no longer backed by a JSON file will be deleted. Items do not need to have a PNG image to be loaded; they will be given a placeholder image in this instance.

# Uploading Items

There are two ways to share your custom items on Steam:
- Bundling them into a traditional JAR file that registers items with Fabricate and uploading that to the Steam workshop (Recommended method)
- Uploading a loose folder containing your Fabricate items to the Steam workshop

## Method 1: Traditional Mod (Recommended)

This is the recommended method for sharing custom cards through the Workshop, as it will ensure that your bundle will contain the intended experience as it receives updates, and it also allows for the player to toggle the bundle on or off without having to unsubscribe from the mod.

First off, you'll need to set up a Java project for your mod. If you are new to STS modding, I recommend starting off with https://github.com/Alchyr/BasicMod (https://github.com/DarkVexon/ProTemplate is another option for experienced modders). You will also need to be familiar with Java. The rest of these steps will also assume that you are using JetBrains IntelliJ, the IDE recommended by BasicMod.

### Adding Fabricate as a dependency

Secondly, you will need to add EUI and Fabricate as dependencies to your project's pom.xml file. Assuming that you are subscribed to EUI and Fabricate on Steam, this can be done by adding the following to the "dependencies" section of your pom.xml file:

```
        <dependency>
            <groupId>extendedui</groupId>
            <artifactId>extendedui</artifactId>
            <version>v1.0.0</version>
            <scope>system</scope>
            <systemPath>${steam.path}/workshop/content/646570/2788071529/ExtendedUI.jar</systemPath>
        </dependency>
        <dependency>
            <groupId>pinacolada</groupId>
            <artifactId>pinacolada</artifactId>
            <version>v1.0.0</version>
            <scope>system</scope>
            <systemPath>${steam.path}/workshop/content/646570/2947433143/Fabricate.jar</systemPath>
        </dependency>
```

Note that this assumes that your pom.xml has a property called "steam.path". If your Steam path property is named differently, you will need to change ${steam.path} to match that property.

You will also need to restart your IDE after adding these new dependencies. If they are still not detected after restarting, you will need to invalidate your IDE's file caches (in JetBrains, go to File -> Invalidate Caches).

### Loading Custom Items

To incorporate your custom items into a traditional mod, create a folder in your project's resources directory that contains a single type of entity (i.e. cards, relics, potions). In your code, you will then want to call one of the following methods, depending on what type of entity you are loading:

Call | Description
--- | ---
PCLCustomCardSlot.addProvider | For custom cards
PCLCustomRelicSlot.addProvider | For custom relics
PCLCustomPotionSlot.addProvider | For custom potions
PCLCustomBlightSlot.addProvider | For custom blights
PCLCustomPowerSlot.addProvider | For custom powers
PCLCustomAugmentSlot.addProvider | For custom augments
PCLCustomFlagInfo.addProvider | For custom flags
PCLCustomLoadoutInfo.addProvider | For custom loadouts

All of the above methods require the following arguments:
Name | Type | Description
--- | --- | ---
id | String | Your mod's Mod ID as it appears in ModTheSpire.json
path | String | The path to the folder (relative to your mod's resources folder) that contains the JSON files in question.

These methods MUST be called before BaseMod's PostInitializeSubscriber hooks are called, as the custom items will be loaded in Fabricate's PostInitializeSubscriber hook. A good place to make this call is at the place where you add your subscribers to BaseMod. In the BasicMod template, this is done in the constructor in BasicMod.java.

These methods will automatically search the provided folders for JSON files to load. For each JSON file discovered, they will then try to search in that same folder for a PNG file with the same name to load as its image.

For example, if your custom cards are in the "src/main/resources/basicmod/custom/cards" folder (relative to your project root directory), you would invoke PCLCustomCardSlot.addProvider with "basicmod/custom/cards" as the path argument. Note the omission of "src/main/resources".

Below is an example of what this would look like in BasicMod.java from a BasicMod template:
```
    public BasicMod() {
        BaseMod.subscribe(this);
        logger.info(modID + " subscribed to BaseMod.");
        PCLCustomCardSlot.addProvider(modID, "basicmod/custom/cards"); // This line was added
    }
```

And if your cards had images, they would be in the same directory like this:
![image](https://github.com/user-attachments/assets/7f03ad89-d047-46a6-913b-980683b35297)


## Method 2: Loose Folder (Not Recommended)

This method does not require any code or Java experience, but your mod will not be visible in the MTS launcher. Items uploaded through this method will get automatically picked up by Fabricate when the game launches.

To do this, follow these steps:
1. Make a copy of Slay The Spire's default mod upload template (located in the base game's folder)
2. In the content folder, create a folder called "custom". The folder MUST have this exact name, or the items within will not get loaded
3. Add the content folders from the "custom" folder in your base game directory that you wish to share into the new "custom" folder. Be sure to preserve the exact folder structure of the original "custom" folder, or the items within will not get loaded
4. Upload the resulting mod by executing a command prompt based out of the base game's folder to execute the "mod-uploader.jar" file in that folder. This will look something like this on Windows.
```
java.exe -jar mod-uploader.jar upload -w {FOLDER_WITH_YOUR_CONTENT}
```

Fabricate items uploaded in this fashion will remain available unless the Workshop item is unsubscribed from, the files in the workshop folder get moved, or files are deleted through Fabricate (such files are treated as any other Fabricate item, and as such can freely be editing, copied, or deleted in-game). Updates to your workshop item will replace or update any items currently in the targeted workshop folder.

If you go with this method, it is highly recommended to mention the content in this section in your mod's front page to avoid confusion on the user end.