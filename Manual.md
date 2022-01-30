## Features

This mod lets zombies become stronger or weaker over time. The settings in "Zombie Lore" are used as a baseline, and evolution takes hold from there.

* Keep in mind that any attributes set to "Random" in Zombie Lore are unaffected by evolution.
* Transmission is unaffected by evolution if it's set to "Everyone's Infected", and it cannot become "Everyone's Infected" as a result of evolution.

## Sandbox Settings

Since the settings for this mod can be complex, here's a comprehensive overview of what they do.

### General Settings

| Setting | Description |
| :--: | -- |
| *Evolution* | With this setting turned off, the mod will be inactive in this game. |
| *Evolution Delay* | Evolution is paused at the initial value until this many days have passed. <br> For any value below `0`, it's the same as a positive *Starting Progression* number. |
| *Starting Progression* | Evolution has already been going for this many days when you start the game. <br> For values below `0`, zombies will start less evolved, but evolution will not pause. |

### Evolution Function

| Function | Setting | Description |
| :--: | -- | -- |
| | *Evolution Function* | Select how evolution progresses. For more information, see [Evolution Functions][1]. |
| Linear | | Evolution progresses over time at a constant rate. Unless you changed the *Starting Progression*, evolution will start at `0%`. This evolution function never reaches a limit, so if you're using the default Deviation settings, all zombies will eventually reach their most evolved form. |
| | *Evolution Pace* | It takes this many days for evolution to climb to `100%`. For a negative number evolution decreases instead, so for a value of `-30`, evolution will take `30` days to go to `-100%`. |
| Asymptotic | | Evolution slows down over time as it approaches a limit. |
| | *Evolution Half-Life* | It takes this many days for evolution to climb to `50%`.<br>Since the evolution slows down over time, it takes just as many days for evolution to go from `0%` to `50%` as it does to go from `50%` to `75%`, and so forth. |
| | *Evolution Base* | This is the starting value for evolution. This not a percentage, so a value of `1` means evolution starts at `100%`. |
| | *Evolution Limit* | This is how far evolution can deviate from the base value. Evolution will slowly climb or drop to the base + this number. So for evolution to *decrease* towards a limit, enter a negative value here. |
| Cyclic | | Evolution repeats over a set period of time. |
| | *Evolution Cycle* | It takes this many days for evolution to repeat itself. The default here is double of the linear function, which means they both reach `100%` on day `30` with these settings, because the cyclic function needs another `30` days to drop back down. |
| | *Lower Bound* & *Upper Bound* | The evolution number will fluctuate between these values. Be mindful that setting the *Lower Bound* higher than the *Upper Bound* reverses the function, meaning evolution will peak right at the start, rather than halfway through the cycle. |

### Evolution Limits

| Setting | Description |
| :--: | -- |
| *Min* <attribute> | This attribute will always be above the value that has been set.<br>This does not influence the speed or progression of evolution in any way, it only ensures zombies are no weaker than this. |
| *Max* <attribute> | This attribute will always be above the value that has been set.<br>This does not influence the speed or progression of evolution in any way, it only ensures zombies are no weaker than this. |

### Evolution Factor

This setting will determine the comparative speed at which this attribute evolves. To calculate evolution for this attribute, it's multiplied by the provided number. For example, by setting it to `0.2`, this attribute will only feel the effects of evolution as if it was `20%` its real value.

### Evolution Deviation

This setting determines how much zombies are affected by evolution. Each zombie will be affected a different amount by evolution, but this setting lets you change the odds. Setting it higher makes strongly affected zombies more common, and setting it lower makes them less common. In general, half the zombies will be affected more than the provided value, and half of them will be affected less.

For example: 
* At `0%`, evolved zombies are non-existent.
* At `25%`, the game prefers to generate less evolved zombies, so strong ones will be comparatively rare (and will be rarer the stronger they are)
* At `50%`, there's a completely even distribution of how strongly zombies are affected.
* At `75%`, the game prefers to generate more evolved zombies, so weak ones will be comparatively rare (and will be rarer the weaker they are)
* At `100%`, all zombies are maximally affected by evolution.

[1]: https://github.com/Kayliii/ZedEvolution/wiki/Functions