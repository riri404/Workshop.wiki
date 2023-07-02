# Step 1: Set up the Registration Class:

* Create a new Java class called "Registration."
* Include the necessary import statements at the top of the file.

![image](https://github.com/riri404/Workshop/assets/76566650/fea90a72-24ca-4f16-85d1-5089b20ecbbb)

# Step 2
## Register Blocks and Items:

* Declare two DeferredRegister objects: **BLOCKS **for blocks and **ITEMS **for items. These objects will handle the registration process.
* Initialize the DeferredRegister objects with the appropriate registries (**ForgeRegistries.BLOCKS** and **ForgeRegistries.ITEMS**) and your mod ID (**WorkshopMod.MOD_ID**).
* Implement the `init()` method to register the DeferredRegister objects on the mod event bus using `FMLJavaModLoadingContext.get().getModEventBus()`
* Call the `register()` method on the BLOCKS and ITEMS objects inside the `init()` method.

```
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;
import net.minecraftforge.registries.DeferredRegister;
import net.minecraftforge.registries.ForgeRegistries;

public class Registration {
    public static final DeferredRegister<Block> BLOCKS = DeferredRegister.create(ForgeRegistries.BLOCKS, WorkshopMod.MOD_ID);
    public static final DeferredRegister<Item> ITEMS = DeferredRegister.create(ForgeRegistries.ITEMS, WorkshopMod.MOD_ID);

    public static void init() {
        IEventBus bus = FMLJavaModLoadingContext.get().getModEventBus();
        BLOCKS.register(bus);
        ITEMS.register(bus);
    }
}
```

## Create RegistryObjects for the Block:
* Declare a RegistryObject for your "Special Mushroom" block named `SPECIAL_MUSHROOM_BLOCK`.
* Use the `BLOCKS.register()` method to register the block with the specified name ("special_mushroom_block").
* Provide a lambda function as the second argument to create a new instance of the block with the desired properties.
* In this case, the block is created using the following:

```
import net.minecraft.block.Block;
import net.minecraft.block.material.Material;
import net.minecraftforge.fml.RegistryObject;

public class Registration {
    // ... (Previous code omitted for brevity)

    public static final RegistryObject<Block> SPECIAL_MUSHROOM_BLOCK = BLOCKS.register("special_mushroom_block",
            () -> new Block(Block.Properties.of(Material.STONE).strength(4f).requiresCorrectToolForDrops().noOcclusion()));
}

```

## Create RegistryObjects for the Block Item:
* Declare a RegistryObject for the item corresponding to the "Special Mushroom" block named SPECIAL_MUSHROOM_BLOCK_ITEM.
* Use the fromBlock() method to create the item from the existing block RegistryObject (SPECIAL_MUSHROOM_BLOCK).
* The fromBlock() method takes the block RegistryObject as its argument and returns a new item RegistryObject.
* The item is created using ITEMS.register() method with the block's path as the item's ID and a lambda function to create a new instance of BlockItem.

```
import net.minecraft.block.Block;
import net.minecraft.item.BlockItem;
import net.minecraft.item.Item;
import net.minecraftforge.fml.RegistryObject;

public class Registration {
    // ... (Previous code omitted for brevity)

    public static final RegistryObject<Item> SPECIAL_MUSHROOM_BLOCK_ITEM = ITEMS.register("special_mushroom_block",
            () -> new BlockItem(SPECIAL_MUSHROOM_BLOCK.get(), new Item.Properties()));
}
```
# Step 3: Implement the ClientSetup class
The ClientSetup class is responsible for client-side setup tasks. This includes registering client-specific features, such as rendering or GUI-related code. Here's what you need to do:

* Copy and paste the provided code for the ClientSetup class into your own ClientSetup class file.
* The init method in the ClientSetup class is called during the client setup event (FMLClientSetupEvent).
* Inside the init method, you can add code specific to client-side setup, such as registering renderers, setting up keybindings, or configuring GUIs.
* Make sure to update the method implementation to include the specific client-side functionality you want to add to your mod.

```
package workshop.setup;

import net.minecraftforge.api.distmarker.Dist;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.event.lifecycle.FMLClientSetupEvent;
import workshop.WorkshopMod;

@Mod.EventBusSubscriber(modid = WorkshopMod.MOD_ID, value = Dist.CLIENT, bus = Mod.EventBusSubscriber.Bus.MOD)
public class ClientSetup {
    public static void init(final FMLClientSetupEvent event){

    }
}

```

# Step 4: Implement the ModSetup class
The ModSetup class is responsible for common setup tasks that apply to both the client and server sides of your mod. Here's what you need to do:

* Copy and paste the provided code for the ModSetup class into your own ModSetup class file.
* The init method in the ModSetup class is called during the common setup event (FMLCommonSetupEvent).
* Inside the init method, you can add code that should be executed on both the client and server sides of your mod, such as registering event handlers or setting up mod configuration.
* Update the method implementation with the specific common setup tasks you want to perform for your mod.

```
package workshop.setup;

import net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent;

public class ModSetup {
    public static void init(final FMLCommonSetupEvent event){
        // Add your common setup code here
    }
}

```

# Step 5: Implement the main mod class, WorkshopMod
The WorkshopMod class serves as the entry point for your mod and sets up its main functionalities. Here's what you need to do:

* Copy and paste the provided code for the WorkshopMod class into your own WorkshopMod class file.
* Make sure to update the MOD_ID constant to a unique identifier for your mod.
* In the constructor of the WorkshopMod class, you'll find several important setup steps:
* Registration.init(); initializes the registration of blocks and items using the DeferredRegister system.
     * modEventBus.addListener(this::commonSetup); registers the commonSetup method to be called during the common setup event.
     * MinecraftForge.EVENT_BUS.register(this); registers the WorkshopMod class itself to the Forge event bus for handling events.
     * modEventBus.addListener(this::addCreative); registers the addCreative method to be called when building the creative mode tab contents.
     * Customize the commonSetup method to include any additional common setup tasks you need to perform.
     * Customize the addCreative method to add your custom block (Registration.SPECIAL_MUSHROOM_BLOCK_ITEM) to the creative mode tab for building blocks.

```
package workshop;

import com.mojang.logging.LogUtils;
import net.minecraft.client.Minecraft;
import net.minecraft.client.renderer.ItemBlockRenderTypes;
import net.minecraft.client.renderer.RenderType;
import net.minecraft.world.item.BlockItem;
import net.minecraft.world.item.CreativeModeTabs;
import net.minecraft.world.item.Item;
import net.minecraft.world.level.block.Block;
import net.minecraft.world.level.block.Blocks;
import net.minecraft.world.level.block.state.BlockBehaviour;
import net.minecraft.world.level.material.Material;
import net.minecraftforge.api.distmarker.Dist;
import net.minecraftforge.client.model.renderable.ITextureRenderTypeLookup;
import net.minecraftforge.common.MinecraftForge;
import net.minecraftforge.event.CreativeModeTabEvent;
import net.minecraftforge.event.server.ServerStartingEvent;
import net.minecraftforge.eventbus.api.IEventBus;
import net.minecraftforge.eventbus.api.SubscribeEvent;
import net.minecraftforge.fml.common.Mod;
import net.minecraftforge.fml.event.lifecycle.FMLClientSetupEvent;
import net.minecraftforge.fml.event.lifecycle.FMLCommonSetupEvent;
import net.minecraftforge.fml.javafmlmod.FMLJavaModLoadingContext;
import net.minecraftforge.registries.DeferredRegister;
import net.minecraftforge.registries.ForgeRegistries;
import net.minecraftforge.registries.RegistryObject;
import org.jetbrains.annotations.Debug;
import org.slf4j.Logger;
import workshop.setup.Registration;

@Mod(WorkshopMod.MOD_ID)
public class WorkshopMod
{
    public static final String MOD_ID = "workshopmod";
    private static final Logger LOGGER = LogUtils.getLogger();

    public WorkshopMod()
    {
        IEventBus modEventBus = FMLJavaModLoadingContext.get().getModEventBus();

        Registration.init();

        modEventBus.addListener(this::commonSetup);

        MinecraftForge.EVENT_BUS.register(this);

        modEventBus.addListener(this::addCreative);
    }

    private void commonSetup(final FMLCommonSetupEvent event) {

    }

    private void addCreative(CreativeModeTabEvent.BuildContents event) {
        if(event.getTab() == CreativeModeTabs.BUILDING_BLOCKS){
            event.accept(Registration.SPECIAL_MUSHROOM_BLOCK_ITEM);
        }
    }

    @Mod.EventBusSubscriber(modid = MOD_ID, bus = Mod.EventBusSubscriber.Bus.MOD, value = Dist.CLIENT)
    public static class ClientModEvents {
        @SubscribeEvent
        public static void onClientSetup(FMLClientSetupEvent event) {
        }
    }
}

```