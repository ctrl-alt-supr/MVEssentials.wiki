<h1 align="center"><strong>MVEssentials</strong> Documentation for Developers</h1>
<h2 align="center">PBExperience Class</h2>

An static class providing access to methods for experience and level calculations


### Static methods

<table>
    <tr>
        <th>Signature</th>
        <th>Returns</th>
        <th>Parameters</th>
        <th>Description</th>
    </tr> 
    <tr>
        <td>getExpInternal(level, growth)</td>
        <td>Number</td>
        <td><strong>level:</strong> An integer. The level of the pokemon.<br><strong>growth:</strong> An integer. The id of the growth type the pokemon has. Available options are: medium(0), erratic(1), fluctuating(2), parabolic(3), fast(4) and slow(5).</td>
        <td>Returns the experience needed by a pokemon with the given growth rate to reach the given level. This is intended to be used internally by other PBExperience methods as it does not take in account some settings (Consider using <em>getStartExperience(level, growth)</em> instead)</td>
    </tr>
    <tr>
        <td>maximunLevel()</td>
        <td>Number</td>
        <td>None</td>
        <td>Returns the maximun level a pokemon can reach as configured in PBSettings plugin parameters.</td>
    </tr>
    <tr>
        <td>getMaxExperience(growth)</td>
        <td>Number</td>
        <td><strong>growth:</strong> An integer. The id of the growth type the pokemon has. Available options are: medium(0), erratic(1), fluctuating(2), parabolic(3), fast(4) and slow(5).</td>
        <td>Returns the maximum experience possible for a pokemon with the given growth rate</td>
    </tr>
    <tr>
        <td>getStartExperience(level, growth)</td>
        <td>Number</td>
        <td><strong>level:</strong> An integer. The level of the pokemon.<br><strong>growth:</strong> An integer. The id of the growth type the pokemon has. Available options are: medium(0), erratic(1), fluctuating(2), parabolic(3), fast(4) and slow(5).</td>
        <td>Returns the experience needed by a pokemon with the given growth rate to reach the given level. This takes in account the maximunLevel setting.</td>
    </tr>
    <tr>
        <td>addExperience(currentExp, expGain, growth)</td>
        <td>Number</td>
        <td><strong>currentExp:</strong> An integer. The current experience of the pokemon.<br><strong>expGain:</strong> An integer. The amount of experience to increase currentExp by.<br><strong>growth:</strong> An integer. The id of the growth type the pokemon has. Available options are: medium(0), erratic(1), fluctuating(2), parabolic(3), fast(4) and slow(5).</td>
        <td>Returns currentExp with expGain added ensuring that the return value doesn't exceed the maximum experience for the given growth</td>
    </tr>
    <tr>
        <td>getLevelFromExp(exp, growth)</td>
        <td>Number</td>
        <td><strong>exp:</strong> An integer. The experience of the pokemon.<br><strong>growth:</strong> An integer. The id of the growth type the pokemon has. Available options are: medium(0), erratic(1), fluctuating(2), parabolic(3), fast(4) and slow(5).</td>
        <td>Returns the level a pokemon should have for the amount of experience and growth rate provided</td>
    </tr>
    
    
</table>

### Static properties

<table>
    <tr>
        <th>Property</th>
        <th>Type</th>
        <th>Description</th>
    </tr> 
    <tr>
        <td>table</td>
        <td>Array(Number)</td>
        <td>An array of integers that lists the experience thresholds for each level for each growth type. Only levels below 100 are listed here, above level 100 a formula is used. </td>
    </tr>
</table>




