The Asset Definition allows users to specify non-static values in their component, entities, and system definitions. Meaning, when setting a Component's default values, the user may not want to have it be the same everytime. For example, if a user wants an entity to spawn in a random position in the world instead of a set, or static, spot, the might create an asset to do this. 

They can create an Asset Definition, perhaps named RandomIntegerAsset:

```groovy
pack "Core"
asset RandomIntegerAsset {
	given min:int, max:int
	run {
		return (int)(Math.random() * (max-min)) + min
	}
}
```
This can be then called with an Asset call:
```groovy
[ asset : "RandomIntegerAsset", min:0, max:10]
```
Defaults can also be set so the user doesn't need to do it every time. 
```groovy
pack "Core"
asset RandomIntegerAsset {
	given min:int, max:int
	defaults min:0, max:10
	run {
		return (int)(Math.random() * (max-min)) + min
	}
}
```
Now the call can look like this:
```groovy
[ asset : "RandomIntegerAsset" ]
```

The user can now use this as a value for a default:
In components:
```groovy
component PositionComponent {
	fields x:int, y:int
	defaults x:[ asset : "RandomIntegerAsset" ],
		 y:[ asset : "RandomIntegerAsset" ]
}
```
In entities:
```groovy
entity PlayerEntity {
	components "PositionComponent",
		   "VelocityComponent",
		   "SpriteComponent"
	defaults PositionComponent:[ 
			x:[asset : "RandomIntegerAsset"], 
			y:[asset : "RandomIntegerAsset"]
		 ],
		 VelocityComponent:[ 
			x:[asset : "RandomVelocityAsset", min:0, max:1], 
			y:[asset : "RandomVelocityAsset", min:0, max:1]
		 ]
}
```
### The Translation

The Asset Definition gets translated to the following:
```groovy
package pack.core.assets

import com.badlogic.ashley.core.*
import com.badlogic.gdx.graphics.g2d.*
import com.badlogic.gdx.files.*
import com.badlogic.gdx.math.*
import com.badlogic.gdx.graphics.*

class RandomInteger extends Closure {
	int min
	int max

	@Override
	def call() {
			
		Random rand = new Random()
		return rand.nextInt(max-min) + min


	}

	RandomInteger() {
		super(null)
		min = 0
		max = 10
	}
}
```