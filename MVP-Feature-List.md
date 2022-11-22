# New account creation, log-in, log-out, and Guest/Demo login
* Users can sign up, login logout.
* users can use a demo login to try the site

* logged in users are directed to the main page which displays their playlists,
Artists they've liked, albums they liked, songs they liked.

#Hosting on Render

#Spotify Features
## Feature 1: A User can choose a Track and listen to it using the music player.

there should be:
* play/pause conditional button,
* next/prev buttons
* scroll bar displaying location within song and the length
* repeat song button
* shuffle queue button

## Feature 2: A User can access an Artists Albums, tracks/songs:

If a User clicks an Artist:
Artist Detail Page lists:
HEADER: 
*Artist Name
*Number of Listens

BODY TOP:
*play button
*follow button
*Popular songs

BODY MID:
*Link to full discography
*pagination of albums

BODY FOOTER:
*media links


##  Feature 3: A User can Play, Edit, and Delete Playlists
A User can READ a Playlist or an Artists songs through albums or tracks to play.

If a user clicks on a playlist:
HEADER:
* it should display the playlist art
* the type of media (playlist)
* the playlist name
* the playlist description
* the name of the creator
* the number of songs on the playlist
* the total time of the playlist

BODY:
* A table with columns:
 - id
 - title
 - album
 - date added
 - (hidden column of if liked)
 - length of track

FOOTER:
* about information and links to socialMedia

ON SCROLL HEADER:
* Header transforms into bar at top of window with a play button and back and forward buttons

A User can CREATE/UPDATE a playlist:
On the "Create a Playlist" page, a user can:

TABLE DISPLAY:HOVER:
*play songs from album
*like a song
*remove from playlist
*edit details
*delete playlist

BODY:
*search all songs to add to the playlist
*add the track/song to the playlist
*go to an album or artist to add a song


## Feature 4:  A User can Like Albums and Tracks/Songs as well as Follow Artists
*when a User likes a song or album, they are added to the Users library
*when a User goes to their library, they can view within their own tabs:
- the Artists they follow
- the albums they liked
- the songs they liked

 *clicking on each redirects to the Playlist, Artist, Album, or Track details Page


