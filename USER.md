### Keywords
* `component`|`components`
* `asset`|`assets`
* `entity`|`entities`
* `pack`
* `fields`
* `given`
* `run`
* `defaults`
* `family`
* `families`
* `eachFrame`
* `endFrame`
* `eachEntity`
* `active`
***
### Definition Structure
```groovy
pack "packname"
component|asset|entity|system DefinitionName {
	fields|given fieldName:type
	defaults fieldName : value, 
		 fieldName : [ asset|make : "AssetName"|Type , argumentName : value]
	//for Entities
	components "ComponentName",
		   "ComponentName",
		   ...
	//for Systems
	family componentName:"ComponentName", ...
	families familyName:["ComponentName",
			     "ComponentName",...],
		 familyName:["ComponentName",
			     "ComponentName",...],
		 ...
	eachFrame|endFrame {
		...
	}
	eachFrame familyName:{
		...
	}
	//for assets
	run {
		...
	}
}
```
