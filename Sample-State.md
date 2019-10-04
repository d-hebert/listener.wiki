```
{
    entities: {
        users: {
            1: {
                id: 1,
                username: 'djames93',
                friend_ids: [...]
            }
            2: {
                id: 2,
                username: 'rosenator',
                friend_ids: [...]
            }
            3: {
                id: 3,
                username: 'patrick214',
                friend_ids: [...]
            }
        }
        artists: {
            1: {
                id: 1,
                artist_name: 'Van Morrison',
            }
            2: {
                id: 2,
                artist_name: 'Bill Evans',
            }
            3: {
                id: 3,
                artist_name: 'Stevie Wonder',
            }
        }
        songs: {
            1: {
                id: 1,
                songName: 'Moondance',
                artist_id: 1
                albumId: 1,
            }
            2: {
                id: 2,
                songName: 'Peace Piece',
                artist_id: 2
                albumId: 2,
            }
        }
        albums: {
            1: {
                id: 1,
                albumTitle: 'Moondance',
                artistId: '1',
                songIds: [2, ...]
            }
            2: {
                id: 2,
                albumTitle: 'Everybody Digs Bill Evans',
                artistId: '2',
                songIds: [2, ...]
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