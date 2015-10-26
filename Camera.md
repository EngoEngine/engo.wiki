This tutorial will explain a bit more on how the `Camera` works, and more importantly: how you should use it. 

## Coordinates
Everything you do and see within `engi`, is related to coordinates. Please imagine the following line of code:
```go
awesomeSpace := engi.SpaceComponent{engi.Point{25, 35}, 90, 100}
```
This effectively means: 

From the center of the game `(0, 0)`,
* go `25` units to the right and
* go `35`units to the bottom.

To create something that
* has a width of `90` units and
* has a height of `100` units.

If we don't want to go `25` units to the right, but let's say, `400` to the left, the code simply becomes:

```go
greatSpace := engi.SpaceComponent{engi.Point{-400, 35}, 90, 100}
```

## The Camera
Most things within `GLFW` / `OpenGL`, are being rendered by the GPU. This is a good thing, because the GPU is fast at calculating these kind of things. The downside is, that there's usually just some mathematics involved in what the GPU gets to do. 

The thing you'd have to remember here, is that the `Camera`, is doing some tricky mathematics to create the 'illusion' of *having a camera on top of (or in front of) the world*. So changing values for the `Camera`, will change the appearance of the objects rendered. 

## Usage
### Moving to a location
There are several functions available for the `Camera`:
* `engi.Cam.MoveToX(some_x_coordinate)`,
* `engi.Cam.MoveToY(some_y_coordinate)`.

If we wanted to zoom in on the `awesomeSpace` we just created in the example above, for the X-coordinate, we would have to do this:

```go
object_location := 25
object_width := 90

engi.Cam.MoveToX(object_location + object_width / 2)
```
We want to move the camera to the location of the object first (`25`), and then add half (divide `2)` of the width (`90`) (so we're halfway the object) to get where we want. 

For the Y-coordinate, we could do the same:

```go
engi.Cam.MoveToY(35 + 100 / 2)
```

### Moving just a bit
What if we don't know exactly where we want to go, but know only what direction we want to take? We could use these functions for that:
* `engi.Cam.MoveX(some_delta_x_value)`,
* `engi.Cam.MoveY(some_delta_y_value)`.

Let's say our `Camera` is positioned at `(50, 100)`. Now we call these functions:
```go
engi.Cam.MoveX(4)
engi.Cam.MoveY(-6)
```
Now the `Camera` is positioned at `(54, 94)`, because we moved `4` units to the right, and `6` units up. 

### Zooming
We can also manipulate the Z-axis:
* `engi.Cam.ZoomTo(zome_z_value)`,
* `engi.Cam.Zoom(zome_z_delta_value)`.