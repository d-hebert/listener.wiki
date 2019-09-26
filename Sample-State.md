```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'djames93',
                artist: true/false,
            }
            2: {
                id: 2,
                username: 'rosenator',
                artist: true/false,
            }
            3: {
                id: 3,
                username: 'patrick214',
                artist: true/false,
            }
        }
        songs: {
            1: {
                id: 1,
                songName: 'Moondance',
                artist: 'Van Morrison',
                albumId: 1,
            }
            2: {
                id: 2,
                songName: 'Peace Piece',
                arist: 'Bill Evans',
                albumId: 2,
            }
        }
        albums: {
            1: {
                id: 1,
                albumTitle: 'Moondance',
                artistId: '12',
            }
            2: {
                id: 2,
                albumTitle: 'Everybody Digs Bill Evans',
                artistId: '52',
            }
        }
        playlists: {
            1: {
                id: 1,
                playlistTitle: 'Late Night Jazz',
                songIds: [2, ...]
            }
            2: {
                id: 2,
                playlistTitle: 'Sunny Morning',
                songIds: [1, ...]
            }
        }
        follows: {
            1: {
                id: 1,
                userId: 1
                playlistId: 2
            }
            2: {
                id: 2,
                userId: 3
                artistId: 1
            }
        }
        friends: {
            1: {
                id: 1,
                userId: 1,
                friendId: 2,
            }
            2: {
                id: 2,
                userId: 3,
                friendId: 1,
            }
        }
        ui: {
            loading: true/false
        }
        errors: {
            login: ["Invalid username or password"]
        }
        session: {
            currentUserId: 2
        }
    }
}
```