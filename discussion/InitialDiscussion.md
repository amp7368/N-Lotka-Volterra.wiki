# Independence variance

vary_indepence.py

-   Simulates 10 models with different indepence_ratios.
-   Will take a somewhat long time to run as-is. decrease `species_count=200` in the random_simulation() method call to change how many species are in each of the 10 simulations
-   The produced figure has 10 graphs with the following independence ratios displayed in this orientation with 50% independence at the top right graph.

```
0%  independence | 50%  independence
10% independence | 60%  independence
20% independence | 70%  independence
30% independence | 80%  independence
40% independence | 100% independence
```

Survival rates at 100 species

```
| 30% survived | 60% survived |
| 49% survived | 61% survived |
| 57% survived | 64% survived |
| 56% survived | 62% survived |
| 74% survived | 49% survived |
```

# Discussion

With 0% standard deviation in growth and coeff I find that highly connected networks are more likely to die out. This is because there is random variation in the connections, and when everything is connected, there is no random variations and the extremely regular coefficeints are expressed in extremely periodic spikes of population. Increasing the randomness in growth and coeff makes the graph more stable by removing some periodicity. Discussion Example 1 & 2 demonstrate how some randomness introduces stability in most networks

I originally was thinking that highly connected networks somehow became dependent on the other species since these networks maintain most of their population, but when a few species die out, then everything collapses. However, now I believe that the 50% independence graphs only perform better because there's more random variation introduced into the model, which improves stability.

## Discussion Example 1

vary_independence.py

```
Parameters:
random_simulation(
    species_count=200,
    independence_ratio=0.0 through 1.0
    coeff_mean=0.2,
    growth_stddev=0.0,
    coeff_prey_stddev=0.0,
    coeff_predator_stddev=0.0
)
```

```
Surviving Populations:
| 0% survived | 66% survived |
| 4% survived | 66% survived |
| 4% survived | 60% survived |
| 32% survived | 57% survived |
| 65% survived | 55% survived |
```

![Discussion Example 1](./assets/Discussion_Example_1.png)

## Discussion Example 2

vary_independence.py

```
Parameters:
random_simulation(
    species_count=200,
    independence_ratio=0.0 through 1.0
    coeff_mean=0.2,
    growth_stddev=0.001,
    coeff_prey_stddev=0.5,
    coeff_predator_stddev=0.15
)
```

```
Surviving Populations:
| 48% survived | 30% survived |
| 50% survived | 42% survived |
| 46% survived | 13% survived |
| 47% survived |  2% survived |
| 52% survived |  6% survived |
```

![Discussion Example 1](./assets/Discussion_Example_1.png)
