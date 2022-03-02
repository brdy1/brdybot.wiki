# Overview
# Pokémon Data Structure
## !coverage
### Description
The !coverage command takes any number of types as parameters, meant to represent move types for a Pokémon or party of Pokémon. The model uses the types as a series of attacking types in the **typematchup** table. The query fetches all the Pokémon that are available in the current game from the **pokemongameavailability** table, their types in the current game via the **pokemontype** table, and multiplies the type effectiveness values from **typematchup** to come up with a maximum type effectiveness value for each species. The maximum type effectiveness values are then counted, placed into a dictionary, and then placed into a string. There is then a separate query that uses a table from the maximum type effectiveness query to fetch the most challenging Pokémon for the player and orders them by BST. I set the limit to 12 Pokémon names in the return string because any more and Twitch could start refusing the message.
### Model Snippet
![[Pokémon Coverage data model](https://github.com/brdy1/brdybot/blob/main/screens/PokemonCoverage.png)](https://github.com/brdy1/brdybot/blob/main/screens/PokemonCoverage.png)
## !bst
### Description
The !bst command uses a Levenshtein distance formula and searches for approximate matches in the **pokemonname** column in the **pokemon** table and the **pokemonnickname** in the **pokemonnickname** table to fetch a unique record that most closely matches the name. The **pokemonnickname** table is used to help diversify the names by which a Pokémon can be searched and retrieved. For example, the user can fetch the Pokémon record with the name "Nidoran (Female)" by the parameters' Levenshtein proximity to that string as well as to "Nidoran-F" - and many other Pokémon names are assisted in this way through this table. After it finds a match, the bot then gathers the stats for that Pokémon for the current generation. The bot sums the stats to form the Pokémon's BST.
### Model Snippet
![[Pokémon BST data model](https://github.com/brdy1/brdybot/blob/main/screens/PokemonBST.png)](https://github.com/brdy1/brdybot/blob/main/screens/PokemonBST.png)
# Bot Data Structure