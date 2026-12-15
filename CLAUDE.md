# Revive the Music: project rules

Product: YouTube-embed-only music video platform. Staff-picked channels first, then paid Host channels. Watching every channel is always free and never gated.

Plans: Viewer (free, 10 favorites), Viewer Plus (unlimited favorites, sync, friends, viewer skins), Host (create/curate channels, trim, VJ notes, scheduling, skins, stats). Prices: Viewer Plus $6.66 a month, Host $13.13 a month.

## YouTube policy constraints (do not break)
- Never charge for or gate watching an embedded video (III.F.3).
- No ads or sponsorships on or inside the player without written approval (III.G.1.c).
- No background playback (III.I.9): audio must stop when the app is closed or the screen is off. Allowed: optional screen wake lock (keep screen on) and the player's own picture-in-picture.
- No overlays, frames, scanlines or tints in front of any part of the player. Skins decorate only the area around it.
- Player at least 200x200 (480x270 recommended), one autoplaying player per screen.
- Do not modify or block ads or player functions. No background playback.
- Keep titles and thumbnails unmodified. API data other than IDs must be refreshed or deleted within 30 days.
- Use the YouTube IFrame Player API and Data API v3 (search costs 100 quota units; videos/playlists cost 1).

## Design
Dark theme from the banner: near-black brown ground, blue (#1747E6) highlights for important info, no waveform. Skins (every one has CH up/down and VOL controls on the TV body, never over the video): Basement (default). Signature: Revive the Music (brick wall, chrome knobs, blue and purple glow). 70s portable (modeled on a real lime-green 1970s Solid State set: shell, cream bezel with chrome trim, side control panel with grille; the panel drops below the screen on phones): Solid state green, Harvest orange, Powder blue, Cherry red. Vintage: Wood console, Orange portable, Space pod, Neon arcade, Silver tube, Black and white. Neon: Synthwave, Cyber cyan, Laser green, Vaporwave, Pinball gold, Blacklight. Modern: Glass edge.

## Video intros (Host)
Headbangers Ball style: a host attaches a short intro clip to any video. The intro is the host's own YouTube upload (unlisted works), pasted as a link, and plays first in the same single player, then the video. Never two players at once, never over the video, no sponsorship in intros without YouTube approval (III.G.1.c). Do not host or transcode intro files ourselves.

## Next steps
0. Playlist import: with a YouTube Data API key, playlistItems.list (1 quota unit per page of 50) turns a public or unlisted playlist into channel items. A private playlist needs Google sign-in (OAuth, youtube.readonly scope) so users can pick their own. Store video IDs only and refresh other API data within 30 days.
1. Split public/index.html into HTML, CSS and JS files.
2. Replace mock channel data with a backend (accounts, channels, playlists).
3. Wire the YouTube IFrame Player API (volume, channel flip, trim start/end).
4. Add CH and VOL buttons on the TV body (the earlier attempt was rejected as messy; ask for the layout first).
5. Check domain, app name and trademark for "Revive the Music".

## Logo
`public/rtm-logo.png` is the Revive the Music wordmark (white outline, blue heartbeat line and plug), cut out of the brick-wall banner with a transparent background (also embedded in index.html as WebP). It replaces the old red vinyl shield (`public/rtm-shield.png`, no longer used). It shows in the idle player (no video playing) and small in the control bar, never over a playing video.

Hosts choose a channel name, a short description (max 140 characters) and upload a logo (PNG, JPG, WebP or GIF, max 10 MB, center-cropped square to 256px) on the sign-up page when Host is selected, and can change both later in the "Channel name and logo" card under the player on the Host plan. They show in the channel header above the player, never on the video. The preview keeps them in memory only; the real app stores the logo as a file.

Programming flow (Host): 1) add links to songs or playlists, 2) drag the handle on each video to arrange (arrow keys also work on the handle), 3) GO LIVE (red button, END BROADCAST to stop). Shuffle order reshuffles the lineup once; Shuffle on air plays in random order each pass. Going live never gates watching, every channel stays free to watch. The preview broadcasts nothing and saves nothing.
Viewer shuffle: every TV has a Shuffle button in the control bar (free on every plan). It randomizes the Up next order for that viewer. It is separate from the host's Shuffle on air.
Up next editing (Host only): an "Edit order" button beside "Up next on this channel" turns the list into an editable lineup (drag the handle or tap the arrows). It edits the same lineup as the Curate list. Viewers cannot reorder; their Shuffle only changes their own view.
Design system: the sign-up page and the app chrome (programming page, guide, plans, cards) share one look: brand blue #1747E6 with violet #A64DFF (blue-to-purple gradients on primary buttons, selected states and card top edges), Anton (Google Fonts, closest match to the logo lettering) in uppercase for titles. TV cabinets keep their own skin colors. The red GO LIVE button stays red.

Chat rooms: a "Chat rooms" card sits under Up next on every plan. Rooms: "This channel" (a live room that follows the current channel) plus genre rooms (Metal, Black Metal, Hardcore, Classic Rock, Punk Rock, Grunge, Reggae, Disco, Jazz, Hip-Hop). Everyone can read and post on every plan. Chat never sits over the player and never gates watching. Rules in the UI: 280 characters, 2 second post gap, Report on others' messages, Delete on your own. Hosts see Remove on every message in their channel's room and a Slow mode toggle (10 seconds for others). The preview is simulated and in memory only (seeded messages, a fake poster every 14-26 seconds, nothing sent or saved). The real app needs a backend with accounts, moderation, rate limits and reporting.

