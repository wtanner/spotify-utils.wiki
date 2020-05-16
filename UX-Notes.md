
Read all playlists, take the first one, and add a track to it:
```shell
NEW_TRACK = "spotify:asdf"
PLAYLISTS = playlist ls --access-token $TOKEN --user-id $USER_ID
FIRST_PLAYLIST = head -1 $PLAYLISTS
TRACKS = playlist ls --access-token $TOKEN --user-id $USER_ID --playlist-id $FIRST_PLAYLIST

playlist add --access-token $TOKEN --user-id $USER_ID --playlist-id $FIRST_PLAYLIST $NEW_TRACK
```