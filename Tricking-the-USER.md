Groovy is such a well made language for creating DSLs, as well as a visually appealing language as well, it is in USER's best interest that we use it. BUT what if I said that the user of USER will also be using it?

Groovy can disguise itself as a different language. For example, Gradle looks like a language on its own but in reality is is truly just Groovy that has given meaning to itself. Here is a better example:

Suppose we want to create a language that describes a conversation. In Groovy, saying something to the user usually looks like this:
```groovy
println "Hello"
```
This is fine, but for an experience free user the term `println` has no meaning and must be explained its use, and for a more curious ( or stubborn ) user, exactly what its doing. But given this hypothetical language another word that can be used for printing out "Hello" can be "say". What if the user can write `say "Hello"` for the same effect. 

To accomplish this, Groovy's unique features of closures, bindings, and shells can help. A shell is basically a wrapper for a script. A script can be run without a class inside. However, this script needs context to be run. This is what a Shell is; it is context in which a script can run. A binding furthers the context by providing variables and meaning to terms that the script sees. More on this later. A closure can be seen as a method, or a script that has object like properties; it can be passed around, called, and reassigned. With these features we can replace `println` with `say`.

First we need to set up the Binding:
```
binding = new Binding()
```
What follows is assigning meaning to variables found in the binding. Specifically, the 'say' variable.
```groovy
binding.say = { String s -> 
    println s
}
```
Here we set the `say` variable in binding to the closure above. In Java this would be considered a lambda expression. So whenever this lambda is called it expects a String, exactly like the `println` function (in fact we are just wrapping `println` with a closure.)

After we have constructed all necessary binding variables we can construct our Shell. In this case it is called GroovyShell. 

```groovy
shell = new GroovyShell(binding)
```
And now that we have the shell we can now "compile" user scripts for the conversation DSL. I use compile very lightly here because to the user it might seem like we are compiling, but in reality we are running their Groovy script in our Binding, the context that we set up for this mini-DSL that is conversations.

Given the file that the user wants to run,`userFile`, we can just do:
```groovy
shell.evaluate(userFile)
```

So now the user can type something pretty abstract for the computer and have it do what they mean: 
```groovy
say "Hello, World!"
```

This is tricking the user into writing Groovy without them knowing it, or even what it is. But because of the strength of Groovy this is completely possible with USER, this developing DSL.

This will be the idea behind the translator.
The user will write a script that gives all the information to the translator so it can do its thing.