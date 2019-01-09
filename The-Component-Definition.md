### Preface

Components in a Entity-Component System represent qualities of an entity. These qualities, such as a PositionComponent or a VelocityComponent, need a way of representing this attribute. This is done with variables. NOTE: That a common rule in ECSs is that Components are only "data bags" and nothing more, making the creation and use of them easy for us, the translator, and the user.

In Ashley a Component written in Java looks like this.

```java
import com.badlogic.ashley.core.Component;
public class PositionComponent implements Component {
    float x, y, z;
    
    public PositionComponent() {
        x = 0;
        y = 0;
        z = 0;
    }
}
```

This may seem simple to some, but not all, especially to those with no programming experience. A solution to this is clearly a DSL. My first instinct, knowing Groovy, was to see how this looked like in Groovy. Perhaps it will be easier to read without the syntax fluff:

```groovy
import com.badlogic.ashley.core.Component
class PositionComponent implements Component {
    float x, y, z
    PositionComponent() {
        x = 0
        y = 0
        z = 0
    }
}
```
Clearly, Groovy and Java look very similar. But with Groovy this can be even further broken down to a simpler definition. Even the removal of semi-colons are a step to less user confusion. I think this proves a point in how Groovy can be used to simplify the burden on the user, and even to sometimes completely trick the user.

### Specification of Component Definition

The structure of a Component Definition will look like this:
```groovy
component PositionComponent {
    pack "core"
    fields x:int, y:int
    defaults x:0, y:0
}
```

Though lets focus on the basic structure. A keyword `component` then the name of the file `PositionComponent` then a closure to set define fields in the Component.

The purpose of the `component` keyword is to tell the translator that we are translating a Component Definition. The next word is the name, that will match the file name, this will make more sense later. Next is a closure, marked by a set of a braces. 

We can define the component much like we did in [Tricking the USER] similar to the `say` keyword we created.

To do this we need to add to the Binding: 
```groovy
binding.component = {
    translation.type = "Component"
}
```

With this in mind, we can do something similar with the name. However this is tricky because when the user writes the name of the component in the script, the Shell does not know what it means. And because it is not a keyword, it can be anything this may look tricky, but there is an even trickier solution. If we make it a rule that the name of the file should be the name of the definition we have that information on hand when we create the binding. This means we can create a closure with the file name and the user must use that name to have the script run successfully. It will look something like this:
```groovy
//assume this block has been passed a File object named 'file'
translation.name = file.name.substring(0, file.name.lastIndexOf('.'))
binding."$translation.name" = { Closure body ->
    body()
    return body
}
```
Groovy allows the syntax of creating a map entry with a . followed my the name or string containing the name. In a String in a Groovy the '$' is an escape character to allow variables to be replaced by their values. This is how we can give meaning to the name in the script the user creates.

The `body()` is there to run the closure passed to this closure. This will allow the block after the name, the one that gives more information to the translator to be run. The `return body` after that is just a return statement that returns the closure to prevent it from returning the result of the closure.

### Fields
Each Component must contain fields so it can contain the data necessary in the game. A field is required two things, a name and a type, and we need a list of them. The best data structure for this is a Map. The Map in Groovy is very useful and easy to read to the average user. Our syntax for our USER fields declaration will look like this:
```groovy
component PositionComponent {
    fields name:type, name:type, name:type
}
```
this may feel unintuitive to programmers that have coded in a typed language. But to the average user this, I perceive won't be a large issue. In fact, later it may be possible so the order doesn't matter, with the use of some checking before translation. In addition, because we are using Groovy Maps the syntax is pretty free. These are also valid ways to write it:
```groovy
fields x:float,
       y:float,
       z:float
```
or
```groovy
fields (x:float, y:float, z:float)
```
There is a lot of freedom in this regard. Perhaps too much. If we place the `fields` closure inside the main binding, then users will be able to write this anywhere in the Component Definition, not just the body.

Instead of this:
```groovy
binding.fields = { Map map ->
    translation.fields = map
}
```
We should instead add it to the body:
```groovy
binding."$translation.name" = { Closure body ->
    body.fields = { Map map ->
         translation.fields = map
    }
    body()
    return body
}
```
### Defaults
Every Component when created is given value(data) to start with. These values can be given in a variety of ways. The first way is for the System that controls the creation of them, perhaps a spawning system, initializes them with predefined values. This may seem a good way of doing things, but Systems must be written by the user, and giving them an extra task, initializing Components, will lessen their understanding or burden them with mundane tasks in the game. A solution to this is to let the user create default values for the components. This can simply be expressed as a list, much like the fields list the user writes. This similar format makes it easier to learn as well:
```groovy
component PositionComponent {
    fields x:int, y:int, z:int
    defaults x:0, y:0, z:0
}
```
In here the user would have the default values of this PositionComponent to be `(0, 0, 0)`. This can be added to the DSL similarly (exactly) how we added fields:
```groovy
binding."$translation.name" = { Closure body ->
    body.fields = { Map map ->
        translation.fields = map
    }
    body.defaults = { Map map ->
        translation.defaults = map
    }
    body()
    return body
}
```
Defaults can be a little tricky if you think more about them and the data that Components can hold. What if the Component was named "SpriteComponent" and variables stored an animation? This can be done with the use of a closure:
```groovy
defaults sprite:{new Sprite("path/to/sprite.png")}
```
However, to expect an average user to know what this means and to do it correctly without aggravation or difficulty is a little far-fetched. This is where the use of Asset and Script Definitions come in handy. With Assets and Scripts the user can define one, or use a predefined one. Assets and Scripts are just a closure similar to this one that returns a new object but it contains more information, to the translator, and game. So now this can be acceptable:
```groovy
defaults sprite:[asset:"SpriteAsset"]
```
or
```groovy
defaults x:0, y:0, z:[script:"RandomInteger", min:0, max:100]
```
More info will need to be determined by the translator, and more information will be needed from the user (such as what pack the asset or script is from).

To add this feature we must do some tricky things in the writer, the translator still interprets the `[script:"RandomInteger", min:0 , max:100]` as part of the map:
```groovy
translation.defaults.each({
    if(it.value instanceof Map) {
        output.println "\t\t$it.key = new $it.value.script(${it.value - [script:it.value.script]})()".replace("[","").replace("]","")
    }
    else {
        output.println "\t\t$it.key = $it.value"
    }
})
```
### Packs
We also need a way to tell the translator which Pack the Component is in. This is simple as well. The USER code can look like this
```groovy
component TestComponent {
    pack "core"
    fields x:float, y:float
}
```
To do this is the same. USE THE BINDING. However, unlike the fields and the defaults we want the pack to have more freedom of where it can be placed. For example, much like in Java the current package is the first line of any class. To allow this and cater to programmers knowing this, we should allow the `pack "___"` line to be placed anywhere:
```groovy
pack 'core'
component TestComponent {
    fields x:float, y:float
}
```
So we assign it to the main binding:
```groovy
binding.pack = { String p ->
    translation.pack = p
}
```