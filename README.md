# Travel Database

Geocoded place database built from Malla's Instagram saved travel collections.
Generated 2026-10-16, extended same day with a second collection.

## Sources

- Instagram account: @poojith_malla (via Meta Accounts Center)
- Collection 1: **"SF Places to visit"** (id `17892071370130481`).
  Posts pulled: **489 unique** (collection header reported 494; 489 unique
  media IDs retrieved across 41 pages, no rate limiting hit).
  Raw posts: `posts.jsonl` — one JSON object per line with `post_id`,
  `username`, `post_caption`, `url`. (The Instagram API returned no location
  tags or timestamps for saved posts, so `post_created_at`/`location` are
  null.)
- Collection 2: **"Traveling"** (id `17934681652812254`) — found via a direct
  link from the user; it did not appear in the first page of the collection
  listing (it is on page 2). Posts pulled: **350 unique** (collection header
  reported 376; 350 unique media IDs across 30 pages, no rate limiting hit).
  Raw posts: `traveling_posts.jsonl` (same schema as `posts.jsonl`).
- Pre-merge backup of the v1 database: `travel-db.backup-2026-10-16.json`
  (185 places, "SF Places to visit" only).

## Pipeline

1. `pull_posts.py` — paginated `saved-posts` for the collection, cursor-safe,
   wrote `posts.jsonl`.
2. `extract_candidates.py` — extracted 📍/📌 pin lines from captions
   (260 posts had them) → 444 raw candidates.
3. `merge_candidates.py` — junk/CTA filtering + fuzzy dedupe → 350 merged
   candidates.
4. `curate.py` + `build_db.py` — manual curation into named places
   (merges, drops of vague/CTA/event entries) → 211 unique places.
5. Geocoding via `map.geocode` (4 parallel workers + manual retry pass for
   failures; never guessed coordinates) → **185 places with coordinates**.
   26 candidates dropped for lack of a confident geocode match.

## `travel-db.json`

JSON array, one object per place, sorted by `mentions` descending:

| field | meaning |
|---|---|
| `name` | curated place name |
| `city` | city (best effort) |
| `region` | state / province |
| `country` | country |
| `category` | `sf_bay` (SF Bay Area), `california` (rest of California), `usa` (other US states), `international` (other countries) |
| `lat`, `lng` | WGS-84 coordinates |
| `description` | one-sentence description |
| `mentions` | number of saved posts referencing the place (both collections combined) |
| `urls` | up to 3 sample Instagram post URLs |
| `source` | `sf_places` (only in "SF Places to visit"), `traveling` (only in "Traveling"), `both` (in both) |

## Second-collection merge ("Traveling", 2026-10-16)

1. `pull_traveling.py` — paginated `saved-posts` for collection
   `17934681652812254` → `traveling_posts.jsonl` (350 unique posts).
2. `extract_traveling.py` — 📍/📌 pin-line extraction → 335 raw candidates
   (`traveling_candidates.json`); `merge_traveling.py` — junk filter + fuzzy
   dedupe → 302 merged candidates (`traveling_merged.json`).
3. Name dedupe vs v1 DB → **47 candidates overlapped** existing entries;
   their 57 mentions + post URLs were merged into the existing entries
   (`traveling_overlaps.json`), which got `source: "both"`.
4. The 255 non-overlapping candidates were curated (`curate_traveling.py`;
   decision table kept in the script, junk drops in `dropped_candidates.json`):
   87 dropped as junk (CTAs, addresses, hike-stat lines, vague entries,
   promos, "Taco Bell, Weed" joke), 158 kept and geocoded via `map.geocode`
   (raw results in `geocoded.jsonl`); 14 dropped for no confident match
   (Ashley Gorge, Lake Aloha, Mars Desert Research Station, Coyote Creek Cave,
   Portuguese Beach, Donnerkogel, Tianmen Mountain, Astoria–Megler Bridge,
   Fremont Lookout, Arakurayama Sengen Park, Miradouro Água d'Alto,
   Mooney Falls, Lone Rock Beach, Los Portales de García).
   → `traveling_new_places.json` (144 geocoded new places).
5. Coordinate dedupe: 7 new places fell within 1 km of an existing entry and
   were merged into it instead (e.g. Marymere Falls + Mt. Storm King →
   Lake Crescent; Eagle Falls → Vikingsholm; Vernal Fall → Mist Trail).
   When in doubt, mentions were merged rather than duplicating.
6. 137 genuinely new entries appended with `source: "traveling"`;
   all v1-only entries got `source: "sf_places"`; array re-sorted by
   mentions descending.

## Stats

- **368 places** (was 355): **148 sf_bay**, **107 california**, **96 usa**,
  **17 international**.
