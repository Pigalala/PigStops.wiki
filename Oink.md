# Compatibility with TimingSystem

The TimingSystem pit region will interfere with pigstops and it is recommended to delete the pit region with `/t set pitregion <track> -`

# Commands
Command Base: `/pigstop` or `/pit` (You can use either of these to run a command)

Simulate pit: `/pigstop`

Change pit block: `/pigstop setpitblock <block>`

Change pit game: `/pigstop setgame <pitgame>`

Editor commands are found lower down this page.

# PitBlocks

Latest Update: **PIT BLOCKS ONLY WORK 2 BLOCKS UNDER A BOAT**

Pit blocks are blocks in which you drive over with a boat to activate a pit during a heat. You can use the ingame command rather to change the block. It is not recommended to change the pit block to a block found on or near the track.

On first using the plugin, the pit block is redstone block.

# PitGames

Pit games are different versions of pigstops. Each pit game requires you to click on items to finish and can be chosen with the pitgame command.


# Editor

The PitGame editor is a way of creating your own pigstops.

Command List:

```
/pigstop editor
    create <name> [inventorysize]
    delete <name>
    design <name>
    set 
        inventorysize <name> <inventorysize>
        name <name> <newname>
        
```