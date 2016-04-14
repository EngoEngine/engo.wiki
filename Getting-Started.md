# Getting Started

```go
package main
   
import (
        "image/color"

	"engo.io/ecs"
	"engo.io/engo"
)

type Game struct {}
func (*Game) Preload()      {}
func (*Game) Show()         {}
func (*Game) Hide()         {}
func (*Game) Exit()         {}
func (*Game) Type() string  { return "MyTestGame" }

func (game *Game) Setup(w *ecs.World) {
	// This is where you define certain settings for your game, i.e.:
    engo.SetBackground(color.White)
	 
	// You should also add different Systems to the World, i.e. the RenderSystem:
	w.AddSystem(&engo.RenderSystem{})
    
    // You should add Entities that require those Systems, in order for the Systems to work
    e := ecs.NewEntity([]string{"RenderSystem"})
    
    // Entities consist of a number of Components, which can be read by Systems
    e.AddComponent(&engo.SpaceComponent{engo.Point{10, 20}, 30, 40})
    e.AddComponent(&engo.RenderComponent{})
    
    // Finally add the Entity to the World. There's no need to add them to the System separately. 
    w.AddEntity(e)
}

func main() {
	opts := engo.RunOptions{
		Title:  "Hello World Demo",
		Width:  800,
		Height: 600,
	}
	engo.Run(opts, &Game{})
}

```
If you were to run this code, a white 800x800 window would appear on your screen.


*TODO* Write about entities

*TODO* Write about components

*TODO* Write about systems

*TODO* Write about different run options

