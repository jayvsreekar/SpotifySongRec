# SpotifySongRec

SpotifySongRec is a Python script that finds songs similar to a song that you like.
It then makes a private Spotify playlist with those songs.

> [!WARNING]
> This project does not work with new or personal Spotify apps.
> Spotify [restricted the Audio Features and Recommendations endpoints](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) in November 2024.
> It also [removed the endpoint that the script uses to make a playlist](https://developer.spotify.com/documentation/web-api/references/changes/february-2026) in February 2026.

## How it works

1. The script searches Spotify for your song.
2. It reads three audio features of the song: danceability, energy and valence.
3. It asks Spotify for up to 10 songs with similar values.
4. It makes a private playlist, adds the songs, and prints the playlist link.

## Limits

- The script uses the Recommendations and Audio Features endpoints of the Spotify Web API.
  [Spotify restricted these endpoints](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) on 27 November 2024.
  New apps, and most apps in development mode, cannot use them. For those apps, the script stops with an error.
- The script uses the first search result. If the result is a different song, add the name of the artist to your search.

## Requirements

- Python 3
- A Spotify account
- An app in the [Spotify developer dashboard](https://developer.spotify.com/dashboard) that has access to the two endpoints

## Set up

1. Clone the repository:

   ```bash
   git clone https://github.com/jayvsreekar/SpotifySongRec.git
   cd SpotifySongRec
   ```

2. Install Spotipy:

   ```bash
   pip install spotipy
   ```

3. In the settings of your Spotify app, add this redirect URI: `http://127.0.0.1:8888/callback`
4. Set the client ID and the client secret of your app as environment variables:

   ```bash
   export SPOTIPY_CLIENT_ID="your-client-id"
   export SPOTIPY_CLIENT_SECRET="your-client-secret"
   ```

## Use

1. Run the script:

   ```bash
   python playlistlink.py
   ```

2. Enter the name of a song.
3. If a browser window opens, sign in to Spotify and give the app access.
4. Enter your Spotify user ID.
5. Enter a name for the playlist.

## License

This project uses the [MIT License](LICENSE).
