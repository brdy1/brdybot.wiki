# Overview
# Pokemon Data Structure
## !coverage
### Description
The !coverage command takes any number of types as parameters, meant to represent move types for a Pokemon or party of Pokemon. The model uses the types as a series of attacking types in the **typematchup** table. The query fetches all the Pokemon that are available in the current game from the **pokemongameavailability** table, their types in the current game via the **pokemontype** table, and multiplies the type effectiveness values from **typematchup** to come up with a maximum type effectiveness value for each species. The maximum type effectiveness values are then counted, placed into a dictionary, and then placed into a string. There is then a separate query that uses a table from the maximum type effectiveness query to fetch the most challenging Pokemon for the player and orders them by BST. I set the limit to 12 Pokemon names in the return string because any more and Twitch could start refusing the message.
### Model Snippet
![[Pokemon Coverage data model](https://github.com/brdy1/brdybot/blob/main/screens/PokemonCoverage.png)](https://github.com/brdy1/brdybot/blob/main/screens/PokemonCoverage.png)
# Bot Data Structure