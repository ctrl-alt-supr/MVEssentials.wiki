<h1 align="center"><strong>MVEssentials</strong> Documentation for Developers</h1>
<h2 align="center">PBPokemon Class</h2>

Defines a pokemon and contains all information relative to it (current stats, happiness, moves...) 

### Instance methods

| Signature              | Returns               | Parameters         | Explanation         |
| ---------------------- | --------------------- | ------------------ | ------------------- |
| level()                | Number                | None               |   Returns the current level of the Pokemon. |
| setLevel(number)       | Undefined             | A positive integer |   Sets the level of the Pokemon.            |
| growthRate()           | Integer               | None               |   Returns the growth rate id of this pokemon's species as defined in the species.pbs.json file. Possible return values are: medium(0), erratic(1), fluctuating(2), parabolic(3), fast(4) and slow(5)  |
| isEgg()                | Boolean               | None               |   Returns true if the pokemon is an egg.    |
| getNature()            | Integer               | None               |   Returns the id of the pokemon's nature.   |
| getBaseStats()         | Array(Integer)        | None               |   Returns the list of base stats for this pokemon's species as defined in the species.pbs.json file. The order in which this stats are returned is as follows: hp, attack, defense, speed, spatk and spdef.   |

