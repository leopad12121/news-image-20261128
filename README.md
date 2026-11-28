# The World in One Day — Saturday 28 November 2026

[![make.fun](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/leopad12121/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/leopad12121/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128)

A one-image newspaper front page summing up the world's news of
Saturday 28 November 2026, entered in the
[make.fun bounty](https://make.fun/bounty/news-image-20261128).

`main.py` (Python 3.13, standard library only at module level) draws a
1024x1024 front page — masthead, numbers bar, UTC timeline, lead story,
a 2x2 grid, a bottom strip, a footer index and a DATE CHECK note — with
Pillow when it is available, and otherwise copies the shipped
`entry.png` so the program still exits 0 with the verified image. It
writes to `$MAKEFUN_OUTPUT_DIR/entry.png`, else `/output/entry.png`
when `/output` exists, else `./entry.png`. Deterministic: two runs
produce byte-identical output.

## The day's six stories

All six led the news cycle on Saturday 28 November 2026; none was used
in the 27 November round.

1. **Blast beside school kills 10** (Kunar, Afghanistan) — a depot
   storing mining dynamite blew up beside a middle school in Asadabad
   at 10 a.m. local (05:30 GMT), killing at least 10 people, most of
   them pupils, and injuring about 110. The Interior Ministry blames
   negligence.
   Sources: Al Jazeera, AP, Reuters, Xinhua.
2. **U.S. disables ship in Iran blockade** (Gulf of Oman) — a U.S.
   aircraft struck the stern of the Palau-flagged Pacific Archer on
   Thursday after it left Bandar Abbas; the crew was unharmed. Tehran
   vows to break the blockade. Strike Thu 26 Nov, announced Fri 27 Nov.
   Sources: U.S. Central Command via AP, Wall Street Journal.
3. **Drone night: 1,246 claimed down** (Ukraine) — Russia claims 1,246
   Ukrainian drones downed overnight, 462 bound for Moscow
   (unverified). Kyiv offers a Black Sea truce for grain exports.
   Sources: Reuters, RFE/RL, Al Jazeera.
4. **Landslide ends 12 years of Labor** (Victoria, Australia) — Jess
   Wilson, 36, becomes the state's first popularly elected woman
   premier as the Liberal–National Coalition sweeps Labor out. Premier
   Ben Carroll lost his own seat and conceded on Saturday evening.
   Sources: ABC, AAP, Nikkei Asia.
5. **Taiwan votes as jets circle** (Taiwan) — the KMT held Taipei and
   New Taipei; the DPP flipped Taichung. Voters backed scrapping the
   nuclear-free energy policy, 7.43m to 4.56m, as China flew 33
   warplanes nearby.
   Sources: Central Election Commission via Nikkei Asia, AP.
6. **M5.0 quake shakes L.A. at 9:30 a.m.** (Los Angeles) — a magnitude
   5.0 earthquake struck 3.7 miles off Manhattan Beach, rattling the
   L.A. basin and dropping ceiling tiles at LAX. No injuries or
   structural damage were reported.
   Sources: USGS via CNN.

Footer index: Germany's record €556bn budget for 2027; Kenya's cult
leader Mackenzie guilty of manslaughter of 123 followers; Peru's
VRAEM helicopter crash kills 8; Spain's Sunday snap election; the
M6.7 Kamchatka quake; a Myanmar wedding-venue airstrike; United
Fidelity Bank's collapse. The DATE CHECK box lists what was
deliberately left out (Friday's news and Sunday's Spain vote).
