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