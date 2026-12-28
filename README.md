# Farm 3x3 (Unofficial Marrow Port)

<!-- pictures -->
<img src="./docs/logo.svg" width="96" align="right" alt="">

![Farm 3x3 in the game](./docs/cover.webp)
<!-- /pictures -->

Break a crop with a hoe and the ripe crops around it are harvested too. With the hoe in your off hand,
they are replanted. For Minecraft `26.4.1` and [Marrow](https://marrowmc.com).

> **Unofficial port:** an independent Marrow port of [Farm 3x3](https://github.com/Raixu27/Farm3x3) by
> Raixu27 (MIT). It is not made by, endorsed by, or affiliated with the upstream author or Mojang Studios.

Only the server needs it.

## How it works

- **Hoe in the main hand:** break a crop. The 8 crops around it that are fully grown are broken too.
  Nothing is replanted.
- **Hoe in the off hand:** the broken crop (if it was fully grown) and its neighbours are replanted, for
  free. The neighbours drop as if broken with the off-hand hoe.
- Sneak to break a single crop. Creative players never harvest in a 3x3.
- Which blocks count is set by the block tags `farm3x3:age_7_crops` and `farm3x3:age_3_crops`. A data pack
  can add crops of other mods to them.

## Every break is a real one

Each neighbour is broken as your own break: other mods and claim protection can refuse it, it drops once,
and it counts in your statistics and hunger like a crop you broke by hand. A hoe loses no durability on
crops, as in vanilla. A crop that you may not touch is left alone.

## Better than the original

- Nothing runs every tick. The original looks along each player's view all the time.
- A protected or refused crop stays as it is.

## Install

In the Marrow launcher, or `marrow add farm3x3`.

## Status

Its in-game test, [`tests/e2e/farm3x3.json`](./tests/e2e/farm3x3.json), passes in the real Minecraft 26.4.1.

`marrow check`, `pack`, compile, tests and fuzz pass. The game test covers a hoe in the main hand and in the off hand (replanting, Fortune from that hoe), sneaking, unripe neighbours and tool wear.

## License

MIT. The original license is in [`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM). See
[`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md).
