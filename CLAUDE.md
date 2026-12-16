# League Sim: project handover

A pure-simulation football league game. The user sets up clubs and players, then watches the world build itself: seasons, drafts, trades, awards, retirements and a Hall of Fame. No currency, no match viewer. Matches are simulated in the background.

## Current state

- The game lives in one file: `index.html` in `~/Documents/league-sim-app` (this folder replaced the numbered `league-sim-N.html` copies in Downloads) (HTML, CSS and vanilla JS, no build step, no dependencies apart from optional Google Fonts with fallbacks).
- It runs offline by double-clicking the file.
- Saves live in save slots inside the app (IndexedDB database `leaguesim`, stores `meta` for slot cards and `data` for save text). The Saves page lists them with Load, Rename, Export and Delete, plus Save now, Save as a new slot, Import a save file and Export. The setup screen lists them too when no league is open.
- Autosave (on by default, stored in `localStorage` `leaguesim-autosave`) writes the open slot 1.5 seconds after the last `persist()`, and straight away when the app is hidden. All slot writes go through `queued()` so they never overlap. `slotId` (also in `localStorage` `leaguesim-slot`) is the open slot.
- `localStorage` `leaguesim-backup` is still written on every change as a crash copy and is what the app reopens on start. A league reopened with no slot gets one automatically. The app asks Chrome for persistent storage. Files (.json) are only for export and import, and old files import into a new slot.
- Older saves must always keep loading. All schema changes go through `migrate(d)`, which fills in missing fields with defaults.
- Saves are compact: `saveText()` runs `packState()`, which turns career rows and archived results into short arrays (marked `packed:1`) and writes JSON without whitespace. `migrate()` calls `unpackState()` first, so in memory everything stays as objects. New fields on career rows or results are safe: rows with unknown keys are left as objects.
- Keep the save small as features grow: about 30KB per season for a 10 club 11 a side league. Store ids, not copies of names, wherever history allows.

## Iterations

- The user plays in iterations: one league played for many seasons, then marked complete before starting a new save.
- Complete iteration on a slot card (`retireSlot`) loads the slot if needed, then sets `state.done` = {n, at, season}. The iteration number defaults to the next one (`nextIter`). Slot meta gets `done` from `iterSummary()` (seasons, club with most titles, reigning GOAT), and the Saves page lists those slots under Completed iterations with View, Reopen (`reopenSlot`), Rename, Export and Delete.
- A completed league is read only: the actions in `LOCKED` (sims, end season, draft, trades, sacking) are blocked, the sidebar shows an Iteration tag instead of sim buttons and every page has the `.donebar` banner. Browsing, records and crowning GOATs still work.
- Its GOAT entries get `iter` (`tagGoats`), shown on the GOATs page headings, cards and compare picker.

## Architecture notes

- Global `state` holds the league: `teams`, `players` (active), `retired` (retired and released players, kept for history), `fixtures` (current season rounds), `history` (one entry per finished season), `results` (archived matches for head to head), `trades`, `draftHistory`, `draft` (active draft or null), `hof`, `settings`.
- `render()` rebuilds the whole view from `state`. Long lists are paged (the players list shows 50 at a time via `ps.lim`). Views: table, fixtures, players, clubs, `club:<id>`, `player:<id>`, draft, trades, cup, history, `review:<season>`, hof, settings.
- Events use delegated `data-act` click handlers and `data-*` change and input handlers at the bottom of the script.
- `persist()` marks unsaved changes and writes the browser backup.
- Back buttons use `navStack`: any click that opens a player, manager, club or review page pushes the previous view, sidebar nav clears it, and `backTo()` falls back to the matching list page.
- Formats: 5, 7 and 11 a side (`FORMATS`), each with lineup shape, squad shape, match length and base goal rate.

## Simulation

