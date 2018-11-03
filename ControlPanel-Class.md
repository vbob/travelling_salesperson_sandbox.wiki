# ControlPanel Class
To get an instance ``cpanel`` of ``ControlPanel`` you should:

```JavaScript
    import { ControlPanel } from './control_panel'

    let selectors = {
        algorithmSelector: '#algorithms',
        backwardButtonSelector: '#btn_backward',
        forwardButtonSelector: '#btn_forward',
        heuristicsContainerSelector: '#heuristic_options',
        heuristicsSelector: '#heuristics',
        pauseButtonSelector: '#btn_pause',
        playButtonSelector: '#btn_start',
        saveButtonSelector: '#btn_save',
        stopButtonSelector: '#btn_stop',
        citiesQttySelector: '#num_cities'
    }

    let controlPanel = new ControlPanel(selectors)
```

***

### Properties
#### cpanel.algorithmManager: _AlgorithmManager_
Manager of the algorithm execution.

#### cpanel.heuristicsManager: _HeuristicsManager_
Manager of the heuristics.

#### cpanel.algorithmSelector: _HTMLSelector_
Algorithm select menu DOM selector.

#### cpanel.citiesQttySelector: _HTMLSelector_
Cities Quantity input DOM selector.

#### cpanel.heuristicsContainerSelector: _HTMLSelector_
Heuristics menu container DOM selector.

#### cpanel.heuristicsSelector: _HTMLSelector_
Heuristics select menu DOM selector.

#### cpanel.playButtonSelector: _HTMLSelector_
Play button DOM selector.

#### cpanel.playButtonSelector: _HTMLSelector_
Play button DOM selector.

#### cpanel.pauseButtonSelector: _HTMLSelector_
Pause button DOM selector.

#### cpanel.stopButtonSelector: _HTMLSelector_
Stop button DOM selector.

#### cpanel.forwardButtonSelector: _HTMLSelector_
Forward button DOM selector.

#### cpanel.backwardButtonSelector: _HTMLSelector_
Backward button DOM selector.

#### cpanel.saveButtonSelector: _HTMLSelector_
Save button DOM selector.

***

### Methods

#### cpanel.defineSelectors(selectors): _Void_
Define the selectors received on ```constructor```.

#### cpanel.importAlgorithms(): _Void_ 
Import the algorithms presented by ```cpanel.algorithmManager.algorithmList```

#### cpanel.importHeuristics(): _Void_
Import the heuristics presented by ```cpanel.heuristicsManager.heuristicsList```

#### cpanel.startListeners(): _Void_
Start listeners to monitor user interaction.

#### cpanel.save(): _Void_ 
Save current state. (Not implemented yet)

#### cpanel.changeAlgorithm(): _Void_
Triggers a algorithm change.

#### cpanel.hideHeuristicsMenu(): _Void_
Hides the heuristics menu.

#### cpanel.showHeuristicsMenu(): _Void_
Shows the heuristics menu.

#### cpanel.createCities(): _Void_
Create the cities when the page loads.

#### cpanel.updateCitiesMap(): _Void_
Draws or Delete cities according to cities quantity input.
