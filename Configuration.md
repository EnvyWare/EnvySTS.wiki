Below you will find example config(s).

### Config

<details>
  <summary>Default config text with explanatory comments</summary>

```yaml
min-value: 200.0 # Min value for ALL pokemon
min-price-modifiers: # Price modifiers https://github.com/Daniel-Forge-Development/API/wiki/PokeSpec-Price-Modifier
    example:
        spec: shiny:1
        required-permission: ''
        min-price:
            type: '*'
            value: 2.0
blacklist-specs: # Specs for pokemon that are blacklisted
- pikachu shiny:1
per-level-booster: # Booster per level using the price modifier system
    type: +
    value: 100.0 # Set this to 0 for no change per level

```
</details>


<details>
  <summary>Default config text</summary>

```yaml
min-value: 200.0
min-price-modifiers:
    example:
        spec: shiny:1
        required-permission: ''
        min-price:
            type: '*'
            value: 2.0
blacklist-specs:
- pikachu shiny:1
per-level-booster:
    type: +
    value: 100.0
```
</details>