The PhatNoise sync workflow typically proceeds as described presently.

## File Synchronization

A unison/rsync like synchronization is started between the local music library and the mount point of the `PHTDATA` FAT-32 mount point. At least three different types of sync are possible:

 - Unidirectional from host to `PHTDATA`.
    - Newer files on the host are updated on the remote.
    - Files not found on the guest are presumably deleted.
 - Unidirectional from `PHTDATA` to host.
    - I see absolutely no purpose to this unless you're using the PhatNoise hard drive as your synchronization method across machines.
 - Bidirectional.
    - Newer files are copied so that both the host and the hard drive have the most up-to-date version of all files.
    - Presumably no files are deleted.

For our purposes, we will only consider option one above, unidirectional sync from the host machine to the PhatNoise hard drive.

## CSV "Database" Generation

Common tab-delimited CSV file format, using pipe characters only as an example:

```
/dos/data/${relative_file_path}|${track_title}|${artist}|${album}|${genre}|${duration}|${source_path}|${track_number}|${album_art}
```

These variables will now be explained.

<table>
  <tbody>
    <tr>
      <th><code>relative_file_path</code></th>
      <td>File path to the media file relative to the root of <code>PHTDATA</code>. Lowercase because it's FAT-32.</td>
    </tr>
    <tr>
      <th><code>track_title</code></th>
      <td>The title of the track.</td>
    </tr>
    <tr>
      <th><code>artist</code></th>
      <td>Album artist, artist, or <code>Unknown Artist</code> of the track in that order of preference.</td>
    </tr>
    <tr>
      <th><code>album</code></th>
      <td>Album name or <code>Unknown Album</code> of the track in that order of preference.</td>
    </tr>
    <tr>
      <th><code>genre</code></th>
      <td>Genre name or <code>Unknown Genre</code> in string format of the track in that order of preference.</td>
    </tr>
    <tr>
      <th><code>duration</code></th>
      <td>Integer value of duration in seconds of the given track.</td>
    </tr>
    <tr>
      <th><code>source_path</code></th>
      <td>
        <p>Source path of the media file on the local machine.</p>
        <blockquote>
          <strong>NOTE:</strong> It appears that for all intents and purposes, this is not used, as this entry in the CSV is <em>empty</em> in my database files.
        </blockquote>
      </td>
    </tr>
    <tr>
      <th><code>track_number</code></th>
      <td>The track number.</td>
    </tr>
    <tr>
      <th><code>album_art</code></th>
      <td>
        <p>Presumably a path to album art for each track.</p>
        <blockquote>
          <strong>NOTE:</strong> It is not apparent why a non-graphical interface would want access to cover art for its media files. This value seems to always be set to <code>NotFound.jpg</code> in my databases.
        </blockquote>
      </td>
    </tr>
  </tbody>
</table>

There are four of these tab-delimited CSV databases, `tracks.db`, `artist.db`, `album.db`, and `genre.db`. The only difference between them is the apparent sort order, which is now described.

The character encoding of `tracks.db` is `iso-8859-1` for my local file, which is presumably a default for windows. I hope that UTF-8 will be supported.

> **NOTE:** Apparently PhatNoise no longer uses `artist.db`, `album.db`, and `genre.db`, but whatever, imma generate them anyway.

### `tracks.db` Sort Order

In my local database, this file is sorted by track name, then artist name, then album name, then track number, then presumably by track name.

### `artist.db` Sort Order

In my local database, this file is sorted by artist name, album name, then track number, then presumably by track name.

### `album.db` Sort Order

In my local database, this file is sorted in the same order as `artist.db`. This is presumably so that when seeking between albums, they will be aggregated by their artist.

### `genre.db` Sort Order

In my local database, this file is sorted by genre name. What would be more ideal would be to sort by genre name, then artist name, then album name, then track number, then track name.

## Index Generation

PhatNoise uses signed, little-endian, 32-bit integers in its index files. Index files are presumably used by the PhatNoise system to make seeking between tracks, artists, albums, and genres occur in constant time, ie without having to scan through an arbitrarily long `tracks.db`.

### Tracks Index

An index into `tracks.db` which lives at `tracks.idx`.

The first 4 bytes is a 32-bit signed integer indicating how many tracks there are in `tracks.db`. 

Every subsequent set of 4 bytes is another 32-bit signed integer indicating a position in bytes to seek to in `tracks.db` to extract track information. The first track will obviously be at byte 0, the second track will be immediately adjacent to the newline character at the end of the first line, etc. 

> **NOTE:** A track's ID is its one-based index in this file. Track sixteen would therefore live at 64 bytes into the file (`4 * 16 = 64`), and so on and so forth. In short a track's ID is its location in this file multiplied by 4.

### Artist, Album, and Genre Indexes