- Sources: 179 `sf_places`, 145 `traveling`, 44 `both`.
- 702 total post-mentions (was 681).
- **Sharding (2026-10-23):** the database outgrew the ~115KB single-push
  limit, so it is now split into `travel-db-01.json` (184 entries, top half
  by mentions) and `travel-db-02.json` (184 entries); the old single
  `travel-db.json` was removed. Concatenate both arrays (in order) to
  recover the full mentions-descending list.

## Sync 2026-10-20

- Pulled both collections: "SF Places to visit" 507 posts, "Traveling" 362 posts
  (30 new since 2026-10-16: 18 sf_places, 12 traveling).
- 📍/📌 pin-line extraction → 6 genuinely new places, 10 mention-merges into
  existing entries. New: Redwood Valley Railway (Berkeley), Fitzgerald Marine
  Reserve (Moss Beach), Grove of Titans / Stout Grove / Hidden Beach Trail
  (Del Norte County, CA), New River Gorge Bridge (West Virginia).
- Dropped: Heart Lake and Lake Helen (Shasta area) — geocoder returned only
  street-level matches, no confident coordinates. Promo/vague/no-pin posts
  (30 - pin posts) ignored per pin-line rule.
- Pre-sync backup: `travel-db.backup-2026-10-20.json`.

## Sync 2026-10-23

- Pulled both collections: "SF Places to visit" 518 posts, "Traveling" 366 posts
  (15 new since 2026-10-20: 11 sf_places, 4 traveling).
- 📍/📌 pin-line extraction → 3 genuinely new places, 3 mention-merges into
  existing entries. New: San Bruno Mountain State & County Park (Brisbane),
  Nethercutt Museum (Sylmar), Henry Ford Museum (Dearborn, MI).
  Merged: Dragon Mountain Park (Milpitas, mentions 5→6), Santa Cruz
  (mentions 3→4), Edinburgh (mentions 1→2). Sources unchanged — the new
  posts came from the same collection as the existing entries.
- Dropped: Pogonip koi pond (Santa Cruz) — pin lines were vague/access-only
  per the junk filter; "Eternal Flame" post (no pin line); promo/vague/no-pin
  posts (15 - 7 pin posts) ignored per pin-line rule.
- Database hit 331 entries — past the ~115KB single-push
  limit — so it was sharded into `travel-db-01.json` + `travel-db-02.json`
  and the old single `travel-db.json` was removed from the repo.
- Pre-sync backup: `travel-db.backup-2026-10-23.json`.

## Sync 2026-10-26

- Pulled both collections: "SF Places to visit" 524 posts, "Traveling" 367 posts
  (8 new since 2026-10-23: 7 sf_places, 1 traveling).
- 📍/📌 pin-line extraction → 2 genuinely new places, 1 mention-merge into
  an existing entry. New: Ninniku Ramen Izakaya (San Francisco, Japantown),
  Bates Hall, Boston Public Library (Boston, MA).
  Merged: Point Reyes Lighthouse pin geocoded to the existing "Point Reyes"
  entry's coordinates (within ~25 m), so its mentions rose 6→7 instead of
  duplicating the entry.
- Ninniku Ramen Izakaya sits within 1 km of the existing "Japantown" and
  "Cottage Row" entries, but it is a distinct restaurant (not the district
  or the lane), so it was added as its own entry — the same treatment the
  DB already gives Japantown vs Cottage Row, which are ~0.3 km apart.
- Ignored per the pin-line rule: 5 new posts with no 📍/📌 pin line,
  including a One Kearny Rooftop post (it used a "Location:" line, not a
  pin) and prose lists of markets/places in other posts.
- Note: the live repo was still at 322 places before this push — the
  2026-10-20 and 2026-10-23 shard pushes had both stalled on approval, so
  this push brings the repo straight from 322 to 333 places.
- Pre-sync backup: `travel-db.backup-2026-10-26.json`.

## Sync 2026-11-19

- Pulled both collections: "SF Places to visit" 569 posts, "Traveling" 386 posts
  (72 new since 2026-10-26: 53 sf_places, 19 traveling). No rate limiting.
- 📍/📌 pin-line extraction → 22 genuinely new places, 29 mention-merges into
  existing entries. New: TubeTahoe (South Lake Tahoe), Pier 7, Crissy Field,
  Golden Gate Park, Stow Lake, Batteries to Bluffs Trail, War Memorial Opera
  House, Powell & Market Cable Car Turnaround (San Francisco), Heavenly
  Mountain Resort, Palisades Tahoe (Olympic Valley), Cathedral of the Blessed
  Sacrament (Sacramento), California Science Center (Los Angeles), Oakland
  Zoo, Filoli Historic House & Garden (Woodside), Six Flags Discovery Kingdom
  (Vallejo), Santana Row (San Jose), Meritage Resort and Spa (Napa),
  Pictured Rocks National Lakeshore (MI), Crater Lake National Park (OR),
  Coeur d'Alene (ID), Saguaro National Park (AZ), Québec City (Canada).
  Merged (mentions +1 each): California Street (+2, two posts), Pier 14,
  Twin Peaks, Ina Coolbrith Park, Verna Dunshee Trail, Bernal Heights Park,
  Bumpass Hell, Manzanita Lake, Cinder Cone, Fort Point, Japanese Tea Garden,
  Palace of Fine Arts, Painted Ladies, El Corte de Madera Creek Preserve,
  Discovery Meadow, Sausalito, Coit Tower (via Calhoun Terrace pin, 0.28 km
  away), Ouray, Yellowstone, Valley of Fire, Redwood National & State Parks,
  Icefields Parkway, Oregon Coast Highway, Alabama Hills, Bishop,
  Convict Lake, Mammoth Lakes, Yosemite, Lake Tahoe.
