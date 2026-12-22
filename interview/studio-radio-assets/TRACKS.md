# Studio radio — track rights record (2026-12-22)

For the interview family's studio radio (first build: Smith & Marx test copy).
Rules applied (Owen, 2026-12-22): PUBLIC DOMAIN ONLY — composition AND recording both
verified per track, sources recorded here. No tracks made by Gaia/Owen. No military
marching music, no battle music, nothing martial. Era-universal tracks only.
Synthesized/MIDI renders were rejected wherever found (several Commons "ragtime"
uploads are modern MIDI renders or CC-BY-SA re-performances — none are used).

## Classical
1. `classical-bach-jesu-joy.mp3` — Bach, "Jesu, Joy of Man's Desiring" (BWV 147, movt. 10), 3:22
   Composition: J.S. Bach (d. 1750) — PD. Recording: Orchestra Gli Armonici, via Musopen,
   released CC0. Source: Wikimedia Commons, File:Bach, BWV 147, 10. Jesus bleibet meine Freude.ogg
2. `classical-beethoven-moonlight.mp3` — Beethoven, Piano Sonata No. 14 "Moonlight", I. Adagio sostenuto, 5:35
   Composition: Beethoven (d. 1827) — PD. Recording: marked Public domain on Wikimedia Commons.
   Source: File:Ludwig van Beethoven - sonata no. 14 in c sharp minor 'moonlight', op. 27 no. 2 - i. adagio sostenuto.ogg
3. `classical-albinoni-adagio.mp3` — Albinoni, Oboe Concerto Op. 9 No. 2, II. Adagio, 4:17
   Composition: Albinoni (d. 1751) — PD. Recording: CC0. Source: Wikimedia Commons,
   File:Albinoni, Concerto for Oboe and Strings No. 2 in D minor, Op. 9, II. Adagio.ogg

## Ragtime & Early Jazz (all genuine period recordings, pre-1923)
4. `ragtime-odjb-livery-stable-blues.mp3` — Original Dixieland Jass Band, "Livery Stable Blues" (Victor, 1917), 3:10
   Composition PD; recording PD (PD-US-record-expired — published 1917). Source: Wikimedia Commons,
   File:ODJB Livery Stable Blues 1917.ogg
5. `ragtime-odjb-tiger-rag.mp3` — Original Dixieland Jass Band, "Tiger Rag" (Victor, 1918), 3:04
   Composition PD (1917); recording published 1918 — PD under the Music Modernization Act schedule.
   Source: Wikimedia Commons, File:Tiger Rag ODJB.ogg (marked Public domain)
6. `ragtime-odjb-dixie-jass-one-step.mp3` — Original Dixieland Jass Band, "Dixie Jass Band One-Step" (Victor 18255-A, 1917), 2:36
   Composition PD-old-expired; recording PD-US-record-expired. Source: Wikimedia Commons,
   File:OriginalDixielandJassBand DixieJassBandOneStep1917.ogg (via archive.org ODJB set)

## Folk (from the locked war-folk shelf — see ~/workspace/roll/war-folk-tracks-2026-12-22/RIGHTS-NOTES.md)
7. `folk-shenandoah-choral.mp3` — "Shenandoah", Singing Sergeants, USAF Band (2017), 2:11
   Composition traditional — PD. Recording: US federal work, 17 U.S.C. §105 — PD.
8. `folk-amazing-grace.mp3` — "Amazing Grace", Southern Aire, USAF Reserve Band (2002), 2:10
   Words Newton (1779), tune traditional — PD. Recording §105 — PD.
9. `folk-danny-boy.mp3` — "Danny Boy", Celtic Aire, USAF Band (2014), 3:38
   Lyrics Weatherly (1913, d. 1929), tune traditional — PD. Recording §105 — PD.
