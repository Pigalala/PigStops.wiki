# Compatibility with TimingSystem

The TimingSystem pit region will interfere with pigstops and it is recommended to move the pitregion out of reach of the drivers.

# Commands
Command Base: `/pigstop` or `/pit` (You can use either of these to run a command)

Simulate pit: `/pigstop`

Change pit block: `/pigstop setpitblock <block>`

Change pit game: `/pigstop setnewgame <pitgame>`

# PitBlocks

Pit blocks are blocks in which you drive over with a boat to activate a pit during a heat. In the config you are able to change the pit block, but I would recommend using the ingame command rather than edit the config. It is not recommended to change the pit block to a block on track.

On first using the plugin, the pit block is redstone block.

# PitGames

Pit games are different versions of pigstops, currently not customisable. Each pit game requires you to click on items to finish and can be chosen with the pitgame command. 

On server restart, the pit game is defaulted to STANDARD and must be changed with the command again. Planned to be fixed soon.