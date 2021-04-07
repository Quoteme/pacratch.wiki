# What is a Deck?

A deck is a [collection of cards](https://en.wikipedia.org/wiki/Playing_card). In Pacratch a deck is esentially the same. There are a number of [default decks](#default-decks) which can be chosen at the start of each game. These can be used as a basis for further customization.

# Default Decks

Default decks are stored in `res/decks` as json files.

template_deck.json
```
{
	"name": "template deck",
	"description": "A deck that only serves as an inspiration for future decks",
	"pacratcher": [
		"./res/pacratcher/oni_warrior.json",
		"./res/pacratcher/oni_warrior.json",
		"./res/pacratcher/oni_warrior.json",
		"./res/pacratcher/zitrusmann.json",
		... <-- here are a bunch more linked cards
		"./res/pacratcher/fdrosch.json",
	]
}
```