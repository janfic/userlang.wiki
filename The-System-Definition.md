The System Definition is the most complex definition of them all. Incorporating almost all previous features of the language, this definition will most likely be the most difficult of all of them, because all the moving parts.

First the user must make sure they have a clear understanding of [families]. Families are the core concept of systems. A family groups entities based on shared components, and makes these components interact.

But before we delve into that it is important to reiterate the structure of the game. In the game, there is an engine. This engine holds all the entities and all the active systems, along with some entity-less components floating around for future use. Every frame of the game, each system gets updated to do a calculation. And in this calculation it can directly manipulate components of entities, make entities, or use the data in some other matter, rendering for example.

### Concrete Examples
It is known that the game it can be assumed that every entity with a PositionComponent and a VelocityComponent must be moving. But Entities only hold Components, and Components only hold data, no behaviors. That is one of the base rules of an Entity-Component System game, objects do not have behaviors, but the systems that they are a part of form their behavior. So again, if we want every entity with a PositionComponent and a VelocityComponent in it to move based on its velocity we must make a system to make this behavior. 

First we make the system:
```groovy
pack "core"
system MovementSystem {

}
```
This System Definition currently does not know the entities it is controlling. So now we must define the family that it wants to manipulate, every Entity that has a Velocity and Position Component. We can define a family as such:
```groovy
pack "core"
system MovementSystem {
	family position:"PositionComponent",
	       velocity:"VelocityComponent"
}
```
Now the system has a family, meaning it has something to work with. The default name for this family is called `entities`. Each entity in this family has a PositionComponent and a VelocityComponent. When referring to these Components, we call them `position` and `velocity` respectively. These names can be what the user wants but each component must have a unique name. For more on family defining look [here].

Next the system needs to know what to do with these components and entities. We know the system is altering them with each frame. But it must do this for every entity in this family. So we write:
```groovy
everyEntity entities:{

}
```
`everyEntity` denotes that we are going to do a calculation for every Entity in a family. that family being `entities` denoted by the next word. We use a colon to denote the beginning of our script. And braces to enclose it. 
What we would like to do is to simply add the velocity to the position. So:
```groovy
eachEntity entities:{
	position.x += velocity.x
	position.y += velocity.y
}
```
Now we can add this to the Definition.
```groovy
pack "core"
system MovementSystem {
	family position:"PositionComponent",
	       velocity:"VelocityComponent"
	eachEntity entities:{
		position.x += velocity.x
		position.y += velocity.y
	}
}
```
## Complexity
This may seem simple but what if we wanted to spawn in some entities instead of altering them? How would we even start?

A scenario in which this may be useful is if there was coins for the Player to pick up, or pellets for a snake to slither on. Lets add pellets randomly to a 2d grid.

First wee can say a Pellet has attributes that include but are not limited to a PositionComponent, and a NutritionComponent, how much food it is worth to the snake, and a SpriteComponent.

The PelletEntity Definition might look like this:
```groovy
pack "snake"
entity PelletEntity {
	components "PositionComponent",
		   "NutritionComponent",
		   "SpriteComponent"
	defaults NutritionComponent:[amount: 2],
		 SpriteComponent:[path:"apple.png"]
}
```
Now we can make the SpawnPelletSystem:
```groovy
pack "snake"
system SpawnPelletSystem {
	
}
```
Note this system doesnt need a family because we aren't changing entities, only adding them. Because we are doing this we do need a timer so we don't add a Pellet every frame. This can be a field!
```groovy
pack "snake"
system SpawnPelletSystem {
	fields timer:int
	defaults timer:0
}
```
Now we want every frame to add to the timer, and if we reach a 5000, being in miliseconds we will add another pellet. But because we don't have a family or any entities to manipulate we cannot use `eachEntity`. But we can use `eachFrame`:
```groovy
eachFrame {
	timer += deltaTime
	if(timer > 4999) {
		timer = 0
		engine.add([entity : "PelletEntity"])
	}
}
```
Simple! This code just adds the time since last frame, `deltaTime`, does a check and if it is met then sets the timer to 0 and adds an pellet entity to the engine.

### Frame Options
Systems sometimes need to specify what to do at the end of the frame. For example if you had some tool and you need to tell the game to stop using the tool. For example, the RenderSystem has a family of Entities with a PositionComponent and a SpriteComponent. This requires a `SpriteBatch` tool to draw these sprites. The system will look like this:
```groovy
pack "Core"
system RenderSystem {
	fields batch:SpriteBatch
	defaults batch:[make:SpriteBatch]

	family position:"PositionComponent",
	       sprite:"SpriteComponent"

	//the batch requires a call to begin
	eachFrame {
		batch.begin()
	}

	eachEntity entities:{
		batch.draw(sprite.sprite, position.x, position.y)
	}

	//the batch requires a call to end
	endFrame {
		batch.end()
	}
}
```

### Multi-Family Systems
Systems sometimes require two families, or sometimes more (highly unlikely). An example of this may be collisions. When two entities collide. What if when a PlayerEntity collides with a PelletEntity. How can this be represented with a system?

We would deefine two families with the `families` keyword and then add the logic to the `eachEntity` code
```groovy
system EatPelletSystem {
	families pellets:[ position:"PositionComponent",
		           nutrition:"NutritionComponent",
			   hitbox:"HitBoxComponent",
                           ...
                         ],
		 players:[ position:"PositionComponent",
		          hitbox:"HitBoxComponent",
                          velocity:"VelocityComponent",
                          ...
                        ]
	eachEntity players:{
		eachEntity pellets:{
			...code comparing hitboxes...
		}
	}
}