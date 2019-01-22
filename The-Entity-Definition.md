The Entity Definition is one of the simplest definition that the user will encounter. Components are the only thing that an Entity needs to define, other than optional default values for those components. This is done with the addition of the `components` keyword and of course the `entity` keyword. For example:

```groovy
pack "Core"
entity PlayerEntity {
	components "PositionComponent",
		   "VelocityComponent",
		   "FollowMouseComponent",
		   "CircleComponent",
		   "MassComponent"
	defaults MassComponent:[ mass : 12 ]
}
```
The translated result looks like this:
```groovy
package pack.core.entities

import pack.core.assets.*
import pack.core.components.*

import com.badlogic.ashley.core.Entity

class PlayerEntity extends Closure<Entity> {
	@Override
	Entity call() {
		Entity entity = new Entity()
		entity.add(new PositionComponent())
		entity.add(new VelocityComponent())
		entity.add(new MassComponent())
		entity.add(new CircleComponent())
		entity.add(new FollowMouseComponent())
		return entity
	}

	PlayerEntity() {
		super(null)
	}
}
```
Because an Entity is just a list of components, it is really just a factory that can make entities. Adding components is simple, and won't cause any problems unless compiled before the listed components.
