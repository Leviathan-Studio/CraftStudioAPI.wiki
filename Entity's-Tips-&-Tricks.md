# Entity's tips & tricks

***

####_Random animation execution_

For example you have an "idle" animation for entity, but with the craftstudio system all animations ticks are the same.
So to randomize the starting frame, in you entity class in the if/else condition call the random field and the `nextInt()` method

```java
if (!this.getAnimationHandler().isAnimationActive("idle"))
            this.getAnimationHandler().executeAnimation("idle", this.rand.nextInt(60));
```

For this example I have 60 total frames for my animation, to know how total frames have your generated animations go into the ChannelAnimation generated class and take a look in the `super()` method

```java
 public ChannelIdleAnimation(String name, float fps) {
        super(name, fps, 60, Channel.EnumAnimationMode.LOOP);
    }
```

Here it's **60**

And voilà !

<details> 
  <summary>Demo Spoiler</summary>
![](https://github.com/Leviathan-Studio/CraftStudio-Converter-Forge-Test/blob/master/images/tips/tipsEntityRandomAnim.gif)
</details>

***
