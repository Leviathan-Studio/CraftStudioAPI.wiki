In this short tutorial you will know how to animate a block with the CraftStudio Minecraft API

***

### Block Class

First, you need to create a simple block and add a TileEntity 
<br/>
(I'll not show you how to register block or tile entity, you must know how to do it)

```java
import net.minecraft.block.Block;
import net.minecraft.block.ITileEntityProvider;
import net.minecraft.block.material.Material;
import net.minecraft.block.state.IBlockState;
import net.minecraft.creativetab.CreativeTabs;
import net.minecraft.tileentity.TileEntity;
import net.minecraft.util.EnumBlockRenderType;
import net.minecraft.world.World;

public class BlockTest extends Block implements ITileEntityProvider
{

    public BlockTest() {
        super(Material.ROCK);
        this.setUnlocalizedName("blockTest");
        this.setCreativeTab(CreativeTabs.MISC);
    }

    /**
     * Used to determine ambient occlusion and culling when rebuilding chunks
     * for render
     */
    @Override
    public boolean isOpaqueCube(IBlockState state) {
        return false;
    }

    /**
     * The type of render function called. 3 for standard block models, 2 for
     * TESR's, 1 for liquids, -1 is no render
     */
    @Override
    public EnumBlockRenderType getRenderType(IBlockState state) {
        return EnumBlockRenderType.ENTITYBLOCK_ANIMATED;
    }

    /**
     * Returns a new instance of a block's tile entity class. Called on placing
     * the block.
     */
    @Override
    public TileEntity createNewTileEntity(World worldIn, int meta) {
        return new TileEntityMyAnimatedBlock();
    }
}
```

####Explanations

`isOpaqueCube()` Used for the TESR, for a non opaque cube (thx captain')
<br/>
`getRenderType()` Used for the TESR, to make a render of the block based on the 3D model
<br/>
`createNewTileEntity()` Used to define a TileEntity for the TESR and to use `update()` method for ticking animation

And voilà ! 

Now create your TileEntity class

***

### TileEntity Class

```java
import lib.craftstudio.common.IAnimated;
import lib.craftstudio.common.animation.AnimationHandler;
import net.minecraft.tileentity.TileEntity;
import net.minecraft.util.ITickable;

public class TileEntityBlockTest extends TileEntity implements IAnimated, ITickable
{
    protected AnimationHandler animHandler = new Mod_Test.AnimationHandlerTest(this);

    @Override
    public AnimationHandler getAnimationHandler() {
        return this.animHandler;
    }

    @Override
    public void update() {
        if (!this.getAnimationHandler().isAnimationActive("block"))
            this.getAnimationHandler().executeAnimation("block", 0);
    }

}
```

####Explanations

You need to implements IAnimated from library, and ITickable `net.minecraft.util.ITickable`

Create the field `animHandler` with your custom AnimationHandler, here `AnimationHandlerTest`
<br/>
We will create the class later keep calm !

In the `getAnimationHandler()` method return your custom AnimationHandler field
<br/>
And finally in the `update()` method check if your custom animation, here `block`, is active and execute them.

Now create your AnimationHandler class

***

### AnimationHandler Class

```java
import java.util.HashMap;

import lib.craftstudio.common.IAnimated;
import lib.craftstudio.common.animation.AnimationHandler;
import lib.craftstudio.common.animation.Channel;

/**
 * The Animation handler class to register all animations you want in static
 * method
 */
public class AnimationHandlerTest extends AnimationHandler
{
    public AnimationHandlerTest(IAnimated entity) {
        super(entity);
    }

    /** Map with all the animations. */
    public static HashMap<String, Channel> animChannels = new HashMap<>();

    /** Register the animation(s) */
    static {
        AnimationHandlerTest.animChannels.put("block", new ChannelBlockAnimation("block", 30.0F));
        AnimationHandlerTest.animChannels.put("idle", new ChannelIdleAnimation("idle", 30.0F));
    }

    @Override
    public void executeAnimation(String name, float startingFrame) {
        super.executeAnimation(AnimationHandlerTest.animChannels, name, startingFrame);
    }

    @Override
    public void stopAnimation(String name) {
        super.stopAnimation(AnimationHandlerTest.animChannels, name);
    }

}
```

#### Explanations

Extends your class with the AnimationHandler library class
<br/>
Create a `HashMap` who will contain your animation name and the Channel class generated with the CraftStudio Converter
<br/>
Add a static method to put your animations channels in the HashMap
<br/>
Here for example I have `block` and `idle` testing animations registered

And now, final thing, the TESR class

***

### TESR Class

```java

import net.minecraft.client.renderer.GlStateManager;
import net.minecraft.client.renderer.tileentity.TileEntitySpecialRenderer;
import net.minecraft.util.ResourceLocation;
import net.minecraftforge.fml.relauncher.Side;
import net.minecraftforge.fml.relauncher.SideOnly;

@SideOnly(Side.CLIENT)
public class TileEntityBlockTestRenderer extends TileEntitySpecialRenderer<TileEntityBlockTest>
{
    private final ModelBlockTest modelTest = new ModelBlockTest();

    @Override
    public void renderTileEntityAt(TileEntityBlockTest tileEntity, double x, double y, double z, float partialTicks, int destroyStage) {
        this.bindTexture(new ResourceLocation("testmod", "textures/block/blockTest.png"));
        GlStateManager.pushMatrix();
        GlStateManager.translate(x + 0.5D, y + 1, z + 0.5D);
        GlStateManager.scale(0.5D, 0.5D, 0.5D);
        this.modelTest.render(tileEntity);
        GlStateManager.popMatrix();
    }
}
```

###Explanations

In the TileEntitySpecialRenderer extended class I've added generic parameter of my TileEntity custom block class, like
<br/>
TileEntitySpecialRenderer<TileEntityBlockTest>
<br/>
Declare a new field of your custom Model class generated with the CraftStudio converter
<br/><br/>
And in the `renderTileEntityAt()` bind your custom block texture,
<br/>
Set the position of your block based on the double parameters of the method with `GlStateManager.translate()`
<br/>
Resize it if necessary with `GlStateManager.scale()` function
<br/>
And don't forget to call the `render()` method of your custom block !

####Tips:
<br/>
Register TESR in ClientProxy `init()` method to bind model renderer to custom block
<br/>
```java
ClientRegistry.bindTileEntitySpecialRenderer(TileEntityBlockTest.class, new TileEntityBlockTestRenderer());
```

And... TA DAAAAAAAAAAA !

<details> 
  <summary>Demo Spoiler</summary>
![](https://github.com/Leviathan-Studio/CraftStudio-Converter-Forge-Test/blob/master/images/animatedBlock.gif?raw=true)
</details>
