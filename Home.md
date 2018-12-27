### Main project goals/direction
* Improve readability of the graph
  * Clearer relationships
  * Better ways to filter
* More filtering, views, and insights
  * Buff/nerf view
  * Synergies
* Smoother animation even on lower end devices
* Easy to update for new seasons
  * Improved AWS infrastructure
  * Unit tests + linting (included in pipeline too)
  * Remove tech debt

### Adding a new operator
1. Add the latest operator .svgs from https://marcopixel.eu/r6-operatoricons/ to r6-operator-counters/docs/img/svg/
2. Add the operator name and image location to r6-operator-counters/docs/index.html

```
images: {
    'Alibi': 'img/svg/alibi.svg',
    'New Op': 'img/svg/newop.svg',
    ...
    'Zofia': 'img/svg/zofia.svg'
},
```
3. Define the operator node in r6-operator-counters/docs/json/r6OperatorCounters.json
```
{
    "id": "46",
    "labels": ["New Op"],
    "properties": {
        "side": "Attacker/Defender",
        "organization": "Organization",
        "operation": "Operation"
    }
}, 
```
4. Define who the operator counters and who counters the operator in r6-operator-counters/docs/json/r6OperatorCounters.json
```
{
    "id": "107",
    "type": "Hard/Soft/Minor Counter",
    "startNode": "46",
    "endNode": "10",
    "properties": {
        "Description": "Everything about New Op just completely counter's Clash's kit."
    }
},
```

***
### Useful links
* https://www.reddit.com/r/Rainbow6/wiki/assets
* https://github.com/eisman/neo4jd3
* https://rainbowsix.fandom.com/wiki/Category:Operators