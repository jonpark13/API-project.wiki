Feature list: Songs CRUD, Playlists CRUD, Albums
 
React Components list: 

[API Documentation](https://github.com/jonpark13/API-project/blob/main/backend/README.md)

Redux store: 

Database Schema:
store = {
  session: {},
  songs: {
    allSongs: {
      [songId]: {
        songData,
      }
    },
    singleSong: {
      songData,
      Artist: {
        artistData,
      },
      Album: {},
    },
  },
  playlists: {
    allPlaylists: {
      [playlistId] : {
        playlistData
      },
      optionalOrderedList: [],
    },
    singlePlaylist: {
      playlistData,
      Songs : {
        songsData
      }
    }
  },
  albums: {
    allAlbums:{
      [albumId]: {
        albumDetails
      }
    },
    album: {
      
    }
  }
  songPlayer: {
    currentSong: { songData }
    currentPlaylist: {
      playlistData,
      Songs : {
        songsData
      }
    }
  },
};