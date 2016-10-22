# Updatable (interface)

## Overview
* Represents game logic behaviour
* Any class wishing to have a "game loop" should implement
* Auto registers with all updates being managed by Scene

## Usage
1. Implement Updatable
2. Override update and put any game logic in there (**N.B. update should not be used for visuals as these are done by Renderable**)
3. Call 'registerUpdates()' in your class's constructor
4. To disable updates, call 'stopUpdates()'