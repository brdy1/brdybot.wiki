# Overview
# Pokemon Data Structure
## !coverage
### Description
The !coverage command takes any number of types as parameters, meant to represent move types for a Pokemon or party of Pokemon. The model uses the types as a series of attacking types in the **typematchup** table. The query fetches all the Pokemon that are available in the current game from the **pokemongameavailability** table, their types in the current game via the **pokemontype** table, and multiplies the type effectiveness values from **typematchup** to come up with a maximum type effectiveness value for each species. The maximum type effectiveness values are then counted, placed into a dictionary, and then placed into a string. There is then a separate query that uses a table from the maximum type effectiveness query to fetch the most challenging Pokemon for the player and orders them by BST. I set the limit to 12 Pokemon names in the return string because any more and Twitch could start refusing the message.
### Model Snippet
![[Pokemon Coverage data model](https://github.com/brdy1/brdybot/blob/main/screens/PokemonCoverage.png)](https://github.com/brdy1/brdybot/blob/main/screens/PokemonCoverage.png)
## !mon
### Description
The !mon command uses a Levenshtein distance formula and searches for approximate matches in the **pokemonname** column in the **pokemon** table and the **pokemonnickname** in the **pokemonnickname** table to fetch a unique record that most closely matches the name. The **pokemonnickname** table is used to help diversify the names by which a pokemon can be searched and retrieved. For example, the user can fetch the pokemon record with the name "Nidoran (Female)" by the parameters' levenshtein proximity to that string as well as to "Nidoran-F" - and many other pokemon names are assisted in this way through this table. After it finds a match, the bot then gathers the data for its output from other tables by using that pokemon's unique identifier: it grabs move levels, leveling rate, evolution information, and so on.
### Model Snippet
![[Pokemon BST data model](https://github.com/brdy1/brdybot/blob/main/screens/PokemonBST.png)](https://github.com/brdy1/brdybot/blob/main/screens/PokemonBST.png)
# Bot Data Structure