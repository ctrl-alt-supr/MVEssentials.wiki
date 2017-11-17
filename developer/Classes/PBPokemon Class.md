<h1 align="center"><strong>MVEssentials</strong> Documentation for Developers</h1>
<h2 align="center">PBPokemon Class</h2>

Defines a pokemon and contains all information relative to it (current stats, happiness, moves...) 

### Methods

| Signature              | Returns               | Parameters         | Explanation         | Example         |
| ---------------------- | --------------------- | ------------------ | ------------------- | --------------- |
| level([number=null])   | Number                | A positive integer or nothing  |   Returns the current level of the Pokemon. If a parameter is provided, the level of the pokemon will be set to that value before returning | ```javascript
var pokeLevel=poke.level() //Sets pokeLevel's value to the level of the pokemon
poke.level(pokeLevel) //Sets the level of the pokemon to pokeLevel's value
```