- `lineup()` picks the strongest available side (injured players excluded, out of position players penalised). If a club has too few fit players it plays short rather than field injured ones.
- `simMatch()` uses Poisson goals from attack against defence, then assigns scorers and assisters, match ratings out of 10, player of the match, clean sheets and injuries. Injuries and their minute are rolled before goals, and `goals()` only picks players still on the pitch at each goal's minute, so an injured player never scores or assists after going off.
- `endSeason()` archives the season (table, matchday positions, awards, results), pushes career rows, ages players, runs progression, handles retirements and youth replacements, runs the end of season trade window, inducts the Hall of Fame every third season, then opens the yearly draft.
- Draft: lowest finisher picks first. The opening draft (new league option) is a snake draft over a big pool, with a setup stage where the pool can be edited first. AI picks fill starting positions, then bench, with small per-club positional tastes.
- AI trades: 1 for 1 swaps that fix each club's weakest position at similar value, and both clubs must stay under the wage cap (`fitsCap`). Windows run only at the end of the season and after the draft. Players traded recently are excluded, and each pair of clubs trades once per window.
- Awards each season: MVP (best average rating among regulars), Golden Boot, Golden Glove (keeper clean sheets), Young Player of the season (age 21 or under, at least 40% of the top appearances; stored under the old `rookie` key so older winners keep it).
- Hall of Fame: legacy points from apps, goals, assists, clean sheets, titles and awards. Up to two retired players per class, one class every three seasons.

## Domestic cup

- `state.cup` holds the current season's cup: `sched` (the league matchday index each round plays after), `rounds` (ties and byes), `cur` and `winner`. Each round is drawn when the one before it is played. The final follows the last matchday on neutral ground (home advantage set to 0 for that match).
- Every cup round has a match day of its own. `cupDue()` is true once the matchday in `sched[cur]` has been played, and each `simRound()` then plays either that cup day or the next league matchday, never both (injuries tick on both). `state.fixtures` and `state.round` stay league only, so tables, `posByRound`, results and records are unchanged. `leagueDone()` means the league is played out; `seasonDone()` also waits for the cup final, which is always the last game of the season.
- `calendar()` lists the season as `{lg}` and `{cup}` days in order and `nextDay()` finds the next one. The Fixtures strip, dashboard, sidebar and slot cards (`dayLabel()`) use them. `fxRound` is an index into `calendar()`.
- Older saves need no migration: the old engine played a round on the same step as its matchday, so their `cur` and `round` already line up.
- Byes go to last season's top finishers. Level ties go to a shootout (`shootout()`).
- `simCupTie()` runs `simMatch()` and then moves the apps and goals into `s.capps` and `s.cgoals`, so league stats, averages and awards only count league games. Injuries carry over.
- `endSeason()` stores `h.cup` (`cupSummary()`), archives cup ties in `results` with `c:1`, and `ensureCup()` draws next season's cup. `ensureCup()` also runs in `render()`, so an old save gets a cup from the next season start.
- Settings: `settings.cup` = `{on, name}`. Cup medals for players are worked out from career rows (`cupMedalsOf`), not stored.

## Managers

