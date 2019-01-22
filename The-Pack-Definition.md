Packs are essentially the mod that the user creates for the game. It lists every thing inside the pack. It also notes what other packs it depends on. As well as what systems are active when the pack is loaded into the game:
```groovy
pack Core {
	author 	"Jan"
	display "CORE"
	info	"The core engine of the game"

	assets "RandomIntegerAsset"
	
	components "PositionComponent",
		   "VelocityComponent",
		   "FollowMouseComponent"

	entities "PlayerEntity",
		 "PelletEntity"

	systems	"MovementSystem", 
		"FollowMouseSystem", 
		"RenderSystem"

	active "MovementSystem",
	       "FollowMouseSystem",
 	       "RenderSystem"
}
```