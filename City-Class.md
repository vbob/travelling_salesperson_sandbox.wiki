# City Class
To get an instance ``city1`` of ``City`` you should:

```JavaScript
    import { City } from './city.js'

    let city1 = new City({id: 1, x: 123, y: 456});
```

***

### Properties
#### city.id  : _Number_
The ID of the city.

#### city.x : _Number_
The position of the city in the x axis.

#### city.y : _Number_
The position of the city in the y axis.

***

### Methods
#### city.calculateDistanceTo(otherCity : _City_) : _Number_
Returns the straight distance from ``city`` to ``otherCity``.

#### city.equals(otherCity: _City_) : _Bool_
Verify if two cities are the same. Unfortunaly, this method doesn't override the ``==`` operator.