Each and every artist, album, and genre has its own series of indexes into `tracks.idx`. These are files named `%d.idx`, and is one based. Therefore, the first artist's index lives in `1.idx`. 

These files live in the following directories on `PHTDATA`:

<dl>
  <dt>Artists</dt>
  <dd><code>Profiles/${profile_name}/Artists/${index}.idx</code></dd>
  <dt>Albums</dt>
  <dd><code>Profiles/${profile_name}/Albums/${index}.idx</code></dd>
  <dt>Genres</dt>
  <dd><code>Profiles/${profile_name}/Genres/${index}.idx</code></dd>
</dl>

The file contents is a series of 32-bit signed integers for each track ID in `tracks.idx`. Please note the track ID above is a simple incrementing positive integer which tells PhatNoise how far to seek into `tracks.idx` to locate the track's byte position in `tracks.db`. Read the note above.

Artist index files seem to be ordered similarly to `artist.db` above, album index files seem to be similarly ordered to `album.db`, and genre index files seem to be similarly ordered to `genre.db`.

### Artist, Album, and Genre Track Number and Alphabet Indexes

A global index is kept for all artists, all albums, and all genres. An alphabet-based index is also similarly kept for all artists, all albums, and all genres.

#### Track Count Indexes

For each profile, in the `Albums`, `Artists`, and `Genres` directory of the current profile, a `num_tracks.db` file exists which details how many tracks each artist, album, and genre contains. The format of this file is that it begins with a 32-bit signed integer with a count of how many artists, albums, and genres there are in total, and then each subsequent set of 4 bytes is another 32-bit signed integer representing how many tracks each _individual_ artist, album, and genre contains.

For example, if there are only four genres, the first four bytes of this file in `Profiles/${profile_name}/Genres/num_tracks.db` will look like `00000004` in hexadecimal. The next four bytes will signify how many tracks exist in the genre file at `1.idx` in the same folder, if there are 256 tracks related to this genre, the value in hex will be `00000100`, and so on.

Track count index files live in the following locations:

<dl>
  <dt>Artists</dt>
  <dd><code>Profiles/${profile_name}/Artists/num_tracks.db</code></dd>
  <dt>Albums</dt>
  <dd><code>Profiles/${profile_name}/Albums/num_tracks.db</code></dd>
  <dt>Genres</dt>
  <dd><code>Profiles/${profile_name}/Genres/num_tracks.db</code></dd>
</dl>

#### Alphabet Indexes

In addition, PhatNoise organizes artists, albums, and genres alphabetically, allowing seeking to the first artist under the letter `Q`, and so on and so forth. Index files are created for each letter of the alphabet in every profile's `Artists`, `Albums`, and `Genres` directories. These files are called `alpha.db`.

This file consists of twenty-six 32-bit signed integers. Each integer is for some reason zero-indexed, so a value of 5 refers to `6.idx` in the same folder. Each integer here should refer to the first artist, album, or genre beginning with the given letter. Therefore, if the first artist under `B` is located at `8.idx`, then the second 32-bit integer in this file should have the hexadecimal value of `00000007`, or `7`, due to the strange zero-based-ness.

These files live in the following locations:

<dl>
  <dt>Artists</dt>
  <dd><code>Profiles/${profile_name}/Artists/alpha.db</code></dd>
  <dt>Albums</dt>
  <dd><code>Profiles/${profile_name}/Albums/alpha.db</code></dd>
  <dt>Genres</dt>
  <dd><code>Profiles/${profile_name}/Genres/alpha.db</code></dd>
</dl>

### Playlist Generation

Playlists are a bit complicated in PhatNoise. For every playlist, the following files at minimum must exist:

 - `Profiles/[^/]+/p\d+\.m3u`: a M3U playlist file.
 - `Profiles/[^/]+/p\d+\.sig`: a silly implementation of RSA signing of an MD5 binary checksum of the M3U file
 - `Profiles/[^/]+/p\d+\.idx`: an ordered listing of track ids for the M3U file referencing `tracks.idx`.

Playlist IDs are zero-based, meaning that `p0.m3u` is the first playlist. It is not clear why the PhatNoise developers mixed zero and one-based counting schemes throughout their codebase.

These files and their structure will be described presently.

#### Playlist M3U Files

These are standard M3U playlist files, localized to the PhatNoise system. An example:

```
# comment
/data/dos/${relative_path}
```

In the example, the line prefixed by a `#` is a comment and is ignored. `${relative_path}` is the path from the root of `PHTDATA` to the media file for the playlist.

#### Playlist Signature Files

These files are a strange implementation of a RSA+MD5 signature scheme that is needlessly complicated. Apparently, playlists will not work unless these signature files are present and valid for each `p${index}.m3u` files at `p${index}.sig`. 

Why the PhatNoise developers decided that only playlists need to be signed is not clear.

#### Playlist Index Files

