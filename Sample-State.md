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
        artistId: 1,
        trackIds: [1, 2, 3, 4]
      },
      2: {
        id: 2,
        title: "Understanding Creation",
        artistId: 2,
        trackIds: [5, 6]
      },
      3: {
        id: 3,
        title: "More Than Five Senses",
        artistId: 3,
        trackIds: [7, 8, 9]
      },
      4: {
        id: 4,
        title: "growing tenderness",
        artistId: 1,
        trackIds: [10, 11]
      }
    },
    tracks: {
      1: {
        id: 1,
        title: "Detection",
        albumId: 1,
        artistId: 1
      },
      2: {
        id: 2,
        title: "Act Quick",
        albumId: 1,
        artistId: 1
      },
      3: {
        id: 3,
        title: "Need2Lead",
        albumId: 1,
        artistId: 1
      },
      4: {
        id: 4,
        title: "Budding Warmth",
        albumId: 1,
        artistId: 1
      },
      5: {
        id: 5,
        title: "Possibility",
        albumId: 2,
        artistId: 2,
      },
      6: {
        id: 6,
        title: "Discover the Universe",
        albumId: 2,
        artistId: 2,
      },
      7: {
        id: 7,
        title: "Ever Present",
        albumId: 3,
        artistId: 3
      },
      8: {
        id: 8,
        title: "Bump This Tune",
        albumId: 3,
        artistId: 3
      },
      9: {
        id: 9,
        title: "Stable",
        albumId: 3,
        artistId: 3
      },
      10: {
        id: 10,
        title: "art express",
        albumId: 4,
        artistId: 1
      },
      11: {
        id: 11,
        title: "open up!",
        albumId: 4,
        artistId: 1
      },
      12: {
        id: 12,
        title: "Independent",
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