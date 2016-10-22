# Scene

## Overview
* A Scene is an abstract class
* Serves as the template for all Scenes in game
* Responsible for drawing all Renderable objects and updating classes implementing Updatable
* A Priority Queue manages renderables sorted by Layer
* An ArrayList stores Updatable classes

# Usage
* Create a subclass extending Scene
* Override onEnter and onExit (Optional)
* **N.B. update and draw can be overridden as well, but shouldn't need to be as all rendering and game updates are automatically applied in the Scene base class**