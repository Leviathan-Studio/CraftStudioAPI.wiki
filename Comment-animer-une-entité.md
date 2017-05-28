Nous allons voir comment animer une entité avec les animations de CraftStudio

***

## Pré-requis

Vous allez avoir simplement besoin de la classe d'une entité prête à être animée, vous trouverez un tutoriel simple pour créer une entité sur [MinecraftForgeFrance](https://www.minecraftforgefrance.fr/showthread.php?tid=648) car nous n'expliqueront pas la démarche complète ici.

***

## La classe de l'Entité

```java
public class EntityTest extends EntityAnimal implements IAnimated
{
    protected AnimationHandler animHandler = CraftStudioApi.getNewAnimationHandler(this);

    public EntityTest2(World par1World) {
        super(par1World);
        this.animHandler.addAnim(Mod_Test.MODID, "votre_animation", "votre_modele", false);
        this.setSize(1.0F, 1.5F);
        this.tasks.addTask(1, new EntityAILookIdle(this));
        this.tasks.addTask(2, new EntityAIWatchClosest(this, EntityPlayer.class, 10));
        this.initEntityAI();
    }

    @Override
    protected void entityInit() {
        super.entityInit();
    }

    @Override
    protected void applyEntityAttributes() {
        super.applyEntityAttributes();
        this.getEntityAttribute(SharedMonsterAttributes.MAX_HEALTH).setBaseValue(4.0D);
        this.getEntityAttribute(SharedMonsterAttributes.MOVEMENT_SPEED).setBaseValue(0.25D);
    }

    @Override
    public AnimationHandler getAnimationHandler() {
        return this.animHandler;
    }

    @Override
    public EntityAgeable createChild(EntityAgeable ageable) {
        return null;
    }

    @Override
    public UUID getUUID() {
        return this.getPersistentID();
    }
}
```

W.I.P