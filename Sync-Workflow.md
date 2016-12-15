The PhatNoise sync workflow typically proceeds as described presently.

### File Synchronization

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

### CSV "Database" Generation

Common tab-delimited CSV file format, using pipe characters only as an example:

```
/dos/data/${relative_file_path}|${track_title}|${artist}|${album}|${genre}|${duration}|${source_path}|${track_number}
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
      <td>Album artist, artist, or <code>Unknown Artist</code> in that order of preference.</td>
    </tr>
  </tbody>
</table>