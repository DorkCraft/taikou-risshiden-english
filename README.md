# Taikou Risshiden: English translation

An English patch for *Taikou Risshiden* (Super Famicom, 1993), Koei's life sim set in Japan's age of warring states. You play Kinoshita Tokichiro, a low-ranking retainer of Oda Nobunaga in 1560, and work your way up: carry out orders, make friends, trade, gamble, duel, lead armies, and in time run a castle of your own. History knows him as Toyotomi Hideyoshi.

**Version 0.12 beta, December 31, 2026.** A fan translation by DorkCraft Games.

![Title screen](screenshots/01-title.png) ![Character setup](screenshots/02-abilities.png) ![Map](screenshots/03-map.png) ![War council](screenshots/04-council.png)

![War camp](screenshots/05-war-camp.png) ![Siege](screenshots/06-siege.png) ![Tavern](screenshots/07-tavern.png) ![Ties between warlords](screenshots/08-warlords.png)

## This translation was made with AI

An AI, Anthropic's Claude, did both the translation and the ROM hacking. DorkCraft Games made the decisions and is play-testing it.

No fluent Japanese speaker has checked the text yet. If you read Japanese, your corrections are very welcome.

## What's translated

- The whole story script, about 3,300 lines
- Menus, messages, battles, duels, dice and card games
- 947 names of people, castles, towns and provinces, and all 300 items
- The title logo and the small picture signs on the main screen

Names are in Japanese order, family name first, such as Oda Nobunaga. The Koei and Rekoeition Game credit screens are unchanged.

## How to apply the patch

You need your own copy of the Japanese game. **No ROM is included, so please don't ask for one.**

1. Get a patcher that supports BPS, such as [Floating IPS](https://github.com/Alcaro/Flips).
2. Choose the `.bps` file from this page, then your Japanese ROM.
3. Open the new file in your emulator.

The patch only works on this exact file, with no header:

| | Japanese original | After patching |
| --- | --- | --- |
| Size | 1,572,864 bytes | 2,097,152 bytes |
| CRC32 | `A2A0F40F` | `8C106DDA` |
| SHA-1 | `d9e5333f3d19aec17d95301ed52c2400689b61a6` | `cac63dff917c3ff5713279b44278d8b7c175f924` |

**To update,** apply the new patch to the original Japanese ROM, not to an already patched one. In-game saves should carry over. Don't use emulator save states from another version, because names and text can come out wrong.

## Known issues

- Nobody has played it from start to finish yet. The later game is the least tested: running a castle, commanding large armies, and the endings.
- It has been tested in Snes9x only, not on a real console or a flash cart.
- Some officer, place and item names may use a different reading from the one you know.
- Long names are shortened on a few screens, such as Hatakeyama Y.

## Reporting a problem

Please open an issue with:

- the version number
- your emulator
- a screenshot
- what you did just before it happened

For a translation mistake, tell us where the text appears and what it should say.

## Legal

This is an unofficial fan project with no connection to the game's makers or publishers. *Taikou Risshiden* belongs to its owners. The patch is free and must not be sold, on its own or on a cartridge.
