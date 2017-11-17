<h1 align="center"><strong>MVEssentials</strong> Documentation for Developers</h1>
<h2 align="center">PBPokemon Class</h2>

Defines a pokemon and contains all information relative to it (current stats, happiness, moves...) 


### Static methods

Mehods that can be directly called and not from a PBPokemon instance.

<table>
    <tr>
        <th>Signature</th>
        <th>Returns</th>
        <th>Parameters</th>
        <th>Description</th>
    </tr> 
    <tr>
        <td>factory.new(options)</td>
        <td>PBPokemon</td>
        <td>An options object as explained below</td>
        <td>Returns a new ready to use instance of PBPokemon.<br>
        Options should be an object that can have the following properties:<br><strong>specie:</strong> The id of the specie as defined in pokemon.pbs.json.<br><strong>level:</strong> The level of the pokemon.<br><strong>trainer:</strong> A PBTrainer instance. The trainer for the pokemon, if required.<br><strong>wit_moves:</strong> A boolean telling wether you want the new pokemon instance to have moves or not.</td>
    </tr>
</table>

### Instance methods

Mehods that can only be called from a PBPokemon instance.

<table>
    <tr>
        <th>Signature</th>
        <th>Returns</th>
        <th>Parameters</th>
        <th>Description</th>
    </tr> 
    <tr>
        <td>level()</td>
        <td>Number</td>
        <td>None</td>
        <td>Returns the current level of the Pokemon.</td>
    </tr>
    <tr>
        <td>setLevel(number)</td>
        <td>Undefined</td>
        <td>A positive integer. The level to set the pokemon to.</td>
        <td>Sets the level of the Pokemon. Updates experience according to the new level too.</td>
    </tr>
    <tr>
        <td>growthRate()</td>
        <td>Number</td>
        <td>None</td>
        <td>Returns the growth rate id of this pokemon's species as defined in the species.pbs.json file. Possible return values are: medium(0), erratic(1), fluctuating(2), parabolic(3), fast(4) and slow(5).</td>
    </tr>
    <tr>
        <td>isEgg()</td>
        <td>Boolean</td>
        <td>None</td>
        <td>Returns true if the pokemon is an egg, false if not.</td>
    </tr>
    <tr>
        <td>getNature()</td>
        <td>Integer</td>
        <td>None</td>
        <td>Returns the id of the pokemon's nature.</td>
    </tr>
    <tr>
        <td>getBaseStats()</td>
        <td>Array(Integer)</td>
        <td>None</td>
        <td>Returns the list of base stats for this pokemon's species as defined in the species.pbs.json file. The order in which this stats are returned is as follows: hp, attack, defense, speed, spatk and spdef.</td>
    </tr>
</table>



