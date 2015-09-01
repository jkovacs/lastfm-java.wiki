## Introduction

The API includes support for tuning into Last.fm radio stations. Before you start using the radio API please be aware that you can only stream to users with a paid subscription account (or alternatively have a special API key) and that streaming to mobile devices is not allowed. For more information please consult the official documentation.

## API Usage
To use the radio API first call the `Radio#tune()` method, which will tune into a specific radio station and returns a corresponding Radio instance. Then use `Radio#getPlaylist()` to obtain a playlist. Playlists contain track information, including the URL to an mp3 file to stream. Note that these playlists only contain a small number of tracks, so you may have to call `getPlaylist()` multiple times.

## Code Example
        Session session = Authenticator.getMobileSession(user, password, key, secret); // authenticate user
        Radio radio = Radio.tune(Radio.RadioStation.similarArtists("Depeche Mode"), session); // tune into station
        System.out.println("name: "+ radio.getStationName()); // prints out the station name (in this case: "Depeche Mode Radio")
        Playlist playlist = radio.getPlaylist(); // retrieve the playlist
        for (Track track : playlist.getTracks()) {
                System.out.printf("%s - %s: %s%n", track.getArtist(), track.getName(), track.getLocation());
        }
Note: This API does not cover mp3 playback, it only manages tuning into radio stations and retrieving playlists and the URLs of mp3 files. For mp3 decoding and playback support you will need another third party library, for example JLayer.

## Scrobbling Radio Songs
You can scrobble songs that you stream from a radio station just like any other track. For general information about scrobbling songs please refer to the [[Scrobbling]] wiki page.

Additionally the ScrobbleData object contains a property named `streamId`. The `streamId` is available for each Track that has been obtained via `Playlist#getTracks` by calling `track.getLastFmInfo("streamid")`.
