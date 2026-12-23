# Meme Madness Player Draw

Unofficial, community-made player draw inspired by Cade Market's Meme Madness campaign. It is not built, operated, endorsed, or sponsored by Cade Market. All player results are randomly generated for entertainment only and are not real statistics or prize outcomes.

Live: https://meme-madness.netlify.app/

## Status

Live at the link above, root page fixed and returning 200. The original long filename also still works and carries the same page.

Proof: draw odds were checked by simulating 200,000 draws against the published weights, and share link encoding passed roundtrip tests with invalid and tampered links rejected. Contrast, focus and share URL issues found in audit were fixed in the same pass that added the root page, this README and the MIT licence.

Honest limits: the draw is entertainment only. Username does not change the result, redraws are unlimited so rarity can be farmed, and results are not seeded or verifiable. Never present a draw as proof and never attach prizes. A daily draw mode and a social preview image were proposed and are not built yet. HAIDEE phone check of one full draw is still the final visual verdict.

Enter an X username and the draw reveals an archetype, six stats, an overall rating, a special ability, and a rarity, then renders a downloadable player card you can share on X. The username only sets the handle, avatar initials, and avatar colour. It does not affect the result. Redraws are unlimited, so rarity can be farmed. Never attach prizes to a draw.

## Share result links

Copy Link and Share on X use a result link that encodes the exact card in the URL hash, for example `https://meme-madness.netlify.app/#r=1.username.packed.12345`. The packed part carries the archetype, rarity, ability, avatar colour, six stats, and overall rating. Opening the link shows that exact card first, with a Draw Yours button leading to a fresh draw. Decoding validates every field against the known archetypes, abilities, stat ranges, and overall average, so a tampered or invalid link falls back to the normal landing page. There is still no backend or storage: the card travels inside the link itself.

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
