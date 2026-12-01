# How to let buyers preview a sound effects pack

People will not pay for sounds they cannot hear. Here is how to put a preview on your store page, from a single reel to a player where buyers pick each clip.

## Why it is a problem

A sound pack is a ZIP of files. A store page shows text and pictures, so a buyer cannot hear anything until after paying. On itch.io there is no built-in audio player for project pages; a creator asked for one in [this 2024 forum post](https://itch.io/t/4194541/built-in-audio-streamingplayer-for-project-pages), which notes that "we rely on external platforms like SoundCloud and YouTube". So the preview has to come from you.

## Fix 1, free: one preview reel

1. Import the clips you want to show into Audacity as separate tracks, in the order you want.
2. Select them and use Tracks > Align Tracks > Align End to End. Each track starts where the one above it ends ([manual](https://manual.audacityteam.org/man/tracks_menu_align_tracks.html)).
3. File > Export Audio and pick MP3 ([manual](https://manual.audacityteam.org/man/file_export_dialog.html)). MP3 files start with a short silence from encoder delay ([manual](https://manual.audacityteam.org/man/mp3_export_options.html)), so do not use the reel to judge timing.

Upload the reel as an extra free download, or host it as in Fix 2. It is quick, but a buyer cannot jump to "door creak" in a reel of 80 sounds.

## Fix 2, free: a SoundCloud embed on your itch.io page

1. Upload the reel, or a playlist of single clips, to SoundCloud.
2. Click Share under the waveform, open the Embed tab and copy the code ([SoundCloud help](https://help.soundcloud.com/hc/en-us/articles/115003453587-Embedding-a-track-or-playlist)). The track's Permissions tab must allow "Display embed code".
3. Paste the code into your page description.

One catch on itch.io: since May 2023, "All iframes, with the exception of itch.io embeds, are now click-to-activate within project's description" ([itch.io announcement](https://itch.io/post/7831593/view-in-topic)). Staff later confirmed that this cannot be turned off ([thread](https://itch.io/t/4552042/how-to-remove-click-to-activate-embed)). Buyers see a box to click before the player loads, so say so in the text above it.

## Fix 3, free: your own HTML player on itch.io

itch.io runs uploaded HTML in the page. A ZIP needs an `index.html`, at most 1,000 files and 500 MB unpacked. HTML projects take payments only as donations, so one layout is a free preview page that links to the paid pack ([itch.io HTML5 docs](https://itch.io/docs/creators/html5)). You need a player page to upload, which you would write yourself or take from an open source player.

## Fix 4, paid: build the player from your clips

I make [Sound Pack Preview Builder](https://bhoz4.itch.io/sound-pack-preview?utm_source=github&utm_medium=guide&utm_campaign=sound-pack-audio-preview-for-buyers) ($9). You load WAV, MP3 or Ogg clips, label and group them, tick the ones to publish and audition them. It exports a ZIP with an `index.html` player where buyers search, filter by group and click a clip to hear it. Only the clips you ticked go in. That ZIP is the player page Fix 3 needs.

> It does not host anything: you upload the player yourself. It shows the total size of the ticked clips before export, so keep the itch.io limits above in mind. It runs in a current desktop browser. Treat every clip in the player as public, and only publish audio you have permission to share.

[Try the free demo in your browser](https://bhoz4-tools.pages.dev/try/sound-pack-preview/). It runs on the built-in sample or your own files, and nothing is uploaded. It reads up to 5 of your own clips. Export is in the full version.

## Which one to use

- Small pack, a handful of sounds: Fix 1.
- You already use SoundCloud and accept the click-to-load box: Fix 2.
- Large pack where buyers want to find one sound: Fix 3 with your own player, or Fix 4 to build it from the clips.

---

Written by the maker of Sound Pack Preview Builder. The tool was built with an AI coding assistant. Audacity, SoundCloud and itch.io belong to their owners; this site is not affiliated with any of them.
