An Entity-Component System (ECS) based game is data driven system. Entities hold components, and these components hold data that systems can manipulate accordingly. The key parts found in a ECS are:
* Components ( Holds Data )
* Entities ( Holds Components )
* Systems ( Manipulates Entities using Families )
* Families ( Sorts Entities based on the types of Components in them )
* Assets ( Objects used for the creation of Components dynamically ) ( only found in USER IDE )
* Engine ( Holds active Systems, Entities, and unused Components )

The main feature of a ECS is the easy adding and removing of Components to Entities. This changes their behavior on the fly due to the way Systems, and Families work.

The ECS this DSL will be using is Ashley, an extension for the game framework, libGDX. More details about these two can be found here: 
[libgdx](https://libgdx.badlogicgames.com/)
[ashley](https://github.com/libgdx/ashley/wiki)