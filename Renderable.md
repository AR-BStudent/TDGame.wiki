# Guide to using Renderables

## What is a Renderable?
* An abstract class representing an object to be drawn on screen
* A Renderable contains information about how an object is displayed, including Scale, Rotation and Sprite
* A Renderable is self registering, which means once you create one it will be rendered automatically until it is explicitly removed
* All Renderables are managed by a Priority Queue, inside Scene
* **N.B. Scene is responsible for calling draw on each Renderable**
* Z Order is determined by the Layer enum inside Renderable

## Getting started
1. Extend from Renderable class
2. Call Renderable constructor, providing and image path and Layer
3. That's it

## Code Samples
Base constructor to be called by all classes extending Renderable

`super(_imagePath, z);`

Rotations can be applied directly (in radians)

'setRotation(float radians)'



