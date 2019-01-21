The Asset Definition allows users to specify non-static values in their component, entities, and system definitions. Meaning, when setting a Component's default values, the user may not want to have it be the same everytime. For example, if a user wants an entity to spawn in a random position in the world instead of a set, or static, spot, the might create an asset to do this. 

They can create an Asset Definition, perhaps named RandomIntegerAsset:

```groovy
pack "Core"
asset RandomIntegerAsset {
	fields min:int, max:int
	run {
		return (int)(Math.random() * (max-min)) + min
	}
}
```
This can be then called with an Asset call:
```groovy
[ asset : "RandomIntegerAsset" ]
```