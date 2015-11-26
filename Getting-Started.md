# Getting Started

```go
package main
   
import (
	"github.com/paked/engi"
)

type Game struct {
	
}

func (game *Game) Setup(w *engi.World) {
	// This is where you define certain settings for your game, i.e.:
    engi.SetBg(0xffffff)
	 
	// You should also add different Systems to the World, i.e. the RenderSystem:
	w.AddSystem(&engi.RenderSystem{})
    
    // You should add Entities that require those Systems, in order for the Systems to work
    e := engi.NewEntity([]string{"RenderSystem"})
    
    // Entities consist of a number of Components, which can be read by Systems
    e.AddComponent(&engi.SpaceComponent{engi.Point{10, 20}, 30, 40})
    e.AddComponent(&engi.RenderComponent{})
    
    // Finally add the Entity to the World. There's no need to add them to the System separately. 
    w.AddEntity(e)
}

func main() {
	engi.Open("Title", 800, 800, false, &Game{})
}

```

First we start off by declaring that it is a runnable file, then import the engi library. Inside the ```main()``` function we finish off by opening the window, the four parameters that are passed in are ```Window Title```, ```Window Width```, ```Window Height```, ```Fullscreen Mode (as a bool)``` and finally an instance of ```Game```.

If you were to run this code, a white 800x800 window would appear on your screen.


*TODO* Write about entities

*TODO* Write about components

*TODO* Write about systems



