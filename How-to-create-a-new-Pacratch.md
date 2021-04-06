# Drawing

Just send me an image of your creation.
It can either be digital art or a scan you made with your phone :)

You can send me whatever idea for a card you would like to see in game, but if it deviates from a simple status effect or monster card, please elaborate on what it does more explicitly! Thank you!

# Making a complete card

This is optional, if you want to create a complete card. If you are more interested in drawing, look above :)

### Warnings

Due to heavy development one can only create monster cards so far (no status effect cards/trap cards/...)
I will also add more options for color and background images and so on!

1. Draw your monster and save it as a PNG file ([example](https://raw.githubusercontent.com/Quoteme/pacratch/master/res/pacratcher/fdrosch.png))
2. Fill in the template config file below and send it to me. To set one property to it's default value, just remove the line from your config. There is a [online preview generator for your card](https://quoteme.github.io/pacratch/cardcreator.html).

Template config file:
```
{
	"name": "Fdrosch", <-- Name of Card,
	"description": "A sinister being, usually found in the depths of the Guacacaca-forests where unfortunate travelers experience it's strong stench.", <-- The description under it,
	"img": "./res/pacratcher/fdrosch.png", <-- URL to where yor image is stored. If you upload it somewhere else, paste the url here,
	"width": 251.75, <-- ingame width of your pacratch (i can fill this in for you),
	"height": 169.5, <-- ingame height of your pacratch (i can fill this in for you),
	"health": 80, <-- maximum health of your pacratch
	"summoningCost" : 5, <-- number of energy required to summon the card / place it from your hand into the arena
	"turnCost" : 1, <-- number of energy required to keep the card alive each turn. If the energy is not supplied, health will be lost each round
	"attacks": [
		{ 
			"name": "Fdroschkick", <-- Name of your attack
			"description": "Kick the opponent with some sexy swole hind-legs",
			"nrg": 3, <-- How many energy-points this attack will use
			"dmg": 30, <-- damage inflicted on your opponent
			"accuracy": 0.6 <-- 0.0=attack hits 0% of the time, 1.0=attack hits 100% of the time
		},
		{
			"name": "Schlecken",
			"description": "Catch the opponent with your long tongue",
			"nrg": 2,
			"dmg": 10,
			"accuracy": 1.0
		} <-- You can add as many attacks as you like. But so far, only 2 fit on one card :(
	],
	"accuracy": 0.9, <-- your pacratch is like a: 0.0=blind fish, 1.0=hawk
	"speed": 10, <-- your pacratch is like a: 0.0=slow like a snail, 1.0=fast like a cheeta
	"card": {
		"borderColor": "#D4AF37", <-- Color of the border of the card
		"background": "#232323", <-- Backgroundcolor of the card
		"icons": {
			"speed": "./res/icons/Schuh.png", <-- Icon for Speed-stats
			"dmg": "./res/icons/Schwert.png", <-- Icon for Damage-stats
			"accuracy": "./res/icons/Ziel.png"<-- Icon for Accuracy-stats
		}
	}
}
```

this config file would generate the following pacratch-card (remember to delete everything in a line after a "<--":

![example Fdrosch card](https://i.imgur.com/j3ULpkc.png)

# Contacting me

Here are a few options:

- send me an E-Mail at: [lucahappel99@gmx.de](mailto:lucahappel99@gmx.de)
- contact me on whatsapp
- open an issue on github and link to your image and json file