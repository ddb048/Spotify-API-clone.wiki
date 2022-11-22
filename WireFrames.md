# SignUp
* Front End validation required for Sign Up.  Conditional Rendering of FrontEnd/BackEnd Validation at each error Validation

![Sign_upErrorHandlingWireFrame](https://user-images.githubusercontent.com/106298312/203413746-d85954d0-710b-4422-9069-baaf04bea5a8.png)

# LogIn
* Demo Buttons will be pseudonymned as alternate login methods
* localStorage to remember User Login Data
![Login_-_Spotify](https://user-images.githubusercontent.com/106298312/203413998-75d7bd5c-bcbd-4f69-8e0f-c151e40bf5c7.png)

# Context Components
## custom context menu on right click
![CustomContextMenuWireframe](https://user-images.githubusercontent.com/106298312/203414140-78208da9-10cc-4ceb-bafe-9f2154669686.png)

## elipsis dropdown menu
![elipsisNexttoLikeHeart](https://user-images.githubusercontent.com/106298312/203414460-ea61d19a-9180-4b87-bb84-c79aec532e68.png)

## recommendations modal - future feature to be implemented with recommendations
![recommendationsModal](https://user-images.githubusercontent.com/106298312/203414496-8cffadde-bcbb-4402-89e7-c97ee406e76f.png)


# Main Page
![MainUserInterfaceWireframe](https://user-images.githubusercontent.com/106298312/203414613-73b3d9cc-15b2-4a18-b8b9-096f91a35417.png)
### absolute lefthand sidebar
 - logo
 - feature menu
 - Current Users playlists
### absolute footer
 * left side has current track information:
 - like button
 - expand to single track detail page button

### center playfeature
 - bottom display bar of song progression
 - time since song started
 - full time of the song
 - Play/Pause Button
 - shuffle button
 - previous track button
 - next track button

### right side
* queue button 
* volume mute button(toggles based on if there is volume)
* slider to control volume output
* full screen for audio playback button

# Queue Page
![Cursor_and_Spotify_–_Play_Queue_🔊](https://user-images.githubusercontent.com/106298312/203431501-3ad2624d-7e0d-4859-a83d-59800f9a1a1d.png)

* Now Playing Div displays current track being played on media player
* displays record Image, Name, Artist, title in the middle section and play time at the right side

* Queue main body displays all tracks in order they will be played
* clear queue button clears full queue of all tracks
* on right click, a user can delete a single track from the queue.
* on right click, a user can add a track to the top of the queue.
* once a track finishes playing, it will go to the bottom of the queue.
if a user presses the play previous button, it will play the song from the bottom of the queue.

# Details Page
![Cursor_and_Spotify_–_Housewerk](https://user-images.githubusercontent.com/106298312/203440315-8bfdca85-d478-496d-8a73-e98b09adc732.png)
* Each Details Page has three components:

## Header
* image div
* Info child div contains type of media: Playlist>Artist>Album>Track
* Name of media child div
* description child div

## Header on scroll
* shrinks to hold play button and media title

## Body
* Top div containing a Play button which, when clicked:
 * clears the queue
 * adds the detail information to the queue in the order displayed on the detail page
 * begins playing the queue
* Like button if an album or track
* follow button if an artist
* ellipsis button for side menu

* table displaying records for the media type
* if the record is currently playing in the queue, the table number is replaced with a graphic of changing audio bars
* If the record is currently playing in the queue, the title turns green

## Footer
* displays developers medialinks