- Dropped: Lake Helen and Sulphur Works (Lassen) and Ruth Bancroft Garden —
  geocoder returned only park/district-level matches, no confident
  coordinates. Bare addresses, CTAs, event lines, and vague entries filtered
  per the junk rules; 50 of the 72 new posts had no 📍/📌 pin line and were
  ignored per the pin-line rule.
- Proximity note: several new places sit within 1 km of an existing entry
  but are distinct named destinations, so they were added as their own
  entries (same treatment as the 2026-10-26 Ninniku Ramen note): Pier 7 vs
  Ferry Building (0.54 km), Crissy Field vs Lyon Street Steps (0.16 km),
  Batteries to Bluffs Trail vs Marshalls Beach (0.38 km), Filoli vs Pulgas
  Water Temple (0.69 km), War Memorial Opera House vs San Francisco City
  Hall (0.17 km), Powell & Market Turnaround vs Union Square (0.33 km),
  Golden Gate Park vs Japanese Tea Garden (0.94 km).
- Note: the live repo was still at 322 places before this push — the
  2026-10-20, 2026-10-23, and 2026-10-26 shard pushes all stalled on
  approval, so this push brings the repo straight from 322 to 355 places.
- Pre-sync backup: `travel-db.backup-2026-11-19.json`.

## Sync 2026-12-13

- Instagram returned 429 again — the eighth consecutive rate-limited run
  since 2026-11-19. The "Traveling" pull stopped after 12 posts and
  "SF Places to visit" was not pulled today. Instead of discarding the
  partial data again, this sync processed the backlog of unprocessed posts
  already on disk from earlier partial pulls (43 sf_places + 3 traveling,
  including today's 12-post Traveling page). Posts never pulled remain
  unprocessed in the state file and will be picked up by ID diff once a
  full pull succeeds.
- 📍/📌 pin-line extraction → 13 genuinely new places, 7 mention-merges into
  existing entries. New: Decision Tactical (Sanford, FL), San Simeon,
  Top of the Notch (Mt Baldy), Grass Valley (2 posts), Sensorio
  (Paso Robles), Grizzly Peak (Berkeley), Linda Falls (Angwin),
  Sonoma Creek Falls (Kenwood), Cascade Falls (Mill Valley),
  San Francisco Botanical Garden, Saigon Sandwich (San Francisco),
  Ramen Lab and Tempura Hannosuke (San Jose). Merged (mentions +1 each):
  Hawk Hill (now source `both`), Filoli Historic House & Garden,
  Panorama Park, Steep Ravine Trail, Cataract Falls, Ferry Building,
  Mount Tamalpais State Park (via a Trojan Point pin; the geocoder resolves
  only to the park, and Trojan Point is a viewpoint within it).
- Dropped: Buck Gulch Falls, Tucker Falls, and Yamo — no confident geocode
  match; House of Dim Sum — two San Francisco locations and the caption
  does not disambiguate. A backpack-promo pin (CTA, trail named only in
  hashtags) and an unnamed-Berkeley-bench pin (vague) were filtered as
  junk. Per the pin-line rule, posts without 📍/📌 lines yielded no places,
  including two "Traveling" posts naming Outpost X (Beryl, UT) and
  Louisville Mega Cavern (KY) in prose.
- Proximity note: San Francisco Botanical Garden (0.39 km from California
  Academy of Sciences, 0.52 km from Japanese Tea Garden), Cascade Falls
  (0.59 km from the Mill Valley town entry), and Saigon Sandwich (0.42 km
  from San Francisco City Hall) sit within 1 km of existing entries but are
  distinct named destinations, so they were added as their own entries
  (same treatment as the 2026-10-26 and 2026-11-19 notes).
- Note: the live repo is still at 322 places — the 2026-11-19 shard push
  stalled on approval and never landed, so this push brings the repo
  straight from 322 to 368 places.
- Pre-sync backup: `travel-db.backup-2026-12-13.json`.

## Caveats

- Some pins resolve to street/district or city level (e.g. small towns,
  neighborhoods) rather than exact addresses — acceptable for a travel map.
- Place names/descriptions come from Instagram captions; a few business
  entries could not be verified in the geocoder and were dropped.
- Descriptions are one-sentence summaries, not verbatim captions.
