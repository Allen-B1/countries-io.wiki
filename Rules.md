The *world* consists of a grid of tiles. Countries control portions of the world (territory). Your goal is to ensure that your country is the only country that controls any territory.

There are two types of people in the world: *soldiers* and *scientists*. Only one type of person can be on a tile at a time (i.e. scientists and soldiers can't be on the same tile). Soldiers are the primary fighting force. Scientists can be used to unlock technologies like teleportation, missiles, and walls. The number on a tile = number of people on that tile. white = soldiers, dark shade of your color = scientists.

`[WASD]`: Move around your soldiers.

To conquer, move soldiers from one of your tiles to one of your opponent's tiles. If you have more soldiers than they do on that tile, you get the tile.

`[Space]` + `[WASD]`: Split your army

## Types of Tiles
There are 3 types of owned tiles:
 1. Urban tiles - cities & capitals
 2. Suburbs - area around cities & capitals. If you conquer a city or capital, you also conquer its suburbs.
 3. Rural - everything else

### Special Tiles / Abilities
| Tile/Ability | Key             | Costs (soldiers)...       | Requires (scientists)... | Notes                                                                                                                  |
|--------------|-----------------|---------------------------|--------------------------|------------------------------------------------------------------------------------------------------------------------|
| Capitals     | N/A<sup>1</sup> | N/A                       | N/A                      |                                                                                                                        |
| Cities       | `[1]`           | 30                        | 0                        | Must be at least 5 tiles away from other cities.                                                                       |
| Schools      | `[2]`           | 15                        | 0                        | Max 3 schools. Must be located in the suburbs.                                                                         |
| Collection   | `[3]`           | 0                         | 50                       | Collects all reachable soldiers in a 5x5 square. Not a tile.                                                           |
| Walls        | `[4]`           | 0                         | 200                      | Immovable. Strength of the wall ≈ turn #                                                                                  |
| Launchers    | `[5]`           | 500                       | 500                      | Allows you to send missiles that kill x/4 where x is the # of soldiers used to launch people in every tile in a 3x3 square<sup>2</sup>. Must be located in suburbs. |
| Portals      | `[6]`           | 500                       | 1000                     | Allows you to send soldiers to another portal<sup>2</sup>. Must be located in suburbs.                                 |

<sup>1</sup>The capital you start off with is the only one you'll have.  
<sup>2</sup>To launch a missile or send soldiers through a portal, click on the original launcher/portal, hold down `[Shift]`, and click on the destination tile.

### People Generation
| Tile       | Trains...              |
|------------|------------------------|
| Capital    | +1 soldier / 1 turn    |
| City       | +1 soldier / 2 turns   |
| School     | +1 scientist / 2 turns |
| Suburb     | +1 soldier / 20 turns  |
| Rural Tile | +1 soldier / 50 turns  |

## Losing your capital
When you lose your capital:

1. Cities and schools don't train any new people
2. You lose the ability to create new cities, schools, launchers, and portals

When you lose your capital, you're basically dead, so you might want to surrender by pressing `[Esc]`