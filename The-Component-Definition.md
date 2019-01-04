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
        x = 0;
        y = 0;
        z = 0;
    }
}
```
Clearly, Groovy and Java look very similar. But with Groovy this can be even further broken down to a simpler definition. Even the removal of semi-colons are a step to less user confusion. I think this proves a point in how Groovy can be used to simplify the burden on the user, and even to sometimes completely trick the user.