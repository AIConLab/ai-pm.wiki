## Collection of Minecraft How Tos

### Useful commands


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



### Creating a '/function'

This is used so you don't have to manually chain command blocks or type a bunch of commands.
If you add a new function and can't see it after calling 'reload' then there is likely an issue with one of your commands.


#### Structure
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

#### pack.mcmeta
```json
{
    "pack": {
        "pack_format": 61,
        "description": "BuildMart Teams Setup"
    }
}
```

#### setup_teams.mcfunction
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

#### Commands
```
/reload
/function buildmart:setup_teams
```

#### Key Rules
- No `/` prefix in functions
- Use `function` (singular) not `functions`
- Don't use `§` color codes
- Don't name objectives same as game systems