- The user is the League President and never manages a club. Every manager and owner is AI; the President can edit any manager or sack one from the manager page or the President page.
- `state.managers` keyed by id; each club points to its manager with `t.mgr`. A manager has a style (attacking, balanced, defensive), tactics and coaching (1 to 5; an old `sco` field is unused and seeded the first owner's scouting), a `hist` row per finished season (finish, expected finish, W/D/L, honours) and `awards` (Manager of the season, type `mos`).
- Effects: style multiplies goals for and against in `simMatch()`, tactics adds to both sides' strength, coaching nudges growth for players aged 25 and under (`coachBonus`). The owner's scouting sets how much AI clubs misjudge prospects in the draft (`scoutView`).
- `setExpect()` ranks clubs by squad strength when a season kicks off. `managersSeason()` runs in `endSeason()`: career rows, Manager of the season, small skill changes, then `ownersSeason()` (supporter mood and sackings), `poachSeason()` and `ownersAge()` (see below), retirements, then `fillVacancies()` hires from out-of-work managers, one recently retired player with a strong legacy, and fresh names. Moves are kept in `h.mgrMoves` for the season review.
- First appointments in an older save use fresh managers only.

## League President, owners and wage cap

- The user is the League President (`state.pres`: name, nat, `log` of decisions written by `presLog`). Manual powers only, nothing waits on the user. UI text always says League President, with no term or years in office (the user asked for this). The League President page (view `president`, `viewPresident`) holds the profile, decisions log, wage cap, a club table (manager with Sack, owner link and skills, supporters, wages), Overrule an award and League size.
- Owners: `state.owners` keyed by id, each club points to one with `t.owner`. Skills 1 to 5: scouting (`sco`, used by `scoutView`), patience (`pat`) and ambition (`amb`). `ensureOwners()` (in `render`) creates owners, the President, `state.gone` and the first wage cap for older saves.
- Owners have their own menu page (view `owners`, `viewOwners`: current owners, then former ones) and a page each (`own:<id>`, `viewOwner`: edit name, nation and skills, honours, manager decisions, seasons). `ownLink(o)` links to it from club, manager, review and League President pages. `ownerRecord(o)` works out their record from `history` between `since` and `left`; `o.club` remembers the club after they leave.
- Supporters: `t.fans` 0 to 100 (`fanWord`), moved each season by finish against expectation, trophies, top and bottom quarter, and pulled back toward 60.
- `ownersSeason()`: strikes as before, but patient owners (4+) wait three bad seasons, impatient ones (2 or less) also sack after three seasons averaging a quarter of the league below expectation, and any owner sacks when supporters fall low and the club finished below expectation. Moves carry `why` (results, fans, replaced, pres).
- `poachSeason()`: at most one a season. An owner with ambition 3+ whose manager finished below expectation (or who has none) may lure a manager who beat expectation by 2+ or won something elsewhere, if their club is expected to finish at least as high (or with a 30% chance). Move type `poached`. `ownersAge()` sells clubs from age 70 (move type `owner`).
- Wages: `wage(p)` in thousands a week from ability, lower at 21 and under and 23 and under. `payroll(t)`. `settings.wageCap`, `capOn` (default on) and `capAuto` (default on: `setAutoCap()` in `endSeason()` sets 110% of the average payroll). No currency anywhere else: wages are shown as plain `k` numbers.
- `capWindow()` runs in `finishDraft()`: clubs over the cap let go of the players with the lowest value for their wage, clubs with room and squad space sign the best of them (move type `signed`), the rest are released, and short squads get cheap youngsters. Stored on the draft history entry as `cap: {cut, signed}`.
- Award overrides: `awardChoices(season,k)` builds candidates from career rows (or manager `hist` for `mos`), `overrideAward()` moves the `{type,season}` entry between players and rewrites `h.awards` or `h.mos` with `pres:1` and `was`. A Player of the Year already decided stays until it is recalculated.
- Clubs join or leave only when `canReshape()` (no draft, round 0, not completed). `addClub()` runs an expansion draft (each club protects its top lineup-size players by ability, the new club takes the best of the rest per club, then generated players fill the squad) and `removeClub()` shares players round robin from the weakest clubs, within squad size and cap. Both push a `draftHistory` entry (`type: "expansion"` or `"dispersal"`) and call `reschedule()` (new fixtures and cup).
- Removed clubs move to `state.gone` with `t.gone` = season. `team()` still finds them so history, records and cabinets keep working; use `isLive(id)` for current clubs. Their club page shows only Trophy cabinet, History and Legends.

## Trades page and Back

- `viewTrades()`: a summary card (each side's outgoing players as removable chips, value, wages after against the cap, verdict, Complete trade), two club panels (wage meter, position chips `tb.fa`/`tb.fb`, scrolling list with name links), then the trade log with counts, season and club filters and a By chip (`tl`), grouped by season and paged.
- Back returns to the same scroll position: the click handler saves `_viewY[was]` when it pushes `navStack` and restores it after `render()`. Any scrolling box marked `data-keep="<key>"` keeps its scroll per view across redraws (`_keepY`).

## Trophy art and custom awards

- Trophies are built from vector parts in `TSHAPES` and shaded pixel by pixel at 46 x 64 (body rows 0 to 49, plinth and name plate rows 50 to 63; icon mode is the body only). Parts: `TP(material, shading, path, {mir, on, ev})` with helpers `TO` (ellipse), `TR` (rect), `tStar`, `tLeaf`, `tBall`, `tStem`; paths use absolute M L C Q H V Z only so `tMir` can mirror them. Materials: g trophy metal, t gold trim, a accent, k black lacquer, w white, p plinth. Shading: c cylinder, b bevel, r round, or a fixed tone 0 to 4. Metal ramps are `TRAMP` (5 tones). 21 shapes: the old 15 (title, grand, champ, cup, plate, star, ball, boot, glove, medal, kicker, runner, keeper, coach, crown) redrawn, plus wings, spire, slim, laurel (Hall of Fame text on the column), shield (team of the season, shirts follow the format's lineup) and suit. Defaults: league title (silver, blue ribbons), cup grand, MVP spire, Young Player wings, team of the season shield, Hall of Fame laurel, Manager of the season suit, POTY slim. Name plate (`plate`: none, star, ball, kicker, boot, glove, crown, text, with `text` up to 4 letters) is set per trophy in the Trophy room, as are shape, metal, plinth and accent. The style was taken from a reference sheet the user made; real trophies and crests in it were not copied.
- Custom awards live in `settings.customAwards` ({id, name, short, stat, pos, age, off}). `syncCustom()` (called in `render`) adds each one to `AWARDS`, `TROPHY_DEF` and `TROPHY_L` under the key `x<id>`, so every page that shows awards works with them. `decideAwards` ranks them with `caRank()` (stats in `CA_STATS`) and they appear on awards night with nominees. Removing an award that has been won only sets `off`, so history keeps its name and trophy.

## Releases

- `APP_VERSION` is a plain number (2.100 from 2026-10-28; earlier releases used dates like 2026.10.28-3). Raise it by 0.001 with every push (2.101, 2.102...) unless the user names a new number, so the user can confirm in Settings which version they are on. Settings also has a Check for updates button (`checkUpdates`) that clears the offline cache and service worker, then reloads.
- sw.js is network first for the page and stores each fresh copy, even when the 4 second fallback was used. Bump `CACHE` in sw.js if its file list changes.

## Trophy cabinet

- Clubs have a Trophy cabinet tab (`clubTab="cab"`); player and manager pages have Career and Trophy cabinet tabs (`pTab`, shared by both).
- `cabinetPanel(name, groups)` draws a flat pixel wooden cabinet with a brass name plate, glass sheen and one run of shelves (a repeating CSS gradient; slots are a fixed 170px tall so they stand on them). Each group is one slot: the latest three wins stacked at 3x (`stackHTML`, fixed overlap) with a ×count plaque. A fanning bundle of every win was tried and removed at the user's request (felt laggy). Award slots (`g.aw`) link to that award's winners on History; on touch the first tap shows the tooltip and a second tap follows the link. A group with no wins but a `ghost` image shows as a dark silhouette (league and cup everywhere; MVP plus Golden Boot or Glove by position, and Young Player while 21 or under, for active players; Manager of the season for active managers).
- Trophy details use one shared pixel tooltip (`#tip`, `showTip`/`hideTip`) driven by `data-tip` (lines joined by newlines, first line is the title): mouse hover, keyboard focus, or tap on touch (tap again or elsewhere to close). Hovered slots lift with a stepped glow. Club cards on the Clubs page no longer show trophies (the user found it pointless next to the cabinet). `clubCabinet` (titles, cups, plus every individual award its players and managers won while there, via `clubAwards`), `playerCabinet` (rings, cup medals, team of the season picks, each award type, Hall of Fame) and `managerCabinet` (titles, cups, awards) build the groups. Team of the season (`tots`) and Hall of Fame (`hof`) have their own trophy looks in `TROPHY_DEF`.
- In lists (players table, plaques) `ringsHTML` and `awardsHTML` show only the latest icon plus a count (class `flat`, no hover spread) so the table fits without side scrolling. The tooltip lists them all. Big versions on the player page still spread on hover.
- Rafter banners were tried and removed at the user's request.

## Comparisons

- Club groups and player groups for cabinets come from `clubGroups(t)` and `playerGroups(p)`; `cabCompare(nameA,nameB,gA,gB)` puts two sides on one set of shelves, a row per honour either has, counts in the middle with the leader lit, silhouettes where one side has none. Compare trophies are 2x (`cw` on items), and half that on phones via `zoom`.
- Clubs: the Head to head card has Meetings and Compare tabs (`h2hTab`). `clubCompareHTML` adds a stat duel (`duelRow`, higher or lower wins, the winner marked) with titles, cups, awards, finishes, points, record, all-time top scorer and appearances (`clubLeader`), squad rating and ground.
- Players: view `pcmp:<id>` (Compare button on the player page). Side B is `pc.b`, picked by search (`pc.q`, active and retired) or defaulting to the best active player at the same position; Swap flips sides without adding to the back stack. Career duel follows `pc.comp` (all, league, cup). Nothing new is saved.

## History page

- Tabs (`histTab`): Seasons, Roll of honour (`rollHTML`), the cup (`cupHistoryHTML`, shared with the Cup page), Awards, Records (`viewRecords`), Eras and dynasties, Rivalries.
- Awards tab (`awardsHistHTML`, chips set `awHist`): every winner of one award from `awardWinners(k)` (POTY, MVP, Boot, Glove, Young Player, custom awards, Manager of the season, Team of the season, Hall of Fame) plus most wins. `data-act="awhist"` opens it from History seasons, season reviews and cabinet slots.

## Player of the Year

- A year is three seasons (`yearOf`). `awardPoty(h)` runs in `endSeason()` on the same seasons as the Hall of Fame (`season%3===0`), after the history entry is pushed, and stores `h.poty` = {year, from, to, win, noms}; the winner also gets `{type:"poty"}` in `p.awards` (so cabinets, lists and `legacy()` see it).
- `decidePoty(to)` works only from career rows, rings, cup medals, awards and `p.tots`, so `ensurePoty()` (called in `render`) fills in every finished year on older saves. Eligible: half the top appearances across the three seasons. Four parts, each divided by the best eligible value: average rating, goals plus assists in all competitions (keepers: clean sheets, scored against other keepers), team trophies (title 2, cup 1), individual awards (MVP 3, Boot and Glove 2, Young Player 1, team of the season 1). Weighted by `settings.potyW` (Settings, Awards tab); `redoPoty()` recalculates every past year.
- Shown on awards night (after MVP), the season review, the History page and the player cabinet. Trophy `poty`.

## GOATs

- President only: Crown as GOAT on the player page. GOATs live outside saves in their own IndexedDB database `leaguesim-goats` (store `goats`, key `lid:pid`), loaded at boot into `goats`, so the GOATs page (menu, view `goat`) shows every league's GOATs, even after a save is deleted.
- `state.lid` (made by `leagueId()` on first crowning) ties entries to a league. Each league has a line: `n`, `reign`, `season`, `until`, `recrowned`. Crowning a new one makes the last a former GOAT; taking the title away hands the reign back to the latest former one.
- `snap` (`goatSnap`) is a self-contained copy: bio, main club badge, club names, totals, legacy and cabinet groups as plain data (items carry their trophy kind `k`, rings their colour). `snapGroups` redraws them. `refreshGoats()` updates the open league's snapshots at boot, at season end and on the GOATs page. `then` keeps their totals from the day they were crowned.
- The player keeps `p.goat` (season first crowned), which gives a crown trophy (shape `crown`, `goat` in `TROPHY_DEF`) in their cabinet.
- The GOATs page compares any two GOATs from any leagues with `cabCompare` and `duelRow`, noting when formats differ.

## Players list

- Everyone, Active or Retired chips (`ps.status`). Retired forces All time, since retired players have no stats this season.

## Awards night

- When a season ends (`settings.awardsNight`, on by default) a full-screen overlay (`#an`) reveals the awards one at a time: Young Player, Golden Glove, Golden Boot, Team of the season, Manager of the season, MVP, cup final, champions. Built by `anSteps(h)`, drawn by `anRender()`; Space or Enter reveals and moves on, Escape skips to the season review.
- `decideAwards` now keeps the top three for each award as nominees (`h.noms`); manager nominees go in `h.mosNoms`. Older seasons simply show no nominees.
- Any season can be replayed from its review page with the Awards night button.

## Milestones and club identity

- `checkMilestones()` runs after every match for the players who took part: career goals and appearances count league and cup together, plus assists and clean sheets (`MILESTONES`). Stored in `p.ms`; the season's list goes to `h.milestones`. Older saves record already passed milestones quietly in `migrate()` with `s:null`, so nothing floods in.
- One-club legends: on retirement, 7+ seasons all at one club sets `p.oneClub`.
- Club Legends tab (`legendsHTML`): most appearances and goals for the club, Hall of Famers, one-club legends, trophy-winning managers.
- Stadiums: `ground.cap` starts by format (`CAP0`), grows 3% after a top half finish, 10% after a cup and 20% after a title (`growGrounds`, history in `ground.ups`). `crowdF()` scales home advantage a little by capacity against the league average.

## Stadiums, arena and sponsors (Phase 3)

- `settings.arena` (Settings, League tab, Venue card; off by default): every club plays at one shared `state.arena` (made by `ensureArena()` from the first club's ground, capacity the average). While on: no home advantage (`HA` in `simMatch`), the Arena menu page (`viewArena`) replaces club Ground tabs, match cards show the arena (`venueOf`), the arena grows 4% a season (`why:"league"`), and club capacity is left out of comparisons. The user plays with it on.
- A ground (club or arena) holds its look: `grass, mow, lines, boards, trim, floor, net, netPat, posts, per` (boards a side, 2 to 4), `ads` (sponsor id per board, top row then bottom) and `mid` (centre circle sponsor id). Old grounds fall back to `GDEF`. `gndOf(id)` takes a team id or `"arena"`; `stadiumEditor(g,id)` serves both.
- `pxPitch(g)` draws a top-down pixel arena on canvas (178 x 110: floor, side boards split into sponsor slots, end boards with goals and nets set into them, mowing from `MOWF`, D areas for 5 a side and boxes for 7 and 11). It returns the board and centre rects so `stadiumHTML()` can lay uploaded logos over them as crisp `<img>`s (percent positions), plus the strongest lineup on club grounds. Smooth mode falls back to `pitchSvg`.
- Sponsors: `state.sponsors` [{id,name,bg,fg,img}] league-wide; grounds store ids only, so a logo is saved once. Names are painted in the pixel font; made-up names in `SPON_NAMES`. No real brand logos ship with the game: the user uploads their own.
- Image imports go through `readImg(file,{w,h,box})`: big images shrink, small pixel art scales up by whole steps with smoothing off, `box` pads to a fixed shape. Sizes told to the user: badge 256 x 256 (stored at 192), board logo 512 x 128, centre logo 256 x 256 (stored within 320 x 160), trophy 69 x 96 exactly (23:32, `box`), pixel art 26 x 30 badge or 23 x 32 trophy.
- Trophy room: `settings.trophies[k].img` replaces the drawn trophy everywhere (`pxTrophy` returns it first).

## Badges

- 12 shapes, 14 patterns (`CPAT_D` drives pixel and smooth; pinstripes are a one pixel stripe every sixth column in pixel mode), 31 emblems (`emblemParts`, `circ()` helper; the smooth SVG builds new ones from the same parts). Emblem parts take `c:3` (trim colour), `c:1` (cut back to the field) or `c:0` (dark ink, the football panels). `rampant` (lion rampant) and `fleur` were added with the 52 x 60 redraw, and `moon` was fixed (it used to draw nothing).
- `pxBadge` draws at 52 x 60 (shown at 26 px that is one device pixel per art pixel on retina). Layers: shape and pattern, a shaded trim ring from distance to the edge (`crest.trim`: auto uses the trim colour, gold, silver, white, double, none; `BTRIM`), laurels (`crest.laurel` "1", gold leaves round the lower field), the emblem scaled up 1.3x (less when lettering shares the space) with light top and left edges and a dark outline, stars, initials and the year in the pixel font at double size (`drawText2`), and a gold crown or star standing on top (`crest.top`, `BTOP`; the shape shrinks a little to make room). The style came from a reference sheet the user made; real club crests in it were not copied. Badges with no new fields draw with trim auto, nothing on top and no laurels.
- `crest.text`: initials (Auto, the old placement), top, middle, bottom, none. `crest.stars` (0 to 5, along the top) and `crest.est` (founding year on a ribbon across the lower badge, wider than narrow shapes like a crest scroll). The pixel cache key is `badgeKey(t)`.

## Hidden potential

- `p.pot` is a hidden ceiling (`rollPot`): young players can sit far below it, players in their late twenties are close. Positive growth stops at the ceiling (a 5% chance of +1 beyond it), so busts and late gems happen.
- The UI shows a scout's range (`potRange`) that narrows with age and is shifted by a fixed per-player bias `p.potN`, so it is not centred on the truth. Players aged 26+ or at their ceiling show as fully developed. `settings.revealPot` (off by default) shows exact values.
- `scoutView()` is how an AI club sees a prospect: young players are valued mostly on the scout's read of their ceiling, and poor scouts misread by much more.

## Player traits

- `TRAITS` lists each trait with its plain-English description and the positions it suits. Players hold up to two in `p.tr`. `rollTraits()` gives new players 0 to 2 (about 70% get one), and `TRAIT_CLASH` stops opposites pairing up.
- Effects: Clinical and Playmaker weight scorer and assister picks in `goals()`. Wall (DF) and Shot stopper (GK) add to defence in `strength()`, Leader adds to both sides. Big game player adds to `eff()` when `_bigGame` is set (cup ties and derbies). Iron man and Injury prone change injury odds and length. Fast learner, Late bloomer and Evergreen change `prog()`, and Evergreen also retires later. Steady and Flair change match rating spread. Loyal players are skipped by AI trades.
- Older saves get traits once in `migrate()`; the load path then persists the backup so they are not rolled again. Traits can be added or removed on the player page.

## Records and rivalries

- `trackMatch()` runs at the end of every match: hat-tricks go into `s.ht` (career rows keep them), scoring runs into `p.sk` and the best into `p.skBest`. Both only count from the version that added them.
- `clubRuns()` works out winning, unbeaten and losing runs from archived league results, so it covers every season.
- `pickTots()` picks the team of the season at the end of each season in the format's lineup shape (regulars only, best average rating) and stores it in `h.tots`; players keep a list of seasons in `p.tots`.
- `updateRivals()` scores every pair of clubs from results (close games and cup ties count more), title races, cup finals and trades, with older seasons weighted down by 0.85 a season. Pairs well above average become rivalries (`state.rivals`), each club has at most one, and established rivalries hold on unless they fade well below the bar. Names come from `DERBY_NAMES` and can be renamed on the History page.

## Season review

- `viewReview(season)` opens straight after `endSeason()` and from each season on the History page: champions, award winners, leaders, final table, Hall of Fame class and retirements.
- `reviewCard(season)` and `totsCard(season)` draw 1080 x 1350 PNG cards on a canvas (theme colours, pixel trophies at whole number scales). The Image card dialog can save or copy it.

## Visual style

- The sidebar is drawn as a pitch: a chalk outline, a penalty box around the league name, one mowing stripe per menu item, the halfway line and centre circle above the sim buttons, and a penalty box around the file buttons.

- Pixel art engine drawn onto canvas at low resolution (also `pxPitch` for grounds) and shown with `image-rendering: pixelated`: badges (`pxBadge`), kits (`pxKit`), championship rings (`pxRing`), trophies (`pxTrophy`), position charts (`pxChart`).
- `pxTrophy(kind, icon)` draws the league title and every award from one spec (shape, metal, plinth, accent, name plate). Defaults live in `TROPHY_DEF`; the user's changes in `settings.trophies[kind]`. Sprites are 46 x 64 and are shown at 23, 46, 69 or 92 px wide, which are whole device pixel steps on the user's retina screen; image cards scale them as if 23 wide (`tsp`). `icon` gives the body only. New competitions add a `TROPHY_DEF` entry and get a Trophy room tab for free. A 3x5 pixel font is in `FONT`, with wide 5x5 glyphs for M, N, V and W in `FONTW`.
- A Smooth setting falls back to the earlier vector SVG art.
- Ring designer settings: size, metal, stones, centre piece, side panel and banner text. The Trophy room card in Settings sits next to it.
- Pixel UI theme: tokens on `:root` are `--px` (digits from `PxNum`, a 1KB Jersey 10 cut to 0-9 embedded as a data URL with `unicode-range` and `size-adjust`, because Pixelify's 5 and 7 read like S and 1; everything else Pixelify Sans, for headings, nav, buttons, tabs, chips, scores and big numbers), `--hd`/`--bd` (Barlow, kept for tables, stats, settings text and small text), `--pxb` border width, `--pxc` border colour, `--pxsh` shadow colour with `--px-sh`, `--px-sh-lg` and `--px-press` hard offset shadows, and `--silf` for small silhouettes. No rounded corners except the chalk pitch markings in the sidebar. Ligatures are off (`font-feature-settings`) because the pixel face's fi ligature reads like an A.
- Settings are split into tabs (`SET_TABS`: League, Players, Awards, Look, App; `setTab` kept for the session). Cards are built on demand in `viewSettings()` and laid out in CSS columns so they pack without gaps.
- Theme: light, dark or match device, colour presets plus custom sidebar and accent colours. 28 nations with SVG flags and name pools per nation.

## Writing style for UI text

- Plain, natural English. No em dashes. Simple words.

## League and cup stats

- League stats are `apps/goals/assists/cs`, cup stats are `capps/cgoals/cas/ccs` (cup assists and clean sheets only exist from version 2026.10.25-11, older seasons read 0). `simCupTie` restores league stats after the tie and adds the difference to the cup fields.
- `cv(stats, key, comp)` reads "lg", "cup" or "all"; `compStats()` returns a stats object for one competition. The player page career and the players list have All competitions / League / Cup chips (`pComp`, `ps.comp`, default all). Milestones, tributes and eras count all competitions.

## Records tab, eras and tributes

- Records live in the History page's Records tab (the Table page no longer has tabs). `viewRecords()` builds club records (league seasons from `clubSeasons()`, matches from `allMatches()`, runs from `clubRuns()`), player all-time and single-season records for the chosen competition (`recComp`), and top 10 leaderboards. The old records cards on History were folded into it.
- `erasOf(team)` groups a club's titles into runs with no more than one season between titles; three or more titles make an era (a dynasty at four titles or three in a row). It is named after the manager who won at least two thirds of those titles, otherwise the core player with most appearances. Shown on History and in the club History tab, plus a Greatest dynasty record.
- `notable(p)` picks retired players worth a tribute (enough appearances plus a legacy of half the Hall of Fame bar, two titles, an award, a one-club career or ten seasons). `tributeHTML(p)` writes the card live from the player's data. Tributes show on the player page, in the season review (Farewells) and as an awards night step.

## Ideas not built yet

- News feed with auto-written headlines.
- Second division with promotion and relegation.
- Sim several seasons at once.

## Installable app

- The folder is an installable web app for Chrome on the user's Mac, for personal use only.
- `manifest.webmanifest` holds the name, colours and icons. Icons are pixel art PNGs in `icons/`.
- `sw.js` is the offline worker. The game page is network first with a 4 second fallback to cache, so an update is just uploading a new `index.html`. Fonts and other files are cached and refreshed in the background. Bump `CACHE` only if cached files other than the page need forcing.
- The worker registers only over http(s), so double-clicking `index.html` still works.
- Save slots and the `localStorage` backup are tied to the web address, so the installed app and the site share them (same origin). Export files for copies outside the app.
