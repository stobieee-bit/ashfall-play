# Ashfall · Windows multiplayer preview

**[Download for Windows x64](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/Ashfall-Windows.zip)** · [Release notes and checksum](https://github.com/stobieee-bit/ashfall-play/releases/latest)

**Public matchmaking is live.** The Windows game finds the relay automatically. No private invite or developer PC is required. If the lobby shows offline after a service change, wait five minutes and reopen the game. The first search after idle time may take a moment while the free host wakes. If the monthly usage allowance runs out, online service pauses until the reset. Local play stays available.

![Ashfall lobby and battleground preview](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaFront.png)

## Multiplayer Preview 09

For the new connection and gallery controls, download the latest ZIP. Extract it to a new folder. With the game closed, copy your old **Ashfall/Saved** folder into the new copy to retain your online player key, settings and local progress.

- **N** opens connection settings. **Relay only** is the default. Both host and guest must opt in for an encrypted direct link. This shares network addresses with the paired player and uses Cloudflare STUN. Railway stays connected as a fallback. If the link is blocked or one player lacks direct support, the game continues through the relay.
- **Z** opens the full-HD [map gallery](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaGallery.png). Use the arrows or buttons to explore all 24 maps. **G** opens the [map index](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaAtlas.png). Scroll to turn pages or use **F** to filter by map size. Press **T** to toggle scouting tips and the map overlay.
- Hover or focus a [ranked playlist](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaOnline.png) to see wins, last rating change, peak rating and win streaks. Peaks and streaks start tracking with Preview 03. Close defeats cost less rating. New ranked hosts reserve seats using team size and skill. Windows clients use a threaded relay connection with automatic fallback during connection setup.

- **P** opens the [competitive record](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaSeason.png) for all four sizes. Recent results, best SR gain and close wins start tracking with Preview 04. Wait for the score verification message to clear before leaving a ranked game.
- **F5** refreshes queue activity. Counts are a snapshot of players waiting and playing. The free service can sleep when idle.

- **Q** searches all social sizes for a human match and opens a duel if none is available. Choose a specific size for a fixed roster.
- **V** in the gallery switches to a [second camera](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaVista.png) on every map. **C** hides or restores controls. Click the strip along the bottom to jump to a map.
- **R** in the competitive record opens scorecards for the last ten verified games per playlist, beginning with Preview 05. Select an outcome to view the score, rating change and team gap. Wins against a stronger team earn an extra point per 150 SR of disadvantage, capped at four. **Queue after result** waits for verification.
- In connection settings, **H** toggles guest latency, jitter and update gaps. Compatible players can automatically retry a failed direct connection once. Preferences reset when the game closes.

- In the gallery, use **D** for the [3D arena model](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaSurvey.png). Rotate with the wheel or arrows, filter markers with **F**, change elevation with **T**, and reset with **Home**. **B** in the gallery opens a [side-by-side comparison](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaCompare.png). Use **X** or the wheel for zoom.
- **M** in your online record displays [map mastery](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaMastery.png). The server tracks arenas played, victories and clutch wins separately for each playlist, including available results from Preview 05. A clutch win has a margin of 1–3 points in infantry or 1–6 in Big Team Battle. Select a map and press **Z** to scout.
- In Ranked, **Q** joins the suggested team size or checks queue activity. Automatic matching now considers the response time of gameplay connections.

- Select a marker in the 3D model or use **Up** and **Down**, then press **X** to [measure both starts](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaRange.png). Lines show straight distances, so cover and ramps can change actual travel time. In photo comparison, move the divider with **A** and **S**.
- Press **P**, then **H** for [competitive awards](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaHonours.png). Earn four tiers in each human playlist for upsets, comebacks and one-point wins.
- The Windows game compares connections before joining. Both players still need to opt in to direct play. Direct recovery now also handles a lost return path.

- **P** then **X** opens the [season tier track](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaTiers.png) for each ranked playlist. Earn XP from verified results and first map wins. The example uses sample stats.
- **Z** then **D** opens the tactical map. Use **L** to anchor a pin and select another to [check a sightline](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaSight.png). **C** changes height. This is an estimate based on static cover.
- Ready counts represent one joinable room per playlist. The game checks connection times again after setup.

- **U** opens the [queue board](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaQueues.png). Select a human playlist, use **L** to choose balanced or lowest-ping matching and select **Search**. **F5** refreshes availability.
- Select a new ranked result under **P** and use **V** to review its [score graph](https://github.com/stobieee-bit/ashfall-play/releases/latest/download/ArenaCurve.png). Each competitive award adds 15 season XP. The screenshots show sample activity and scores.
- In the tactical model (**Z**, then **D**), press **V** to filter structures by height. Hidden structures still affect sightline estimates.
- Duel hosts can use a second existing relay connection for live snapshots when its measured route is faster.

## Play

Extract the entire ZIP to a writable folder and open **Ashfall.exe**. Keep **Ashfall-Public.txt** beside the game. This is an unsigned development build. No Unreal editor or standalone server installation is needed.

- Select **Start local match** or **Ranked bots** to play offline.
- Switch between a map photo and its tactical plan with **T**. Open settings with **F10**.
- Choose Social or Ranked with **Y**, then click the same team size as your friends. **1**, **2**, **4** and **8** are shortcuts. Matchmaking is public and does not reserve party slots.

| Playlist | Players | Score | Time |
| --- | --- | --- | --- |
| Team Skirmish | 1v1, 2v2 or 4v4 | 25 | 8 minutes |
| Big Team Battle | 8v8 with vehicles | 50 | 12 minutes |

Online games wait for a full human roster before countdown. The first player hosts the simulation and needs to stay connected. The service pairs players and relays gameplay. Online ranked play is experimental. Each size has its own level from 1 to 50. All participants must confirm the same final scores automatically for ratings to update. Leaving early can void the result.

Your player key and local saves live in **Ashfall/Saved**. Keep that folder private and preserve it when updating. The ladder stores a hashed identifier and your rating, matches, wins, peak rating, win streaks, most recent rating change, close wins, best gain and map mastery and ten recent results with scores, maps and team rating gaps. There is no account recovery. Share the download link rather than a copy you have played from.