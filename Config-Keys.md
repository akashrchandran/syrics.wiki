_Default values of config are:_
```json
{
    "sp_dc": "",
    "download_path": "downloads",
    "create_folder": true,
    "album_folder_name": "{name} - {artists}",
    "play_folder_name": "{name} - {owner}",
    "file_name": "{track_number}. {name}",
    "synced_lyrics": true,
    "force_download": false,
    "force_synced": false
}
```
------------------------------------------------------------------------------------------------------------------
## Config keys and their description

| Key                  | Defintion                                                                                |
|----------------------|------------------------------------------------------------------------------------------|
| sp_dc                | To authenticate against Spotify and get the lyrics.                                      |
| download_path        | Path to save the generated lrc files.                                                    |
| create_folder        | Should the program create a new folder when downloading album or playlist.               |
| album_folder_name    | Album folder name format, to be used for folders.                                        |
| play_folder_name     | Playlist folder name format, to be used for folders.                                     |
| file_name            | File (LRC) name format, to be used while creating the file.                              |
| synced_lyrics        | Download synced lyrics that is lyrics with timestamp.                                    |
| force_download       | Skips checking if it's already downloaded and available in local storage.                |
| force_synced         | Only download lyrics if they available in synced format in Spotify.                      |