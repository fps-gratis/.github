<p align="center">
  <a href="https://fps.gratis/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="fps-gratis-dark.png">
    <img src="fps-gratis-light.png" alt="fps.gratis" width="280">
  </picture></a>
</p>

<p align="center"><b>Build a map and play it a moment later.</b><br>
Modern tools for Quake-style maps and the open-source games that run them, in one browser tab.<br>
Nothing to install, no account.</p>

<p align="center">
  <a href="#make-a-map">Make a map</a> ·
  <a href="#say-it-play-it">Say it, play it</a> ·
  <a href="#write-a-track">Write a track</a> ·
  <a href="#play">Play</a> ·
  <a href="#mods-and-maps">Mods and maps</a> ·
  <a href="#the-pack-archive">Pack archive</a> ·
  <a href="#learn">Learn</a> ·
  <a href="#the-source">Source</a>
</p>

<table>
  <tr>
    <td width="50%"><a href="https://tools.fps.gratis/netradiantweb/"><img src="netradiantweb.jpg" alt="NetRadiantWeb, a map editor in the browser"></a></td>
    <td width="50%"><a href="https://tools.fps.gratis/mcp/"><img src="mcp.jpg" alt="A race track made from one sentence, checked and ready to play"></a></td>
  </tr>
  <tr>
    <td><i>NetRadiantWeb: build a map, compile it and play it</i></td>
    <td><i>One sentence to an AI assistant, a checked track to play</i></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://strafegame.fps.gratis/"><img src="strafegame.jpg" alt="A timed strafe track in StrafeGame"></a></td>
    <td width="50%"><a href="https://xonotic.fps.gratis/"><img src="xonotic.jpg" alt="Xonotic's Solarium played in the browser"></a></td>
  </tr>
  <tr>
    <td><i>StrafeGame: a track written as text, run and timed</i></td>
    <td><i>Xonotic, whole, in a browser tab</i></td>
  </tr>
</table>

## Make a map

A full map workshop on the web, with the games one click away.

| | |
|---|---|
| [NetRadiantWeb](https://tools.fps.gratis/netradiantweb/) | NetRadiant's layout, menus and keys, with the q3map2 compiler as WebAssembly behind it |
| [Model workshop](https://tools.fps.gratis/netradiantweb/models.html) | Reshape, paint, pose and animate the game's models, or start a new one |
| [Materials](https://tools.fps.gratis/netradiantweb/#materials) | See what a texture does in the game, line by line, and change a copy with sliders |
| [Code workshop](https://xonotic.fps.gratis/qc/) | Write Xonotic's game code and try it in the game at once, from a weapon to a whole game |

## Say it, play it

Tell Claude, or another AI assistant, what to race on or fight in. The
[mapping MCP server](https://tools.fps.gratis/mcp/) writes the map, checks it and hands back a link to play.
It reads the same reference as the guides: every entity, texture and measured size.

## Write a track

[StrafeSpec](https://strafespec.fps.gratis/) is a language for race tracks, a piece a line. `gap auto` sizes each
gap for the speed a runner has when reaching it, so a written track can be beaten.

```
flat 512
gap auto
slope 768 drop 256
gap auto
flat 512
```

StrafeMapper turns the text into a map with one press. The same map runs in Xonotic, StrafeGame and oDFe.

## Play

| | |
|---|---|
| [StrafeGame](https://strafegame.fps.gratis/) | An engine in pure JavaScript, in the Quake line: reads Quake maps, runs timed tracks with Xonotic's or defrag's movement |
| [Xonotic](https://xonotic.fps.gratis/) | The free arena shooter in a tab: bots, public servers, demos, gamepad and touch, 15,000+ community packs from the map list |
| [oDFe](https://odfe.fps.gratis/) | The defrag community's Quake 3 engine with OpenArena's data, at 125 frames a second |
| [Games shelf](https://xonotic.fps.gratis/games/) | Games on the engine alone, no Xonotic inside: Pinball, Cloudline |

## Mods and maps

[Xonbox](https://xonotic.fps.gratis/xonbox/) holds the mods and maps made here, each with its guide, plan and
versions, and each playable in the browser.

- [Isla Volta](https://xonotic.fps.gratis/gtx/): an island at night to walk, drive and take jobs on
- [Lunarium](https://xonotic.fps.gratis/lunarium/): a deathmatch map, a gothic cathedral under a full moon
- [Downtown 1900](https://xonotic.fps.gratis/downtown-1900/): a duel map in an American city square, at real sizes
- [Twisted Xonotic](https://xonotic.fps.gratis/twisted-xonotic/): car combat, seven drivers
- [Games for your server](https://xonotic.fps.gratis/xonbox/server/): every mod as a pack for a Xonotic server

## The pack archive

[dl.xonotic.fps.gratis](https://dl.xonotic.fps.gratis/index.html) keeps every community map, mod and compat pack
collected for Xonotic and Nexuiz, the oldest from 2009: 16,064 files, 74.8 GB. Game servers send players there for
the packs they lack. The list is also [JSON](https://dl.xonotic.fps.gratis/index.json).

## Learn

[Guides](https://tools.fps.gratis/guides/) with every example ready to open and play:
[mapping](https://tools.fps.gratis/guides/a-room-to-stand-in.html), from an empty grid to a released map;
[modding](https://tools.fps.gratis/guides/a-rule-changed.html), from one changed rule to a game type;
[map design](https://tools.fps.gratis/guides/flow.html), why a map plays well.

## The source

The code is being opened repository by repository: the engine ports and the libraries first (DarkPlaces, q3map2 and
oDFe for the web, mapgeo, StrafeSpec), then the products. Each comes with its licence, its tests and a way to report a
security problem privately. [Sources and licences](https://dl.xonotic.fps.gratis/source/index.html) of everything
served are on the download host now.

Xonotic, DarkPlaces, oDFe, q3map2 and OpenArena are the work of their own communities; fps.gratis brings them to the
browser and builds new things beside them.
