# Preamble
This framework is designed to add, remove, and replace items in containers across Skyrim and beyond based on rules. This wiki exists to help you understand how to better write those rules.
# Configs
## General Information
Each config file is a .json file found in `Data/SKSE/Plugins/ContainerDistributionFramework/`. These configs contain instruction sets that the plugin interprets and applies to containers.
## Configuration Rules
Configuration Rules, henceforth "Rules" are instructions that tell the plugin what the instructions it should follow are. There are 5 types of rules - Add, Remove, Remove By Keywords, Replace, Replace By Keywords. 

Add rules add either 1 of, or a specified number of items to a container.
Remove rules remove either all, or a specified number of items from a container.
Remove By Keywords rules remove all items from a container that have a keyword.
Replace rules will remove all specified items from a container, then add the same number of specified items to it.
Replace By Keywords rules remove all items from a container that have a keyword, and replace them with specified items.

Rules also NEED to have a friendly name. Friendly names are just what the rule is called, and are used for error logging.

Here is a basic example of a configuration rule:
```json
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to EVERY container, and 382 lockpicks and Giants' Toes",
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        },
        {
          "add": [ "0xA|Skyrim.esm", "0x3AD64|Skyrim.esm" ],
          "count": 382 
        }
      ]
    }
  ]
}
```
Noticed the "changes" field? That's where the rule itself goes. "Changes" can have 4 subfields, 2 of which you've just seen. Those are:
- "add"
- "remove"
- "removeByKeywords"
- "count"
Depending on how they are combined, you can create different rule types.
- Just "add": Creates an Add rule. If "count" isn't specified, Add rules add a single copy of each item specified.
- Just "remove": Creates a Remove rule. If there isn't a "count" field, Remove rules remove all of the specified item from the container.
- Just "removeByKeywords": Creates a Remove By Keywords rule. Remove By Keywords rules ignore the "count" field.
- "add" and "remove": Creates a Replace rule. Replace rules ignore the "count" field. 
- "add" and "removeByKeywords": Creates a Replace By Keywords rule. Replace By Keywords rules ignore the "count" field.
Here are examples of all rules, except Add:
```json
{
  "rules": [
    {
      "friendlyName": "Remove By Keyword: Removes all raw food from all containers.",
      "changes": [
        {
          "removeByKeywords": [ "FoodRaw" ]
        }
      ]
    },
    {
      "friendlyName": "Remove: Removes all raw Mead with Juniper Berries from all containers.",
      "changes": [
        {
          "remove": "0x107A8A|Skyrim.esm"
        }
      ]
    },
    {
      "friendlyName": "Replace: Replaces all iron ingots with an equal number of gold ingots.",
      "changes": [
        {
          "remove": "0x5ACE4|Skyrim.esm",
          "add": [ "0x5AD9E|Skyrim.esm" ]
        }
      ]
    },
  ]
}
```
## Conditions
Conditions are the "meat and potatoes" of the framework. Instead of universally targeting all containers, or specific container base forms at startup, CDF targets references. This means that different rules can apply to different references of a single base form, similar to creating Quest Aliases in the CK (only with more control and freedom).

Currently, there are 8 different types of conditions you can have:
- Actor Value Condition: The player's Actor Value must be equal to, or higher than the specified number. Multiple AVs may be specified, and all must match. Example:
```json
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to EVERY container, if the player has 50 Conjuration and 90 Sorcery (from the Constellations mod)",
      "conditions": {
        "playerSkills": [ "Conjuration|50.0", "Sorcery|90.0" ]
      }
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        }
      ]
    }
  ]
}
```
- Container Base Form Condition: The reference's base form (container) must be one of the specified forms.
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to EVERY dwemer dresser.",
      "conditions": {
        "containers": [ "0x1EDDD|Skyrim.esm" ]
      }
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        }
      ]
    }
  ]
}
- Global Condition: One of the given Global Variables must be equal to, or higher than, the specified number.
```json
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to EVERY dwemer dresser, if the global DragonsKilled is 10 or higher.",
      "conditions": {
        "containers": [ "0x1EDDD|Skyrim.esm" ],
        "globals": [ "DragonsKilled|10.0" ]
      }
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        }
      ]
    }
  ]
}
```
- Location Condition: The reference must be in one of the specified locations. If the reference is NOT in a location, but is near one, the nearest Location is used.
```json
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to EVERY dwemer dresser, if the global DragonsKilled is 10 or higher, and only in Markarth or Solitude.",
      "conditions": {
        "containers": [ "0x1EDDD|Skyrim.esm" ],
        "globals": [ "DragonsKilled|10.0" ],
        "locations": [ "0x18A59|Skyrim.esm", "0x18A5A|Skyrim.esm" ]
      }
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        }
      ]
    }
  ]
}
```
- Location Keyword Condition: The reference must be in a Location with one of the specified Keywords. Similar to Location Conditions, this will try to find the nearest Location if the reference does not have a Location specified.
```json
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to EVERY dwemer dresser in dwemer dungeons.",
      "conditions": {
        "containers": [ "0x1EDDD|Skyrim.esm" ],
        "locationKeywords": [ "LocTypeDwarvenAutomatons" ]
      }
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        }
      ]
    }
  ]
}
```
- Reference Condition: The container reference must be one of the specified references.
```json
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to THIS dwemer dresser in Calcelmo's tower, and no other.",
      "conditions": {
        "references": [ "0xD7EB1|Skyrim.esm" ]
      }
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        }
      ]
    }
  ]
}
```
- Quest Condition: Complex condition. The given quest must match it. More information given below.
- Worldspace Condition: The reference must be in one of the specified worldspaces, or one of the specified worldspaces must be a parent location of the reference's worldspace.
```json
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to THIS dwemer dresser in Whiterun.",
      "conditions": {
        "containers": [ "0x1EDDD|Skyrim.esm" ],
        "worldspaces": [ "WhiterunWorld" ]
      }
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        }
      ]
    }
  ]
}
```
## Special Flags and Condition Inversions
Conditions can be *inverted* to give the opposite result. To do this, prefix the specific condition with an exclamation point, so "!references" instead of "references" and "!worldspaces" instead of "worldspaces".

Additionally, there are 5 special conditions:
- "plugins" specified certain plugins that must be active.
- "bypassUnsafeContainers" allows you to distribute to containers that are considered "safe" - in areas that don't reset or containers that are not flagged as "respawn".
- "allowVendors" allows you to distribute to vendor containers. Note that vendors are a bit special - they don't sell things JUST from their merchant container (things in the shop or in other containers owned by them may be sold).
- "onlyVendors" specifically only distributes to merchants. If a container is not a merchant container, it will be ignored.
- "randomAdd" emulates the old way that the mod worked. Instead of adding <count> of each item in the "add" field, it adds <count> random items from the "add" field.
```json
{
  "rules": [
    {
      "friendlyName": "Adds 10 gold to THIS dwemer dresser in Whiterun, if and only if CoolMod.esp is active.",
      "conditions": {
        "containers": [ "0x1EDDD|Skyrim.esm" ],
        "plugins": [ "CoolMod.esp" ],
        "onlyVendors": true,
        "allowVendors": true,
        "randomAdd": true,
        "bypassUnsafeContainers": true
      }
      "changes": [
        {
          "add": [ "0xF|Skyrim.esm" ],
          "count": 10
        }
      ]
    }
  ]
}
```