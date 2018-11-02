# SNode Class
To get an instance ``snode`` of ``SNode`` you should:

```JavaScript
    import { SNode } from './snode'

    let city = new City({id: 1, x: 1580, y:300})
    let snode = new SNode(city, undefined, 0, undefined);
```

***

### Properties
#### snode.state: _City_
The state of the node.

#### snode.parent : _SNode_
Parent of the node.

#### snode.pathCost : _Number_
Cost of the node.

#### snode.heuristics : _Number_
The heuristic value of the node. 

***

### Methods

#### snode.createChildNode(state: City, cost: Number): _SNode_
Returns a child of the current node, with a state ```state``` and a cost ```snode.pathCost + cost```.