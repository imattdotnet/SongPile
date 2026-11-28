SongPile: Songwriter Repertoire, Scratchpad & Live Music Stand
A lightweight, serverless web application designed for songwriters and performing musicians to organize repertoire, manage live setlists, audition reference recordings, and view lyrics and chord charts on stage.

Component	Version	Specification / Status
README Specification	v1.2.0	Production Specification & SongPile 2.0 Roadmap
SongPile Web App	v1.5.0	Production Standalone Client (HTML5 / Vanilla JS / Web Audio)
SongPile Planned Target	v2.0.0	Simplified Main Interface + Dedicated Stompbox Panel Architecture
songs.json Master Catalog	v1.0.0	48 Unique Original Songs · Music & Lyrics by Matthew Brandabur
Deployment Target	GitHub Pages	Static, Zero-Dependency Client-Side Host
Audio Architecture	Relative /audio/	Same-Origin HTTP Range Streaming (CORS-Free)
1. System Architecture & Core Philosophy
SongPile is engineered to solve a common friction point for acoustic performers and songwriters: stage charts, setlists, and practice scratch recordings are often scattered across Google Docs, voice memo apps, and cloud drives.

The application runs entirely in the client browser with zero server dependencies, loading its canonical repertoire directly from a structured songs.json file. By hosting the application and accompanying audio stems within the same static repository, SongPile avoids cross-origin resource sharing (CORS) failures, eliminates network lag during live performances, and operates reliably across phones, tablets, and desktop computers.

/ (Repository Root)
├── index.html         # Application client (Single-page app, v1.5.0)
├── songs.json         # Master repertoire catalog (v1.0.0, 48 original songs)
├── audio/             # Physical audio recordings & acoustic reference takes (.mp3, .m4a, .wav)
└── README.md          # Technical documentation, version records & roadmap
2. Key Stable Features
The stable production tier comprises features that operate deterministically in offline and static environments without external network dependencies.

Pillar 1: Repertoire Data Architecture (songs.json)
Unified Canonical Schema: The repertoire is governed by a lightweight JSON schema capturing essential musical properties for each work:
title: Song title.
type: Categorization (Original vs. Cover).
status: Rehearsal progress indicator (Live Ready, In Progress, Rehearsing, Spark, or Retired).
key: Musical key signature (e.g., Em, C, F).
capo: Capo fret offset (e.g., None, 2, 4).
bpm: Tempo in beats per minute.
timeSig: Meter (e.g., 4/4, 3/4, 6/8).
writers / coWriters: Attribution credits (standardized to Matthew Brandabur across the 48 original compositions).
chords / quickChords: Progression cues optimized for quick glances on stage.
lyrics: Full chord chart and lyric sheet supporting bracketed chords (e.g., [Em], [D]) and structural markers ([Verse], [Chorus], <KICKS>).
audios: Array of associated audio file descriptors containing relative file paths, labels, and modification dates.
Catalog Deduplication Engine: Client-side deduplication routines sanitize incoming catalogs, resolving redundant titles while preserving musical arrangement data.
Persistent Telemetry Banner: A global, sticky header displays the active app build (v1.5.0) alongside the live songs.json last-modified timestamp, ensuring performers can verify whether their device holds the latest catalog update.
Pillar 2: Performance & Stage Stand Modes
Performer Stand / Read-Only Mode:
Activated via a single click on the header badge or by launching the application with ?mode=performer or ?mode=readonly in the URL.
Hides editing controls, deletion prompts, backup reset buttons, and sync configuration panels.
Converts the chord sheet modal into a clean, read-only chart reader, preventing accidental keyboard popups or unwanted edits during a gig.
Stage Floor High-Contrast View:
A dedicated high-visibility display mode featuring large typography, high-contrast monochrome rendering, and elevated line spacing.
Built specifically for low-light stages, floor stands, and quick glanceability from a standing or seated playing position.
Dynamic Setlist Compiler:
Automatically aggregates active songs into an ordered performance list complete with key, capo, and quick chord progressions.
Features a one-tap clipboard exporter to share setlists instantly with bandmates and sound engineers.
Print & PDF Layout Engine:
Clean, print-specific CSS rules that strip away navigation bars, audio transports, and modal chrome.
Automatically formats chord sheets into a multi-column paper stand layout when invoking browser print commands.
Pillar 3: Audio Transport & In-Card Auditioning
Same-Origin Static Audio Delivery:
Audio tracks are linked to relative paths within the repository (e.g., audio/sandy-water-rough-mix.mp3).
Completely bypasses third-party cloud drive restrictions and strict Cross-Origin Resource Sharing (CORS) blocks, supporting native HTTP range seeking and instant scrub playback.
In-Card "▶ Listen" Controls:
Song cards with linked audio files display a prominent listen button directly in the main repertoire list.
Tapping the button expands an inline playback transport without navigating away from the search view.
Multi-Track Audio Shelf:
Individual song charts support multiple linked takes (e.g., acoustic guitar demos, vocal memos, and full-band rehearsal takes).
In editor mode, users can record voice memos directly into the browser via the MediaStream Recording API.
Pillar 4: Data Safety & Snapshot History
Rolling 15-Snapshot Local History:
An automated client-side backup mechanism that archives full catalog snapshots into local storage prior to any modification, batch import, or reset.
Keeps a rolling queue of the fifteen most recent versions with human-readable timestamps and source tags.
Granular Single-Song Restoration:
Users can inspect any historical snapshot and restore an individual song's lyrics or chords back into the active catalog without rolling back other compositions.
Deterministic JSON Backup:
One-click download of the complete active library as a clean songs.json file.
File-picker restore utility supporting merge or overwrite modes.
Pillar 5: Ergonomics, Theming & Search
Dual Theme Engine:
Modern Dark: A deep charcoal and obsidian interface accented with warm amber for studio work.
Vintage PLATO Amber Glow: A retro, amber-plasma CRT display aesthetic featuring glowing typography, dark amber panels, and high-contrast terminal styling.
Multi-Parameter Search & Instant Filtering:
Real-time text search across titles, lyric bodies, chord symbols, co-writers, and tags.
Instant drop-down filters for composition type (Original vs. Cover) and rehearsal status (Live Ready, In Progress, Spark).
Multi-attribute sorting by recently modified date, alphabetical title, or stage status.
3. Production Stability vs. Experimental Modules
To guarantee reliability on stage, features are divided into verified production tools and experimental workflows.

