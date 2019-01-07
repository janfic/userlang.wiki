The Script Definition is used to define scripts that will be used in the game. More precisely, it acts as a way of implementing behaviors that a System might deem useful, such as adding values or drawing a sprite. The Script can be seen as a function. Primarily it will be used in Systems for algorithms. However, it can be used much like an [Asset] can. An Asset is primarily used by Components and Entities when creating their defaults, they can also be used in Systems when setting some Components values. A Script CANNOT be made or used inside another Script. An Asset can be Referenced inside a Script and inside another Asset.

Here is code in Groovy that acts as a Script:
```groovy
class RandomInteger extends Closure {
    int min
    int max
    @Override
    def call() {
        Math.random() * (max - min) + min
    }
    
    RandomInteger() {
        super(null)
    }
}
```