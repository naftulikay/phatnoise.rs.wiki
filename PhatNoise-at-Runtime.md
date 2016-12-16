## How Does PhatNoise Work at Runtime?

Say a playlist is playing.

This playlist's index is 7, meaning that it is the eighth playlist, and its index file lives at 
`Profiles/${profile_name}/p7.idx`. The first track has just finished, so PhatNoise needs to play the next track in the 
playlist. 

PhatNoise reads bytes 4-7 inclusive from `p7.idx` as a four-byte 32-bit little-endian signed integer which contains a 
one-based "track ID."

PhatNoise now opens `/tracks.idx` and seeks to this track ID via `track_id * 4`. It reads four bytes as a 32-bit 
little-endian signed integer and this value tells it what byte to seek to in `tracks.db`. It seeks to this position in 
`tracks.db` and reads up to the end of the line, parsing track information.

If, while the song is playing, I select "albums" from PhatNoise, how does it figure out which album the current song is 
part of? 

This is where `tracks.dat` comes into play. By seeking in this file by `(track_id - 1) * 32`, PhatNoise can get a 
`track_data` struct which contains ids linking the track to a playlist/album/artist/genre. It can then use the extracted 
album ID to map it to a voice prompt, announce what is playing, and load the album's index file to set the play queue to 
its contents and continue playing the current song, queuing up the next song in the album next.