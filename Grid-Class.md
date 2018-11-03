# Grid Class
To get an instance ``grid`` of ``Grid`` you should:

```JavaScript
    import { Grid } from './grid'

    let grid = new Grid({container: '#city_map_container'});
```

***

### Properties
#### grid.container: _String_
The HTML container of the grid.

#### grid.citiesArray : _Array<City>_
Array containing the cities to be drawn.

#### grid.cityRadius : _Number_
Radius (in pixels) of each city in the grid.

#### grid.width: _Number_
Width (in pixels) of the grid.

#### grid.height: _Number_
Height (in pixels) of the grid.


***

### Methods

#### grid.drag(): _Void_
```City.on('drag')``` behavior.

#### grid.drawContainer() : _Void_
Delete and redraw the container.

#### grid.drawCities() : _Void_
Delete and redraw all cities stored on ```grid.citiesArray```.

#### grid.draw(): _Void_
Calls ```grid.drawContainer()``` and ```grid.drawCities()```.

#### grid.addCity(city: City): _Void_
Push ```city``` to ```grid.citiesArray``` and redraw all cities.

#### grid.removeCity(city: City): _Void_
Remove ```city``` from ```grid.citiesArray```, if exists, and redraw all cities.

#### grid.dragStarted(d: City): _Void_
Trigger  ```city``` drag behavior.

#### grid.dragged(d: City): _Void_
Updates ```city``` according to drag.

#### grid.dragEnded(d: City): _Void_
Ends ```city``` drag behavior.

#### grid.drawDistances(d: City): _Void_
Show the distance from ```d``` to all other cities.

#### grid.drawConnection(c1: City, c2: City): _Void_
Draw a dashed line between ```c1``` and ```c2```.

#### grid.showDistance(d: City): _Void_ 
Show the distance in ```d``` according to calculated in drawDistances.