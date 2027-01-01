<p align="center">
  <a href="https://fps.gratis/"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="fps-gratis-dark.png">
    <img src="fps-gratis-light.png" alt="fps.gratis" width="400">
  </picture></a>
</p>

<p align="center"><b>Write a track. Run it seconds later.</b><br>
Open-source shooters, their maps and the tools to make more, all in a browser tab.<br>
Nothing to install, no account.</p>

<p align="center">
  <a href="#play">Play</a> ·
  <a href="#maps-and-files">Maps and files</a> ·
  <a href="#mods-and-maps-made-here">Mods</a> ·
  <a href="#make">Make</a> ·
  <a href="#learn">Learn</a> ·
  <a href="#the-source">Source</a>
</p>

<table>
  <tr>
    <td width="50%"><a href="https://strafegame.fps.gratis/"><img src="strafegame.jpg" alt="A timed strafe track in StrafeGame"></a></td>
    <td width="50%"><a href="https://xonotic.fps.gratis/"><img src="xonotic.jpg" alt="Xonotic's Solarium played in the browser"></a></td>
  </tr>
  <tr>
    <td><i>StrafeGame: a track written as text, run and timed</i></td>
    <td><i>Xonotic, whole, in a browser tab</i></td>
  </tr>
  <tr>
    <td width="50%"><a href="https://fps.gratis/maps/"><img src="maps.jpg" alt="Find maps, with pictures of community maps"></a></td>
    <td width="50%"><a href="https://tools.fps.gratis/netradiantweb/"><img src="netradiantweb.jpg" alt="NetRadiantWeb, a map editor in the browser"></a></td>
  </tr>
  <tr>
    <td><i>Find maps: pick one, then the game to play it in</i></td>
    <td><i>NetRadiantWeb: build a map, compile it and play it</i></td>
  </tr>
</table>

## Play

| | |
|---|---|
| [StrafeGame](https://strafegame.fps.gratis/) | Our own engine, in plain JavaScript. It opens Quake 1, 2 and 3 maps and runs timed tracks with Xonotic's or defrag's movement |
| [Xonotic](https://xonotic.fps.gratis/) | The free arena shooter: bots, public servers and more than 15,000 community packs |
| [oDFe](https://odfe.fps.gratis/) | The defrag community's Quake 3 engine, experimental in a tab, at 125 frames a second |
| [Vortex Arena](https://vortex.fps.gratis/) | A new game grown from Xonotic, on the Godot engine. A test version, with bots and its public server |
| [StrafeBot](https://strafebot.fps.gratis/) | A bot that finds its own way through Xonotic's race maps. Watch its runs, then try to beat them |

## Maps and files

| | |
|---|---|
| [Find maps](https://fps.gratis/maps/) | Search the community's map packs and play one in the game you choose |
| [My files](https://fps.gratis/files/) | Your maps, configs and demos from every game, in profiles you can switch, export and import |
| [Pack archive](https://dl.xonotic.fps.gratis/index.html) | Over 16,000 community files for Xonotic and Nexuiz, the oldest from 2009. Game servers can send players here for packs they lack. Also as [JSON](https://dl.xonotic.fps.gratis/index.json) |

## Mods and maps made here

[Xonbox](https://xonotic.fps.gratis/xonbox/) has all of them, each playable in the browser. A few to start with:

- [Isla Volta](https://xonotic.fps.gratis/gtx/): an open island at night to walk, drive and take jobs on
- [Devastator League](https://xonotic.fps.gratis/devastator-league/): football with rocket cars
- [Lunarium](https://xonotic.fps.gratis/lunarium/): deathmatch in a cathedral under a full moon
- [New York City](https://xonotic.fps.gratis/new-york-city/): the five boroughs as one map
- [City Builder](https://xonotic.fps.gratis/city-builder/): build a city inside Xonotic, then walk its streets

Run a server? [Every mod comes as a pack](https://xonotic.fps.gratis/xonbox/server/) for it.

## Make

Tracks are written in [StrafeSpec](https://strafespec.fps.gratis/), one piece a line. `auto` sizes each gap for the
speed the runner has there.

```
flat 512
gap auto
slope 768 drop 256
gap auto
flat 512
```

| | |
|---|---|
| [StrafeMapper](https://tools.fps.gratis/netradiantweb/?simple) | Type a track, press once, run it |
| [NetRadiantWeb](https://tools.fps.gratis/netradiantweb/) | The full map editor, with NetRadiant's layout and keys and the q3map2 compiler behind it |
| [Say it, play it](https://tools.fps.gratis/mcp/) | Describe a map to Claude or another AI assistant and get a link to play it |
| [Model workshop](https://tools.fps.gratis/netradiantweb/models.html) | Reshape, paint, pose and animate the game's models |
| [Player models](https://tools.fps.gratis/netradiantweb/player.html) | Make a character and play as it in Xonotic |
| [Code workshop](https://xonotic.fps.gratis/qc/) | Change a rule of the game and play the result |

## Learn

[Guides](https://tools.fps.gratis/guides/) with every example ready to open and play:

- [Mapping](https://tools.fps.gratis/guides/a-room-to-stand-in.html): from one room to a finished map
- [Map design](https://tools.fps.gratis/guides/flow.html): why a map plays well
- [Modding](https://tools.fps.gratis/guides/a-rule-changed.html): from one changed rule to a game type of your own

The [Architecture Atlas](https://xonotic.fps.gratis/architecture-atlas/) has buildings of every age at true size, to
walk through and build from.

## The source

The [sources and licences](https://dl.xonotic.fps.gratis/source/index.html) of what the sites serve are on the
download host. Our own repositories are being opened one by one, the engine ports and libraries first.

Xonotic, DarkPlaces, oDFe, Vortex Arena, q3map2 and OpenArena are the work of their own communities. fps.gratis
brings them to the browser and builds new things beside them. It is not run by those projects.
