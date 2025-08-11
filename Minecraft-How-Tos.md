# Collection of Minecraft How Tos

## Useful commands

```
/execute positioned 31 -60 16 if block ~ ~ ~ white_wool run say "Found white wool!"

/setblock 31 -60 16 air 

/scoreboard objectives setdisplay sidebar placedAnvil

/scoreboard objectives add placedAnvil minecraft.used:minecraft.anvil 
/execute as @a[scores={placedAnvil=1..}] run say Placed an anvil!

/scoreboard players set @a[scores={placedAnvil=1..}] placedAnvil 1
```

```
/data get entity loopking Inventory
```

## World edit

### Copy a structure

- Select base perimeter: Use your wand to select just the flat base area of your structure
- Expand vertically: Use //expand <amount> up
- Copy: Use //copy to copy the entire selection
- Paste: Use //paste wherever you want to place it

Here is an example video of how to: [Video link](https://youtu.be/3C63vH44TGU)


## Reading Inv From NBT


```
#!/usr/bin/env python3
import nbtlib
from pathlib import Path
import json

# Quick and dirty NBT test
playerdata = Path("/mc-data/world/playerdata")
player_files = list(playerdata.glob("*.dat"))

if player_files:
    print(f"Found {len(player_files)} player files:")
    
    # Show all player files and names
    for i, pf in enumerate(player_files):
        try:
            temp_data = nbtlib.load(pf)
            name = "Unknown"
            if 'bukkit' in temp_data and 'lastKnownName' in temp_data['bukkit']:
                name = str(temp_data['bukkit']['lastKnownName'])
            print(f"  {i}: {pf.name} -> {name}")
        except:
            print(f"  {i}: {pf.name} -> (error reading)")
    
    # Read first player
    nbt_data = nbtlib.load(player_files[0])
    
    player_name = "Unknown"
    if 'bukkit' in nbt_data and 'lastKnownName' in nbt_data['bukkit']:
        player_name = str(nbt_data['bukkit']['lastKnownName'])
    print(f"\nAnalyzing player: {player_name}")
    
    # Show inventory items
    inventory = nbt_data.get('Inventory', [])
    print(f"Player has {len(inventory)} items")
    
    for item in inventory[:3]:  # Just first 3 items
        slot = int(item.get('Slot', -1))
        item_id = str(item.get('id', 'unknown'))
        count = int(item.get('count', 0))
        print(f"Slot {slot}: {item_id} x{count}")
    
    # Show sample JSON structure
    print("\nSample inventory item:")
    if inventory:
        print(json.dumps(dict(inventory[0]), indent=2, default=str))
    
    print("\nPlayer info keys:")
    for key in sorted(nbt_data.keys())[:10]:  # First 10 keys
        print(f"  {key}: {type(nbt_data[key]).__name__}")
else:
    print("No player data found - have players joined the server?")

```

```
root@mc-server:~/ai-pm-jc-dev/.docker# docker compose run --rm nbt
Found 2 player files:
  0: 8826ae94-5d9c-45e7-979a-496294e4d33c.dat -> Loopking
  1: 6ddac5ca-836b-4878-a711-df8e4a13dcb0.dat -> jc_cr

Analyzing player: Loopking
Player has 4 items
Slot 0: minecraft:bedrock x1
Slot 1: minecraft:light_gray_concrete x1
Slot 2: minecraft:yellow_concrete x1

Sample inventory item:
{
  "count": 1,
  "Slot": 0,
  "id": "minecraft:bedrock"
}

Player info keys:
  AbsorptionAmount: Float
  Air: Short
  Brain: Compound
  Bukkit.updateLevel: Int
  DataVersion: Int
  DeathTime: Short
  Dimension: String
  EnderItems: List
  FallDistance: Float
  FallFlying: Byte
root@mc-server:~/ai-pm-jc-dev/.docker# 

```




## Creating a '/function'

This is used so you don't have to manually chain command blocks or type a bunch of commands.
If you add a new function and can't see it after calling 'reload' then there is likely an issue with one of your commands.

## Ref
[Datapacks](https://minecraft.wiki/w/Data_pack)


### Structure
```
ai-pm-mc-world-dev/minecraft-dev/world/datapacks/
├── buildmart-datapack
│   ├── data
│   │   └── buildmart
│   │       └── function
│   │           └── setup_teams.mcfunction
│   └── pack.mcmeta
└── bukkit
    └── pack.mcmeta

6 directories, 3 files
root@mc-server:~# 
```

### pack.mcmeta
```json
{
    "pack": {
        "pack_format": 61,
        "description": "BuildMart Teams Setup"
    }
}
```

### setup_teams.mcfunction
```mcfunction
team add AIPM "AI Project Manager"
team add HumanPM "Human Project Manager"
team add NoPM "No Project Manager"
team add Admin "Admin Team"
team modify AIPM color blue
team modify AIPM friendlyFire false
team modify AIPM prefix "[AI-PM] "
team modify HumanPM color green
team modify HumanPM friendlyFire false
team modify HumanPM prefix "[Human-PM] "
team modify NoPM color red
team modify NoPM friendlyFire false
team modify NoPM prefix "[No-PM] "
team modify Admin color gold
team modify Admin friendlyFire false
team modify Admin prefix "[Admin] "
scoreboard objectives add teamstats dummy "Team Overview"
scoreboard objectives setdisplay sidebar teamstats
scoreboard players set "AI Project Manager" teamstats 0
scoreboard players set "Human Project Manager" teamstats 0
scoreboard players set "No Project Manager" teamstats 0
scoreboard players set "Admin Team" teamstats 0
```

### Commands
```
/reload
/function buildmart:setup_teams
```

### Key Rules
- No `/` prefix in functions
- Use `function` (singular) not `functions`
- Don't use `§` color codes
- Don't name objectives same as game systems