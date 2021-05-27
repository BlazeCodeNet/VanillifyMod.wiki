# Quick Start Guide
## Creating a item
To create a item that is compatible with Vanillify, you must create a item that extends the
class ***ServerItem*** from the Vanillify API. Be sure to check out the [Key Terms](https://github.com/BlazeCodeNet/VanillifyMod/wiki/Key-Terms) page to get a understanding on the constructors arguments.

An example would look like this:
```
public class LauncherItem extends ServerItem
{
    public LauncherItem( )
    {
        super( Items.Stick, new Identifier( "<MOD NAME HERE>", "launcher"), new FabricItemSettings().maxCount( 1 ), VanillaUtils.getText("Launcher", Formatting.RED) );
    }

    @Override
    public TypedActionResult<ItemStack> use( World world, PlayerEntity user, Hand hand )
    {
        if( !world.isClient )
        {
            user.setVelocity( 0D, 2D, 0D );
            user.velocityDirty = true;
            user.velocityModified = true;
        }
        return ActionResult.PASS;
    }
} 
```
#### Registration
You register a ***ServerItem*** item like you would a regular ***Item*** in fabric.
Below is an example of registering our item we just created
```
public class ItemRegistry
{
    public static void register()
    {
        Registry.register( Registry.ITEM, LAUNCHER_ITEM.getId(), LAUNCHER_ITEM );
    }

    public static final LauncherItem LAUNCHER_ITEM = new LauncherItem( );
}
```

## Creating a block
Similarly, to create a vanillified block you must extend from the ***ServerBlock*** class from the Vanillify API.
An example of creating a block would look like this:
```
public class JumperBlock extends ServerBlock
{
    public JumperBlock( )
    {
        super( Blocks.END_STONE_BRICKS, new Identifier( "<MOD NAME HERE>", "jumper_block" ), FabricBlockSettings.of( Material.STONE ).breakInstantly(), VanillaUtils.getText( "Jumper Block", Formatting.BLUE ) );
    }
    
    @Override
    public ActionResult onUse( BlockState state, World world, BlockPos pos, PlayerEntity player, Hand hand, BlockHitResult hit )
    {
        if( !world.isClient )
        {
            user.setVelocity( 0D, 2D, 0D );
            user.velocityDirty = true;
            user.velocityModified = true;
        }
        
        return ActionResult.PASS;
    }
}
```
#### Registration
And to register that block, youd need to utilize the Vanillify API's ***ServerBlockItem*** in order to assign it a vanilla item.
The following will register our new Jumper Block:
```
public class BlockRegistry
{
    public static void register()
    {
        Registry.register( Registry.BLOCK, JUMPER_BLOCK.getId(), JUMPER_BLOCK );
        Registry.register( Registry.ITEM, JUMPER_BLOCK.getId(), new ServerBlockItem( JUMPER_BLOCK, Items.END_STONE_BRICKS, JUMPER_BLOCK.getId(), new FabricItemSettings(), VanillifyUtils.getText( "Jumper Block", Formatting.BLUE ) ) );
        JUMPER_BLOCK_ENTITY = Registry.register( Registry.BLOCK_ENTITY_TYPE, new Identifier( <MOD NAME HERE>, "jumper_block_entity" ), BlockEntityType.Builder.create( JumperBlockEntity::new, JUMPER_BLOCK ).build( null ) );
    }
    
    public static final JumperBlock JUMPER_BLOCK = new JumperBlock();
    public static BlockEntityType<JumperBlockEntity> JUMPER_BLOCK_ENTITY;
}
```

#### Blocks with block entities
You should also take a look at our [Block Entities](https://github.com/BlazeCodeNet/VanillifyMod/wiki/Block-Entities) wiki page to learn how to create Vanillify-driven blocks with block entities!