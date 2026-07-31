# DiscogsSeek

DiscogsSeek turns Discogs searches, lists and collections into listening playlists built from the videos attached to Discogs releases.

It is a free desktop app for Windows and macOS, designed for digging through a large result set without losing your place, your notes or the records you want to hear again.

[Download for Windows](https://www.sampleseek.co.uk/download/discogsseek/win) · [Download for macOS](https://www.sampleseek.co.uk/download/discogsseek/mac) · [All downloads](https://github.com/SampleSeek/DiscogsSeek-releases/releases)

Once installed, DiscogsSeek can check for and download updates from inside the app.

![A DiscogsSeek playlist with its current record, player controls, filters and cover view](assets/screenshots/main.webp)

## Search Discogs your way

Build a playlist from a Discogs search or bring in something you already use on Discogs.

- Search by keywords, artist, genre, style, format, label and country.
- Choose a decade, a year range, or several specific years. Specific years are checked separately and combined into one playlist.
- Preview the likely size of a search, start with a smaller crate, save criteria as a preset and reuse an existing playlist's search settings.
- Pivot from any result into its artist, label, style, neighbouring year or master release.
- Import a public Discogs list, your collection, wantlist or a collection folder. Public collections belonging to another user can also be imported when that user allows public access.

![A Discogs search using several specific years, with the in-app explanation beside the selected years](assets/screenshots/search-specific-years.webp)

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/search-filters.webp" alt="A precise Discogs search using a year range and multiple genres and styles"></td>
    <td width="50%"><img src="assets/screenshots/discogs-sources.webp" alt="Importing a collection folder from Discogs"></td>
  </tr>
  <tr>
    <td align="center"><sub>Precise catalogue criteria</sub></td>
    <td align="center"><sub>Lists, collections, wantlists and folders</sub></td>
  </tr>
</table>

## Turn the results into a listening session

Each track stays connected to the Discogs record it came from. Play the current filtered and sorted view continuously, switch between playlist, shuffle, unwatched and repeat modes, or use short Crate Dig previews when you want to move quickly.

Playback includes seeking, skip controls, volume, fullscreen video, a mini player and optional skipping of unavailable videos. Reopen the app and you can carry on where you left off. Records without an attached video stay in the playlist so they can be reviewed or repaired later.

![The now-playing view with Discogs context, curation controls and the full transport bar](assets/screenshots/listening-session.webp)

## Curate while you listen

Mark a track as kept or favourite, add it to the queue, write a note, hide it, or switch its watched state without leaving the playlist. Quick filters make those decisions useful straight away.

Choose the dense table, grouped releases or a cover-led view. If the same video appears more than once, every appearance is kept; **Hide duplicates** only changes what is currently shown.

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/cover-view.webp" alt="The cover view with release tracks and bulk actions"></td>
    <td width="50%"><img src="assets/screenshots/track-actions.webp" alt="Track actions for curation, video repair and related Discogs searches"></td>
  </tr>
  <tr>
    <td align="center"><sub>Table, grouped and cover views</sub></td>
    <td align="center"><sub>Track actions and related searches</sub></td>
  </tr>
</table>

## Organise a growing library

Rename and pin playlists, archive finished digs, make an empty copy, or create a new playlist from the same search settings. Deleted playlists go to a recoverable Trash before permanent removal.

Search every playlist by track, artist, release, label, style or year. Playlist insights provide quick filters for artists, labels, genres, styles, countries, years and formats while correctly counting repeated tracks.

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/playlist-management.webp" alt="Playlist controls for renaming, pinning, archiving, copying and moving to Trash"></td>
    <td width="50%"><img src="assets/screenshots/find-across-playlists.webp" alt="A track search across every saved playlist"></td>
  </tr>
  <tr>
    <td align="center"><sub>Playlist management and recoverable Trash</sub></td>
    <td align="center"><sub>Find a track anywhere in the library</sub></td>
  </tr>
</table>

![Playlist insights broken down by the details attached to each Discogs record](assets/screenshots/playlist-insights.webp)

## Refresh and repair without starting over

Check a playlist for new Discogs releases, retry failures, look again for missing videos, refresh the source or rebuild from the beginning. Watched tracks, favourites and notes are retained where the operation allows it, and the update history shows what each run changed.

Checks can run automatically every day or week, with optional notifications. If an attached video disappears or the wrong one was attached, replace it in that playlist, search YouTube, or ask Discogs again.

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/refresh-options.webp" alt="Playlist refresh, missing-video and scheduled-check options"></td>
    <td width="50%"><img src="assets/screenshots/video-repair.webp" alt="Repairing a missing playlist video without changing other playlists"></td>
  </tr>
  <tr>
    <td align="center"><sub>Refresh, rebuild and scheduled checks</sub></td>
    <td align="center"><sub>Repair a video without changing other playlists</sub></td>
  </tr>
</table>

## Export and back up your playlists

Export the complete playlist, the current filtered view or selected rows as CSV or JSON. You can include hidden rows and releases without video, or copy the YouTube links directly.

Connect YouTube if you want DiscogsSeek to create an ordered YouTube playlist from the complete playlist, the current view, selected rows or favourites. Normal playback and file exports do not require a YouTube connection.

Backups keep saved playlists, watched state, favourites and notes together. Restoring a backup adds playlists without replacing playlists already in the library.

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/data-export.webp" alt="Exporting complete, filtered or selected playlist rows as CSV or JSON"></td>
    <td width="50%"><img src="assets/screenshots/youtube-export.webp" alt="Creating an ordered YouTube playlist from DiscogsSeek"></td>
  </tr>
  <tr>
    <td align="center"><sub>CSV, JSON and copied YouTube links</sub></td>
    <td align="center"><sub>Optional YouTube playlist creation</sub></td>
  </tr>
</table>

![Backup and restore controls](assets/screenshots/backups.webp)

## A few Discogs limits worth knowing

DiscogsSeek works with the information available on Discogs, so there are a few practical limits:

- ⚠️ A Discogs search can return up to 10,000 matches. If a search is broader than that, DiscogsSeek explains how to narrow it or start with a smaller crate.
- ⚠️ Several specific years cannot be checked together in one Discogs search. DiscogsSeek checks each selected year separately and combines the results into one playlist.
- ⚠️ Discogs lists can include artist or label pages as well as records. DiscogsSeek brings in the record entries that can form a listening playlist.
- ⚠️ Another user's collection is available only when their Discogs privacy settings make it public.
- ⚠️ Videos come from links attached by Discogs contributors. Some releases have no video, and an attached video can later become unavailable. Those rows remain visible and repairable.

## Your library stays yours

Your playlists, watched tracks, favourites and notes are saved on your computer. Saved playlists remain browsable offline, and Local-only mode prevents online actions when you want the app to stay disconnected.

Your Discogs access details are protected by your computer's secure storage. Connecting YouTube is optional and is only needed when you choose to create a YouTube playlist.

## Getting started

1. Download the latest installer for [Windows](https://www.sampleseek.co.uk/download/discogsseek/win) or [macOS](https://www.sampleseek.co.uk/download/discogsseek/mac).
2. Install and open DiscogsSeek.
3. Connect Discogs from Settings.
4. Create a search playlist or import an existing Discogs source.

For help, email [dan@sampleseek.co.uk](mailto:dan@sampleseek.co.uk) or open an [issue](https://github.com/SampleSeek/DiscogsSeek-releases/issues).

This repository hosts the public downloads and product information for DiscogsSeek.