Pages (3): Sign Up, Program (Host only: player, Up next showing 2, the four steps, chat under Up next; no channel guide) and On Air (what viewers see: player, Up next showing 4, Channel Guide showing 5 channels at a time, chat). Viewer and Viewer Plus only have On Air. Host gets a Program / On Air switch under the banner. The "ON AIR" title animates from the brand colors to on-air red.
Preview tabs (Viewer, Viewer Plus, Host, Back to sign up) and the plan note sit on the banner backdrop, in the corners clear of the logo. They are preview-only and go away in the real app.
Try another plan: free Viewer users see "Preview Viewer Plus" and "Preview Host" buttons on the Plans cards. A ribbon says "Previewing ... Nothing is charged or saved" with Back to Viewer plan and a Get button. Host has no Plans section (already on the plan).
Staff channels (5): 01 Revive the Music, 02 Classic not Classy, 03 Grooves of Chaos, 04 Hardcore Lives, 05 Good-time Punks. Names, order and VJ notes are set. Their lineups start empty; the real videos are waiting on links from the owner (search results are not reliable enough for IDs). The guide shows all 5 at once.
Expand (Program page): only step 2, Arrange lineup, can expand. An "Expand" button in its header opens the card as a panel filling the app window (it does not use the browser full screen, and there are no left/right dock options). A large blue-to-violet glowing "Save & Close" button (shows a brief "Lineup saved" note; the preview keeps changes in memory only) (Anton lettering, same look as the page) and the A- / A+ size controls stay pinned in a sticky header while the list scrolls; Esc also closes it. The rest of the Program page has no expand.
Open question: the owner asked for a 20-channel cap on the free plan. That would gate watching behind payment (III.F.3), so it was not built. Offered instead: raise free favorites to 20.
Recommended gear: a "Recommended gear" button beside the Record intros title opens a placeholder panel (camera, microphone, lighting, stand: coming soon). Real picks come from the owner later.
Sign-up headline motion: the kicker and four lines arrive one by one (blur and slide in), then loop quietly: the FREE line and the VJ line shimmer, "Style your channel." glows violet, and "Flip channels." glitches like a channel change every 7 seconds. Static with reduced motion.
Sign-up kicker ("Videos curated for you and by you") uses the exact same font size and letter spacing as the four headline lines at every width.
Staff channels no longer have sample videos: every lineup starts empty ("No videos yet" in step 2, "No videos yet / This channel is being programmed" on the player and guide) until the owner adds real links. Saved lineups drop any leftover placeholder entries on load.
Expanded Arrange lineup scales everything (titles, rows, thumbnails, buttons, header) with A- / A+ controls from 100% to 250% (also + and - keys). Default 150% on desktop, 100% on phones; the choice is remembered on that device. The Intro button shows in the expanded view even on phones.
Arrange lineup on the Program page is compact: the list is a scrolling window about 236px tall with a "N videos. Scroll this list, or tap Expand" note; the full-length list and the longer instructions appear only in the expanded view.
Programming staff channels (preview): Joseph adds the real videos himself in the Program page. Lineups auto-save per device in localStorage (`rtm_lineups_v1`, video IDs and the host's own fields only) and reload next visit. Under step 1, "Copy all lineups" exports every channel as text (one line per video: link | title | artist | start/end | VJ note | intro) so Claude can bake them in as the real defaults; "Clear all lineups" (tap twice) empties every channel. Host only. A real backend replaces this later.
Lineup order: videos a host adds are inserted before the first placeholder (sample) video, so real videos stay at the top in the order added (1, 2, 3...) and the samples sink below. Saved lineups from before this were migrated once per channel.
Go Live confirmation (Host): tapping GO LIVE does not broadcast right away. An inline confirm box in the Go Live card asks "Go on air with CH nn Name? N videos will play in your order. Every viewer can watch it free." with "Yes, go on air" / "Not yet". After Yes, a prompt asks "Want to watch it the way your viewers see it?" with "Watch On Air" (switches to the On Air page) or "Stay here". Inline, never over the player. END BROADCAST needs no confirmation.
Broadcast (Host, GO LIVE): confirming Go on air starts the lineup in the one player (video 1, then each next video when one ends, looping at the end; Shuffle on air reshuffles each pass). Intros play first (host's YouTube clip or recorded clip), then the video. A video that errors (embedding off) is skipped. A playlist item plays through YouTube's own playlist player and the broadcast moves on only if it stops for 4 seconds. END BROADCAST stops advancing (the current video keeps playing). Preview only: nothing is sent to viewers, and the Claude app cannot play YouTube at all, so test on the live site.
Channel logo box (Host, Program page header): the box left of the channel name says "Add logo" and is clickable (also Enter/Space): it opens the file picker for the logo (same rules as the Channel name and logo card). Channel name, description and logo auto-save per device (localStorage `rtm_me_v1`, logo as a small data image) and reload next visit.
Chat look (picked "D"): room tabs are underlined Anton text (selected has a violet underline), messages are bubbles (others left in a soft light bubble, yours right in the skin's accent color), names and times sit above each bubble, Report/Delete/Remove sit under it, and the input and Send are pill-shaped. It follows the chosen skin through its variables. Same rooms, rules and Host tools as before.
