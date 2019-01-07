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
The Script is just a class that is also a closure. This means anything calling or using a script just needs to initialize then call it:
```groovy
    z = new RandomInteger([min:0, max:10])()
```
This is how a Script Definition looks:
```groovy
pack "core"
script RandomInteger {
    given min:int, max:int
    run "Math.random() * (max - min) + min"
}
```
Lets break it down:
The `script` keyword is similar to the `component` keyword; they both tell the translator what we are translating. The structure is the same as a Component Definition. The main two differences are that instead of `fields` we have `given`. This change is optional to the user. The user can still use `fields` when writing Script Definitions but it cannot use `given` when writing Component Definitions.

The `run` keyword denotes the start of the script in quotes.
That is all to scripts!

### Implementation
The `script` keyword can be implemented much like we did `component`:
```groovy
binding.script = {
    translation.type = "Script"
}
```
Since every translation is using the same script we dont need to add `pack` or the file name! Instead we need to add `given` and `run`:
```groovy
