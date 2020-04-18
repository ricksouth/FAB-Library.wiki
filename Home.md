Welcome to the FAB-Library Wiki! This page will expand with information over time. If you feel like anything is missing, feel free to open an issue or a pull request to make it more complete.
<br /><br /><br />
Currently all functionality of the Find A Block Library is found in <br />_**com.natamus.findablocklibrary.util.Utilities.class**_:

<br /><br />
public static BlockPos **getRequestedBlockAroundEntitySpawn**<br />(Block requestedblock, Integer radius, Double radiusmodifier, World world, Entity entity) {<br />
* Block requestedblock: The block you want the library to find. For example Blocks.CAMPFIRE.
* Integer radius: The radius around the position of the entity the mod checks for blocks before the modifier.
* Double radiusmodifier: The final radius size is determined by radius*radiusmodifier.
* World world: The world in which the check happens.
* Entity entity: The entity around which the block check occurs.

<br /><br />
public static BlockPos **updatePlacedBlock**<br />(Block requestedblock, BlockPos bpos, World world) {<br />
* Block requestedblock: The block you want the library to find. For example Blocks.CAMPFIRE.
* BlockPos bpos: The position of the block, for example from BlockEvent.EntityPlaceEvent.
* World world: The world in which the check happens.