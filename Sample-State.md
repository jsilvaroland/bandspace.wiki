```Javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "formVfunction",
        email: "efficient.systern@gmail.com",
        isArtist: true,
        createdAlbumIds: [1, 4],
        createdSinglesIds: []
      },
      2: {
        id: 2,
        username: "hamneugene",
        email: "hamncheese@gmail.com",
        isArtist: true,
        createdAlbumIds: [2],
        createdSinglesIds: [12]
      },
      3: {
        id: 3,
        username: "mamamia2000",
        email: "coolhandluke7@gmail.com",
        isArtist: true,
        createdAlbumIds: [3],
        createdSinglesIds: []
      }
    },
    albums: {
      1: {
        id: 1,
        title: "Decision",
        description: null,
        credits: null,
        artistId: 1,
        trackIds: [1, 2, 3, 4]
      },
      2: {
        id: 2,
        title: "Understanding Creation",
        description: null,
        credits: null,
        artistId: 2,
        trackIds: [5, 6]
      },
      3: {
        id: 3,
        title: "More Than Five Senses",
        description: null,
        credits: null,
        artistId: 3,
        trackIds: [7, 8, 9]
      },
      4: {
        id: 4,
        title: "growing tenderness",
        description: null,
        credits: null,
        artistId: 1,
        trackIds: [10, 11]
      }
    },
    tracks: {
      1: {
        id: 1,
        title: "Detection",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 1,
        artistId: 1
      },
      2: {
        id: 2,
        title: "Act Quick",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 1,
        artistId: 1
      },
      3: {
        id: 3,
        title: "Need2Lead",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 1,
        artistId: 1
      },
      4: {
        id: 4,
        title: "Budding Warmth",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 1,
        artistId: 1
      },
      5: {
        id: 5,
        title: "Possibility",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 2,
        artistId: 2,
      },
      6: {
        id: 6,
        title: "Discover the Universe",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 2,
        artistId: 2,
      },
      7: {
        id: 7,
        title: "Ever Present",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 3,
        artistId: 3
      },
      8: {
        id: 8,
        title: "Bump This Tune",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 3,
        artistId: 3
      },
      9: {
        id: 9,
        title: "Stable",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 3,
        artistId: 3
      },
      10: {
        id: 10,
        title: "art express",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 4,
        artistId: 1
      },
      11: {
        id: 11,
        title: "open up!",
        description: null,
        credits: null,
        lyrics: null,
        albumId: 4,
        artistId: 1
      },
      12: {
        id: 12,
        title: "Independent",
        description: null,
        credits: null,
        lyrics: null,
        albumId: null,
        artistId: 2
      }
    }
  },
  ui: {
    loading: false,
    darkMode: false
  },
  errors: {
    session: ["We didn't recognize that username. Please try again.", "Incorrect password. Please try again."]
  },
  session: { id: 1 }
}