These files simply map playlist entries in the playlist's M3U file to `tracks.idx`. Each 4 byte block in this file is a signed 32-bit little-endian integer pointing to a track id to look up in `tracks.idx` to then look up in `tracks.db` to allow playback.

### `tracks.dat` Generation

Now that `tracks.db` exists, `tracks.idx` exists, indexes for all artists; albums; and genres exist, and playlist synchronization/generation/signing is complete, it is now necessary to string them all together in the `tracks.dat` file. Each entry in this file can be expressed in the following 32 byte struct composed of eight 32-bit signed integers:

```
struct track_data {
  int playlist;
  int playlist_track;
  int genre;
  int genre_track;
  int artist;
  int artist_track;
  int album;
  int album_track;
};
```

For every track in `tracks.db` and `tracks.idx`, a `track_data` struct will exist in `tracks.dat`. Therefore, bytes 0-31 inclusive will contain data for track ID 1, which exists on the first line of `tracks.db` and exists in bytes 4-7 inclusive in `tracks.idx`. Again, this file similar to the others allows the PhatNoise system to seek in constant time and reduce computational load.

We will now describe in detail what each of the fields in this struct are.

<table>
  <tbody>
    <tr>
      <th><code>playlist</code></th>
      <td>
        <p>The one-based index of the first playlist in which this track appears.</p>
        <blockquote>
          <strong>NOTE:</strong> a value of <code>1</code> will point to the playlist located at <code>Profiles/${profile_name}/p0.idx</code> Confused yet?
        </blockquote>
      </td>
    </tr>
    <tr>
      <th><code>playlist_track</code></th>
      <td>The one-based track id in the aforementioned playlist index file where the track appears.</td>
    </tr>
    <tr>
      <th><code>genre</code></th>
      <td>The one-based index of the genre that this track belongs to.</td>
    </tr>
    <tr>
      <th><code>genre_track</code></th>
      <td>The one-based track id in the genre index file where the track appears.</td>
    </tr>
    <tr>
      <th><code>artist</code></th>
      <td>The one-based index of the artist that this track belongs to.</td>
    </tr>
    <tr>
      <th><code>artist_track</code></th>
      <td>The one-based track id in the artist index file where the track appears.</td>
    </tr>
    <tr>
      <th><code>album</code></th>
      <td>The one-based index of the album that this track belongs to.</td>
    </tr>
    <tr>
      <th><code>album_track</code></th>
      <td>The one-based track id of the album index file where the track appears.</td>
    </tr>
  </tbody>
</table>

In short, if the one-based track ID of the current song is known, `tracks.dat` can be queried to link the current track to a playlist, a position in a playlist, an artist, a position in an artist, an album, a position in an album, a genre, and a position in a genre.

## Voice Prompt Generation

Voice prompts are WAV files that live in the `TTS` directory in the root of the the `PHTDATA` partition. File names are munged to conform with FAT-32 file naming limitations and a few other restrictions.

For instance, the name of an album `Every Breath You Take: The Classics` in my `TTS/` directory comes out as:

```
Every Breath You Take  The Cla.wav
```

The colon has been replaced with a space character, and the character limit has been shortened to thirty characters for the file name, one character for the dot separator, and three characters for the extension (always `wav`). I have verified this character limit in my own TTS folder, which contains some 700 files:

```
$ ls TTS/ | \
      grep -oP '^.*(?=\.wav)' | \
      awk '{print length($0);}' | \
      sort -n | \
      tail -n 1
```

Basically this command lists the `TTS` directory, uses `grep` to only print the file name before `.wav`, uses `awk` to count the amount of bytes in the line`, `sort`s the output numerically, and then fetches the last (and thus, largest) value via `tail -n 1`.


I have seen a script that uses the following transformation to munge the file-name properly:

```
tr '[*/\\?"><|:]' ' '
```

This seems to work well, though it might be overkill. It only appears that colons, forward slashes, and back slashes in path names aren't allowed. My own path names have non-ASCII characters, exclamation points, and more. The following regular expression only matches some non-ASCII characters in my listing:

```
[^-_a-z0-9\.\s'\[\]&,!\(\)]
```

A script I have seen does not seem to truncate the WAV files. I assume that not truncating the names works, but I don't know why PhatNoise Media Manager (which generated my voice prompts) _did_ truncate the file names.

In any case, a file must be generated for each:

 - Album
 - Artist
 - Genre
 - Playlist

and must live in `TTS/${sanitized_name}.wav`.

## Conclusion

In short, the following steps are required to sync a PhatNoise device:

 1. File Synchronization
 1. CSV "Database" Generation of `tracks.db`
 1. Index Generation:
   - global `tracks.idx`
   - per artist indexes
   - per album indexes
   - per genre indexes
 1. Playlist Generation and Signing
 1. `tracks.dat` Generation
 1. Voice Prompt Generation

And _that_ is how PhatNoise syncing works.