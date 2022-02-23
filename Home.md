# Overview
# Pokemon Data Structure
## !coverage
### Description
The !coverage command takes any number of types as parameters, meant to represent move types for a Pokemon or party of Pokemon. The model uses the types as a series of attacking types. The query fetches all the Pokemon that are available in the current game from the pokemongameavailability table, their types in the current game via the pokemontype table, and multiplies the type effectiveness values to come up with a maximum type effectiveness value for each species. The maximum type effectiveness values are then placed into a dictionary and put into a string.
### Model Snippet
![Pokemon Coverage data model](https://github.com/brdy1/brdybot/blob/main/screens/PokemonCoverage.png)
# Bot Data Structure