Feature Module	Stability Tier	Operating Notes & Guidance
Repertoire Browser & Filters	Stable	Runs entirely in local memory; instant response across 48+ songs.
Performer Stand Mode (?mode=performer)	Stable	Recommended for sharing with bandmates and live gig usage.
Relative Audio Hosting (/audio/)	Stable	Best performance when audio files are committed directly to repository.
Rolling 15-Snapshot History	Stable	Protects against accidental overwrites; runs in browser storage.
Manual JSON Download / Upload	Stable	Recommended master backup method.
Setlist Generator & Stage Floor View	Stable	Real-time clipboard export and high-visibility stage styling.
Direct GitHub REST API Sync	Beta / Optional	Subject to browser security constraints, token expiration, and SHA conflicts (409).
Web Audio Chiptune Synthesis	Deprecated / Removed	Algorithmic square/triangle wave chord synthesis was removed to avoid replacing authentic recorded demos with 8-bit artifacts.
4. Master Catalog Inventory (songs.json v1.0.0)
The v1.0.0 catalog includes 48 unique original works composed by Matthew Brandabur:

Dream People (In Progress)
Move My Car (Live Ready · Key: C · 130 BPM)
Do My Job (In Progress)
Dark Side of Devotion (In Progress)
Not the Guy (In Progress)
Sandy Water (In Progress)
Signs of a Struggle (In Progress)
That Was No Microdose, Kenny Rogers (Break It Down) (In Progress)
Not That Way (Live Ready · Key: F · 92 BPM)
Burn This (Live Ready · Key: Em · 118 BPM · ©2009)
Silver (In Progress)
Born in the Wrong Place (In Progress)
Can't Get Warm (In Progress · Consolidated Entry)
Jonah (In Progress)
I've Got Time (In Progress)
Lights Out Mary (In Progress)
Dutch Boy (In Progress)
Happy for Both of Us (In Progress)
Astronaut Body (In Progress)
The Future (In Progress)
Mystery to Yourself (In Progress)
You Don't Know Me (In Progress)
The Gathering Tides (In Progress)
Broken Thing (In Progress)
I Wrote You a Song (In Progress)
Punk Highway (Tattoos) (In Progress)
Danger (In Progress)
Why Are You Still Working (In Progress)
You Can Stop (In Progress)
Comments Section (In Progress)
Trouble (In Progress)
She's Such a Verb (In Progress)
Wrong Way First (In Progress)
Blueberry (In Progress)
Who Knows How Much (Ukrainian Waltz) (In Progress)
Have You Seen Her (In Progress)
Garbage from the Sky (In Progress)
Man Who Would Be King (In Progress)
Love As I Do (In Progress)
Say Do (In Progress)
You Live On Sunshine (In Progress)
Waiting To Return (In Progress)
Perfect Mistake (In Progress)
Turn My Burdon into a Bridge (In Progress)
Turn On Your Face (In Progress)
Teen Scene (In Progress)
Everything You Do (In Progress)
Tomorrow's Door (In Progress)
5. Deployment and Hosting Instructions
GitHub Pages Setup
Push index.html, songs.json, and the /audio/ directory to the main branch of your repository.
In your repository on GitHub, navigate to Settings > Pages.
Under Build and deployment, select Deploy from a branch, choose main, and select / (root).
Your application will be accessible at:
https://<your-username>.github.io/<repository-name>/
Sharing Read-Only Stand Mode with Performers
To provide bandmates with a clean music stand reader that prevents accidental changes, distribute the URL with the performer query parameter:

