# Preamble
This framework is designed to add, remove, and replace items in containers across Skyrim and beyond based on rules. This wiki exists to help you understand how to better write those rules.
# Configs
## General Information
Each config file is a .json file found in `Data/SKSE/Plugins/ContainerDistributionFramework/`. These configs contain instruction sets that the plugin interprets and applies to containers. Containers can only be evaluated once every 10 in game days.
## Configuration Rules
Each instruction set needs at least two fields:
1. A friendly name.
2. A list of changes.
Optionally, it may have conditions.

The friendly name is just something used for logging and debugging, but it is required. In the future, it will be used to make container distribution a "per rule, per container" event, so try to keep it unique in its file.

The list of changes can have 4 fields:
1. Add
2. Remove
3. Count
4. Remove By Keywords

Add is an array of forms. During distribution, one of those forms is picked at random to be added to the container.
Remove is a single form that will be removed from the container.
Count determines how many items will be added or removed. If it is not specified, adding adds 1 and removing removes everything.
If both Add and Remove are specified, the change is evaluated as a swap and will remove all "Remove" forms and add an equal amount of "Add" forms.

Remove by keywords is special. It completely overwrites "remove", so don't use them together. This will remove all instances of items with the specified keywords string. For example, if you specify "VendorItemFoodRaw" and a container has 2 potatoes and 3 carrots, all 5 will be removed. In case you pair it with an "add" rule, 5 instances of the form to be added will be added. Consecutive keywords will restrict what items can be removed ("WeapMaterialIron" will remove all iron weapons, but if you add "WeapTypeSword" only iron swords will be removed).

## Conditions
Conditions are the "meat and potatoes" of this framework. By combining different conditions, the possibilities of your mod expand drastically. There are 7 different conditions you can have in your config file:
1. Locations - An array of forms that point to locations. If a form is in a location whose parent is specified here, it will be evaluated as true. Additionally, if a reference does NOT have a parent location but is near a marker with a parent location (think the cart with the chest by Lund's Hut), that reference will use the marker's location as its own. The maximum distance is defined in the INI file.
2. Location Keywords - An array of keyword strings. Similar to Locations.
3. Containers - An array of forms that point to specific container bases.
4. References - An array of forms that point to specific references.
5. Plugins - An array of strings representing plugins (with their extension). All of those need to be enabled.
6. Worldspaces - An array of formatted strings that point to specific worldspaces. Child worldpsaces are ignored for this.
7. Bypass unsafe containers -  A boolean value that allows you to distribute to containers that do not reset.

All conditions specified must be true in order for an instruction to be valid.

## Example
```json
{
  "rules" : [
    {
      "friendlyName" : "Example",
      "conditions" : {
        "locations" : [ 
           "0x802|CoolMod.esp" 
        ],
        "worldspaces" : [ 
           "0x899|CoolMod.esp" 
        ],
        "locationKeywords" : [ 
          "SomeLocationKeyword" 
        ],
        "plugins" : [ 
          "mod1.esp", 
          "mod2.esl" 
        ],
        "containers" : [ 
          "0x801|CoolMod.esp" 
        ],
        "bypassUnsafeContainers" : false
      },
      "changes" : [ 
        {
          "remove" : "0x800|CoolMod.esp",
          "removeByKeywords" : [
            "SomeCoolKeyword"
          ],
          "add" : [ 
            "0xFORMID|CoolMod.esp" 
          ],
          "count" : 0
        }
      ]
    }
  ]
}
```
