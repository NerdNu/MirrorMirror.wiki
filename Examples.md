MirrorMirror is primarily a library plugin for other Bukkit/Spigot plugins to use as a layer of abstraction, creating a relatively simple API for modifying entity AI without creating NMS dependencies. Below are some sample use cases.


## Add AI to Giants

[Giants](https://minecraft.gamepedia.com/Giant) are available to spawn in Minecraft, but Mojang doesn't apply any AI to them. So let's give them regular zombie behaviour!

```java
LivingEntity base = (LivingEntity) loc.getWorld().spawnEntity(loc, EntityType.GIANT);
ExtendedEntity e = new ExtendedEntity(base); //wrap the entity with MirrorMirror's ExtendedEntity
e.injectGoal(0, new FloatGoal(base));
e.injectGoal(2, new MeleeAttack(base, 1.0d, false));
e.injectGoal(5, new MoveTowardRestriction(base, 1.0d));
e.injectGoal(7, new RandomStrollLand(base, 1.0d));
e.injectGoal(8, new LookAtPlayer(base));
e.injectGoal(8, new RandomLookAround(base));
e.injectGoal(6, new MoveThroughVillage(base, 1.0d, false));
e.injectTarget(1, new HurtByTarget(base, true, "EntityPigZombie"));
e.injectTarget(2, new NearestAttackableTarget(base, "EntityHuman"));
e.injectTarget(3, new NearestAttackableTarget(base, "EntityVillager"));
e.injectTarget(3, new NearestAttackableTarget(base, "EntityIronGolem"));
```

The above goals and targets, and their associated priorities, are straight from the NMS EntityZombie class. The one change is the use of PathfinderGoalMeleeAttack instead of PathfinderGoalZombieAttack, because the latter will only accept an actual Zombie entity.

The Giant will roam around and attack like a regular zombie now, until the server restarts. This is because the changes MirrorMirror makes to the entity are not persistent. To make Giants retain their AI across restarts, you would have to re-add it in an event, such as on chunk load.


## Modify Creeper Explosion Radius and Fuse Time

MirrorMirror exposes a couple of setter methods to modify the radius of a creeper explosion, as well as the maximum number of ticks for the fuse delay before it goes boom.

```java
ExtendedEntity e = new ExtendedEntity(livingEntity);
e.setCreeperExplosionRadius(12); // 12 block radius
e.setCreeperMaxFuseTicks(8); // the maximum fuse time will only be 8 ticks
```


## Make an Entity Walk to a Specified Location

MirrorMirror has a convenient `walkTo(Location loc)` method that hooks into Minecraft's navigation system and makes the entity pathfind to the specified location and walk to it.

```java
LivingEntity livingEntity = (LivingEntity) loc.getWorld().spawnEntity(loc, EntityType.CHICKEN);
ExtendedEntity e = new ExtendedEntity(livingEntity);
e.walkTo(livingEntity.getLocation().add(10, 0, 0), 1.0f); //go 10 blocks relative on the Z axis at regular speed
```


## A Passive Zombie That Looks Around

In this example, we'll make use of the alternate signature for `injectGoals()`, which takes a variable number of arguments. Whereas in previous examples, we manually cleared the existing goals and injected individual goals with specific priorities, this alternate syntax will automatically clear existing goals and insert the goals with ordinal priorities matching the position in the method call. `injectTargets()` also has this alternate syntax.

The zombie in this example should do nothing but stand around, looking at the nearest player, and float if spawned in water. (Mobs that lack `FloatGoal` will sink and drown.)

```java
LivingEntity base = (LivingEntity) loc.getWorld().spawnEntity(loc, EntityType.ZOMBIE);
ExtendedEntity e = new ExtendedEntity(base);
e.injectGoals(
    new FloatGoal(base),
    new LookAtPlayer(base)
);
e.clearTargets();
```


## A Skeleton that Shoots Villagers and Avoids Chickens

This sample Skeleton will aggressively seek out and shoot villagers, hide from the sun, and run away from any chickens it comes across. If a player attacks it, it will become aggressive to the player.

```java
LivingEntity livingEntity = (LivingEntity) loc.getWorld().spawnEntity(loc, EntityType.SKELETON);
ExtendedEntity e = new ExtendedEntity(base);
e.clearGoals();
e.injectGoal(1, new BowShoot(base, 1.0d, 20, 15.0f));
e.injectGoal(3, new FleeSun(base, 1.5d));
e.injectGoal(3, new AvoidTarget(base, "EntityChicken", 2.0F, 1.0D, 1.2D));
e.clearTargets();
e.injectTarget(1, new HurtByTarget(base, true, "EntityHuman"));
e.injectTarget(2, new NearestAttackableTarget(base, "EntityVillager"));
```


## A Llama That Caravans and Spits at Players

The `LlamaFollow` goal will cause a Llama to join caravans, while the `ArrowAttack` goal is used with llamas for the spit attack.

```java
e.clearGoals();
e.injectGoal(1, new LlamaFollow(base, 2.0d));
e.injectGoal(2, new ArrowAttack(base, 1.25d, 40, 20.0f));
e.clearTargets();
e.injectTarget(1, new NearestAttackableTarget(base, "EntityHuman"));
```