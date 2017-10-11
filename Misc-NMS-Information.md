## PathfinderGoal Deobfuscated Methods

The methods in the net.minecraft.server.PathfinderGoal class that all NMS pathfinder goals inherit are, roughly, something like this:

```java
// public boolean a()
public boolean canExecute(){}
   
// public boolean b()
public boolean canContinue(){}
 
// public void c()
public void setup(){}
   
// public void d()
public void finish(){}
 
// public void e()
public void move(){}
```

When trying to decipher the obfuscated NMS PathfinderGoals, knowing what these inherited methods mean is invaluable. You could also use this information to create and inject an entirely custom PathfinderGoal, implementing the required methods with whatever you intend.