# HTML
 * ```'GET'``` ```StaticPagesController#Root```
# API Endpoints
## ```users```
 * ```'GET'``` (some type of user activity page, friends or logged_in only)
 * ```'POST'``` (sign up)
## ```session```
 * ```'POST'``` (log in)
 * ```'DELETE'``` (log out)
## ```artists```
 * ```'GET'```(artist show page)
## ```albums```
 * ```'GET'``` (albums view and playlist view will be similar...)
## ```playlists```
 * ```'GET'``` (albums view and playlist view will be similar...)
 * ```'POST'``` (users can post and update playlists)
 * ```'DELETE'``` (delete a playlist)
 * ```'PATCH'``` (edit a playlist)
## ```follows```
 * ```'POST'``` (users can follow artists or playlists)
 * ```'DELETE'``` (un-follow an artist or playlist) 
## ```friends```
 * ```'POST'``` (users can friend one-another) 
 * ```'DELETE'``` (un-friend another user)