https://<your-username>.github.io/<repository-name>/?mode=performer
Adding New Audio Files
Convert audio files to standard .mp3 or .m4a format.
Save the files into the audio/ directory (e.g., audio/sandy-water.mp3).
Commit and push the files to GitHub.
Reference the relative path (audio/sandy-water.mp3) inside songs.json under the song's audios array.
6. Planned Features for SongPile 2.0
SongPile 2.0 introduces an intentional architectural separation between the fast live-performance stage reader and the administrative songwriting workbench. By offloading management workflows to a standalone panel, the primary interface remains focused, lightweight, and clutter-free during performances.

6.1. Simplified Main Page (index.html)
The main screen of SongPile 2.0 will be redesigned around immediate stage utility:

Header Telemetry:
Prominently display active version numbers for both the web app (v2.0.0) and the canonical catalog (songs.json).
Display live last-modified timestamp telemetry for data freshness verification.
Streamlined Repertoire Command Bar:
Clear, uncluttered direct links to core workflows:
SetList Editor link
Add Song action
Browse Audio (/audio/ repository inspector)
Browse Lyrics (fast chord chart finder)
Mode: Performer / Editor unified toggle button (one single click switches between full edit mode and locked, distraction-free stage reader mode).
Standardized Song Cards:
Consistent preview metadata visible across every card: Musical Key, Tempo (BPM), and the first 3 to 10 chords of the progression.
Action controls:
Listen button: Instant inline auditioning of authentic audio files.
+ Set button: One-tap addition of the song into the active gig setlist.
Direct editing navigation: Clicking the Song Title opens the editor directly for that composition.
6.2. The Stompbox Panel (Dedicated Utility Hub)
To prevent navigation bloat on the main page, secondary and administrative utilities are grouped into a dedicated Stompbox Panel designed as its own standalone page/modal (stompbox.html or dedicated sub-view):

Top-Level Navigation: A prominent Stompbox button on the main navigation bar links directly into the panel.
Core Stompbox Functions:
Setlist Editor: Advanced set sequence ordering, total show duration calculation, intermission breaks, and set-building tools.
Theme Switcher: Instant aesthetic toggle between Modern Dark and Vintage PLATO Amber Glow modes.
Snapshot & Sync: Administrative control over the rolling 15-snapshot history, JSON backup downloads, and catalog restores.
Rights Manager: Comprehensive intellectual property tracking to record lyric copyright, musical composition copyright, performing rights organization (PRO) affiliations, and sound recording performance rights where available.
6.3. Strict Catalog Purity in songs.json
Zero Artificial Entries: Total elimination of mock, generated, or placeholder demo seeds (e.g., Browbeaters Waltz).
Authentic Grounding: The catalog strictly comprises verified original compositions authored and composed by Matthew Brandabur, ensuring that every entry corresponds to an actual musical work.
