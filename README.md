# Meme Madness Player Draw

Unofficial, community-made player draw inspired by Cade Market's Meme Madness campaign. It is not built, operated, endorsed, or sponsored by Cade Market. All player results are randomly generated for entertainment only and are not real statistics or prize outcomes.

Live: https://meme-madness.netlify.app/

Enter an X username and the draw reveals an archetype, six stats, an overall rating, a special ability, and a rarity, then renders a downloadable player card you can share on X. The username only sets the handle, avatar initials, and avatar colour. It does not affect the result. Redraws are unlimited, so rarity can be farmed. Never attach prizes to a draw.

## Odds

Archetypes:

| Archetype | Chance |
| --- | --- |
| All-Star | 24% |
| Underdog | 24% |
| Smasher | 24% |
| Grinder | 20% |
| Overall Champ | 8% |

Ability rarities:

| Rarity | Chance | Abilities |
| --- | --- | --- |
| Common | 56% | 12 |
| Rare | 27% | 7 |
| Epic | 12% | 4 |
| Legendary | 5% | 4 |

27 abilities in total. Stats roll inside a range set by the archetype, and overall is the rounded average of the six stats.

## Run it

No build step and no backend. Open `index.html` in a browser, or serve the folder with any static host. Card download uses html2canvas from cdnjs with a Subresource Integrity hash, so an internet connection is needed for fonts and card export.

`meme-madness-player-draw.html` is kept as the original filename and carries the same page as `index.html`.

## Licence

MIT. See [LICENSE](LICENSE). The Meme Madness and Cade Market names belong to their owners; this project is a fan-made tribute.
