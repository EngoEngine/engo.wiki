# What is Animation?

Consider the following image:
![](http://www.angryanimator.com/tut/pic/002_walkcycle/wlk01.gif)

Here we can see a number of frames, when we move those frames in one place at a certain speed we animate the character.

Engi game engine supports raster graphics animation.

# Spritesheets
It is quite common in computer animation to see so called "Spritesheets". A spritesheet is an image that consists of one or many frames that become part of one or multiple animations.

Spritesheet can be divided into two categories:
- symmetrical spritesheets
- unsymmetrical spritesheets

Engi supports both symmetrical spritesheets and unsymmetrical ones but handling of them in the code is slightly different.

# How to animate from a symmetrical spritesheet?

First, we need to create a spritesheet. Let's load a texture. In Preload() method we can add:

```
func (game *GameWorld) Preload() {
  engi.Files.Add("assets/hero.png")
}
```

then... in setup method:
```
func (game *GameWorld) Setup() {
  spriteSheet := engi.NewSpritesheetFromFile("hero.png", 150, 150)

  game.AddSystem(&engi.RenderSystem{})
  game.AddSystem(&engi.AnimationSystem{})

  game.AddEntity(game.CreateEntity(&engi.Point{0, 0}, spriteSheet, game.RUN_ACTION))
}

```
