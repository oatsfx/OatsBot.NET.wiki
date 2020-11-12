**PowerUp** - There is a new trade routine called `PowerUp` (works on FlexTrade) and this routine allows users to make their Pokemon battle ready. They can also include EVs so they don't have to use vitamins like Iron. Thanks Rat!

Example Command: `$powerup EVs: 30 HP / 30 Atk / 30 Def / 30 SpA / 30 SpD / 30 Spe`

**LanTrade** - There is a new trade routine called `LanTrade` (which HAS to be the the bot type under the "Bots" tab, if the routine is working, it will show up as a blue square instead of the normal green) and this routine allows bot hosts to trade Pokémon that are not allowed to be traded over the internet. **NOTE:** Under the Legality section in the Operation tab, it is required to set `VerifyLegality` set to `false` so the bot does not reject illegal Pokémon since this is the whole point of this routine. More LAN play information located here: http://www.lan-play.com/install

Example Command: `$trade Zacian @ Cherish Ball`
(Almost everything can be traded using this, even MissingNo)

**LanRoll** - _This works under the LanTrade routine_ - Similar to `EggRoll`, but it generates any Pokémon species (that are in Pokémon Sword and Shield) with any moves, any ability, any IVs, any shininess, any mark, and any form variant (if applicable). The bot will send an egg containing whatever Pokémon the bot made them. If `DisplayPokeName` is set to `true` then it will display `Receiving: An Illegal Egg`.

Example Command: `$lanroll`

**Another Note about LAN** - Pokemon Sword and Shield likes to kick players off of LAN mode after a certain amount of time (idk why, but it's dumb). I am, hopefully, going to figure out how to get the bot to boot into LAN mode before every trade (it's the part where it has to press 3 buttons at the same time).