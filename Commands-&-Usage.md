In an effort to better document how to use the various items in this mod, here is a list of each one and usage (if applicable):

**Chests**
 - Camouflage
	 - Works like a vanilla chest but can be right-clicked with just about any block to make it take on the appearance of that block and is slightly larger than a normal chest to take up the full block space.
 - Lockable Chest
	 - Come in Single and Double sizes
	 - Allow map-makers to set specific inventories then link with a key in order to allow multiple players to get the contents, assuming they have a key. They are also unmovable by non-creative players.
		 - To Use
			 - Right-click on the chest
			 - Set name of the chest

**Keys**
 - Regular Key (Creative version as well)
	 - ![Regular Key](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/key.png?raw=true)	
	 - Creative key can be used on any keystone instead of needing the one assigned to it.
 - Fancy Key
	- ![Fancy Key](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/key2.png?raw=true)
 - Copper Key
	 - ![Copper Key](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/copper_key.png?raw=true)
 - Silver Key
	 - ![Silver Key](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/silver_key.png?raw=true)
 - Gold Key
	 - ![Gold Key](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/gold_key.png?raw=true)
		 - To Use
			 - Right-click key in air and assign same name exactly as you gave a chest or keystone to "link".
			 - If used for a chest
				 - In survival mode, right click the key to put whatever items you want players to have.  
					 - Chest data is actually stored in each key so with copies you can have multiple keys with the same contents so each player that gets it can have the items.  
					 - The key will only work on the chest it is linked to.

**Fluid Block**
 - Can be camouflaged to look like any non-entity block
	 - To Use
		 - Right click with bucket of fluid type desired, this will create an infinite source block of the desired fluid
		 - Right click with the desired block to make it look like the block desired

**Glowstone** 
 - Can be right clicked with any block to mask it.

**Smoker**
 - Can be right clicked with any block to mask it.
 - Right click with any vanilla dye to make smoke that color

**Keystone**
 - Can be right clicked with any block to mask it.
 - Stays hidden until key is held by player.
 - Can be configured to consume key for one-time use
 - Delay can be set for redstone signal
	 - This can be for length on, or length off
 - Can be set to toggle like a lever or pulse like a button

**Milestone**
 - Teleport "rock"
 - Right click milestone to "set" teleport point (per player)
	 - Will teleport a player cross-dimensionally
	 - Cool down default is 30 minutes (1800 seconds), can be changed in the config
	 - Open player inventory to get to the milestone GUI, this will show your current point set, current cool-down, if any, and show you your current set teleport point.
 - To name the Milestone
	 - /milestone-config name <name_word_2>
		 - Use the underscore (_) in place of spaces for the name.

**Palantir/Gold Ring**
 - Items that can be thrown in to pools of lava to turn in to other items
	 - Palantir turns into a shard, ring turns in to a soul
	 - Location is the same for each item, can be set in mod config

**Spawner**
 - Can be right clicked with any block to mask it.
 - Can be right clicked with any spawn egg to add entity to spawn list.
	 - Multiple entities can be added and they will randomly spawn from the list and the more often an entity shows up in the list, the more often it will spawn.
	 - Shift right-click to remove all entities from the spawn list.
 - Can be right clicked with any block to mask it.
 - Right click with open hand to open GUI
	 - GUI allows for customization of spawn amounts as well as various time settings.
		 - Some of the main settings are to ignore player and spawn requirements
 - Middle-click makes a complete copy of spawner and contents
 - Command /bcore_util eggify while looking at any mob to turn into a spawn egg, this even works on complex mobs like CustomNPC mobs!

**Miscellaneous items**
 - Various token items.
	 - Have no recipe, intended to be used for things like quest completion
 - Copper, Silver and Gold coins
	 - ![Bronze Coin](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/brons_coin.png?raw=true)
	 - ![Silver Coin](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/silver_coin.png?raw=true)
	 - ![Gold Coin](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/gold_coin.png?raw=true)
 - Coin pouch
	 - ![Coin Pouch](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/coin_pouch.png?raw=true)
	 - Store the coins players collect in one place.  Continuously expands as you reach a stack in each slot.
	 - Will auto-collect coins you pick up from the ground
 - Key Ring
	 - ![Key Ring](https://github.com/brandon3055/Tolkien-Tweaks/blob/master/src/main/resources/assets/tolkientweaks/textures/items/key_ring.png?raw=true)
	 - Stores any keys you pick up, continuously expands for new keys
	 - Will auto-collect keys picked up from the ground

**TT Command**
 - JSON file to list commands to run based on chat
 - This allows you to set words or phrases typed in chat to trigger commands based on criteria (read the json file in the config directory for more instructions)


 - All items can be enabled or disabled in the mod config.