10. `folk-shenandoah-band.mp3` — "Shenandoah", USAF Band (2021), 5:44
    Composition traditional — PD. Recording §105 — PD.
    Deliberately NOT carried from that shelf: "When Johnny Comes Marching Home" (a march —
    Owen banned marching music), "Arirang" (Korea-specific, not era-universal),
    "Tenting on the Old Camp Ground" (a soldiers' war song), the synth "House of the Rising Sun" (flagged synth).

## Piano (quiet)
11. `piano-chopin-nocturne-op9-2.mp3` — Chopin, Nocturne in E-flat major, Op. 9 No. 2, 4:19
    Composition: Chopin (d. 1849) — PD. Recording: Peter Johnston, CC0. Source: Wikimedia Commons,
    File:Chopin Nocturne No. 2 in E Flat Major, Op. 9.ogg
12. `piano-bach-goldberg-aria.mp3` — Bach, Goldberg Variations, Aria (BWV 988), 4:47
    Composition PD. Recording: Musopen version, CC0. Source: Wikimedia Commons,
    File:Bach, Goldberg Variations, Aria (Musopen version).ogg
13. `piano-chopin-nocturne-op55-1.mp3` — Chopin, Nocturne in F minor, Op. 55 No. 1, 5:16
    Composition PD. Recording: Luke Faulkner via Musopen, CC0. Source: Wikimedia Commons,
    File:Chopin - Nocturne-op-55-no-1.ogg

## Art + static
- `studio-radio.jpg` — the June 6 build's own painted radio set (programme art, resized to 1000px wide).
  No June 6 broadcast content is used; this radio plays music shelves only.
- `radio-static.mp3` — 1.4 s burst trimmed from the June 6 SFX shelf static
  (~/workspace/roll/dday-strategy-2026-12-21/sfx-shelf/files/07-radio-static-8s.mp3), played through
  ONE dedicated audio element, per the June 6 one-emitter static law.

## Format conversion — Ogg Vorbis → MP3 (2026-12-22)

Standing law (Owen, 2026-12-22 08:16): CONVERT EVERYTHING to iPhone-safe formats.
10 of the 13 tracks were Ogg Vorbis, which iPhone Safari cannot decode in web pages —
those stations would stay silent on Owen's phone even with delivery fixed. All 10 are
now MP3 (libmp3lame, 192 kbps CBR). The 3 folk tracks and `radio-static.mp3` were
already MP3 and are unchanged. **The library is now MP3-only: the playbill/radio
rollout to the other seven interview builds uses this MP3 set — do not re-add Ogg.**

- Ogg originals preserved in `tracks/priors-ogg/` (10 files, byte-identical).
- Prior of this doc: `TRACKS-PRIOR-ogg-2026-12-22.md`.
- Smith & Marx pilot build updated the same day (extension-only change; prior build
  kept as `builds/smith-marx-PRIOR-ogg-refs-2026-12-22.html`, sha256 before
  `5fcd1006…`, after `3e799c5c…`). NOTE: `build_radio.py` still lists the old .ogg
  names — update it before any rebuild or it will regenerate Ogg references.
- Verified 2026-12-22: every converted MP3 decodes end-to-end with zero errors and
  matches its Ogg duration; radio gate (Chromium, desktop + phone) 30/30 PASS with
  the formerly-Ogg shelves playing; all 13 track URLs serve `audio/mpeg`.
- Source note: the original `classical-beethoven-moonlight.ogg` contains one corrupt
  packet (demux warning on the source only); its MP3 decodes fully clean at the
  identical duration (335.77 s).

| Track | Before (Ogg Vorbis) | After (MP3 192k) |
|---|---|---|
| classical-bach-jesu-joy | 3,726,571 B · sha256 a7c2671225a32088… | 4,855,684 B · sha256 efa5c51bd5ae3849… |
| classical-beethoven-moonlight | 10,863,043 B · sha256 035a31b8d67de4b0… | 8,059,969 B · sha256 a5c9111a1f52de18… |
| classical-albinoni-adagio | 4,544,115 B · sha256 973d4afdbff655ba… | 6,187,302 B · sha256 ffd1026bd71d17d1… |
| ragtime-odjb-livery-stable-blues | 2,130,966 B · sha256 e9e83cffee391963… | 4,570,427 B · sha256 22c4eceafd20bfcc… |
| ragtime-odjb-tiger-rag | 3,976,510 B · sha256 859b08c5b6dcd0fd… | 4,438,770 B · sha256 c2a5dbd31b989852… |
| ragtime-odjb-dixie-jass-one-step | 1,324,771 B · sha256 292922dc811fbdc2… | 3,749,137 B · sha256 95bdd276085b1fe6… |
| folk-shenandoah-band | 3,424,092 B · sha256 b64113c3e141fcbf… | 8,264,977 B · sha256 4ffda0dcb53c9fb6… |
| piano-chopin-nocturne-op9-2 | 2,193,822 B · sha256 93e15e61baacdf12… | 6,223,665 B · sha256 b0ee3f60d79077e2… |
| piano-bach-goldberg-aria | 7,744,763 B · sha256 b5f9cd0939b66b13… | 6,890,728 B · sha256 e7806758f497267a… |
| piano-chopin-nocturne-op55-1 | 3,648,933 B · sha256 04bbf001e32d7cd7… | 7,601,049 B · sha256 59be71fc62337101… |

Already MP3, unchanged: `folk-shenandoah-choral.mp3` (4,114,321 B · 5b7bbdb0ec16c51b…),
`folk-amazing-grace.mp3` (3,215,043 B · 834b463be93a8b19…),
`folk-danny-boy.mp3` (11,509,991 B · ab57ca6b00a37abb…).
