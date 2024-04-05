Files, used in program are contained in two main places:
* Application folder
* User campaign folder

#  Common files
Files are contained in app installation folder.

These files are the general settings and data for the program. They also contain configuration files for various gaming systems.

```
/App_installation_folder
->/game_systems
->/static
-->/translations
-->/themes
-->/images
->settings
```

**game_systems** - contains data for various game systems
**static** - contains language packages, icons, images and theme files for app

## Game systems
The following game systems are currently supported out of the box:
* D&D 5e

### D&D 5e file structure
```
/game_systems
->/dnd5e
-->/classes
-->/images
-->/items
-->/races
-->/spells
-->/statlists
```

# User campaign files

```
/user_folder
->campaign-config.xml
->/characters
-->/images
->/custom_data
-->/classes
-->/images
-->/items
-->/races
-->/spells
-->/statlists
->/encounters
->/maps
->/monsters
->/music
-->/playlist
--->playlist.xml
```