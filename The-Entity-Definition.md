The Entity Definition is one of the simplest definition that the user will encounter. Components are the only thing that an Entity needs to define, other than optional default values for those components. This is done with the addition of the `components` keyword and of course the `entity` keyword. For example:

```groovy
entity PlayerEntity {
	components "PositionComponent",
		   "VelocityComponent",
		   "FollowMouseComponent",
		   "CircleComponent",
		   "MassComponent"
	defaults MassComponent:[ mass : 12 ]
}
```