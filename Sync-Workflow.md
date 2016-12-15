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