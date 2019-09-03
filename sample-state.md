```js

{
  entities: {
    comments: {
      1: {
        id: 1,
        observerId: 2,
        observationId: 2
        body: "cool observation!"
      }
    },
    observations: {
      1: {
        id: 1,
        taxa: "Life",
        observerId: 2,
        photoId: [1],
      },
      2: {
        id: 2,
        taxa: "Canis lupus",
        observerId: 1,
        photoId: [2, 3],
      },
      3: {
        id: 3,
        taxa: "Orcinus orca",
        observerId: 1,
        photoId: [4, 5],
      }
      4: {
        id: 3,
        taxa: "Geospiza",
        observerId: 1,
        photoId: [6],
      }
    },
    users: {
      1: {
        id: 1,
        username: "CharlesDarwin",
        observationIds: [2, 3, 4],
        photoIds: [2, 3, 4, 5, 6],
      },
      2: {
        id: 2,
        username: "MajesticCorgi",
        observationIds: [1],
        photoIds: [1],
      },
    },
    photos: {
      1: {
        id: 1,
        photo: photo1.jpeg,
        observationId: 1,
        observerId: 2,
      },
      2: {
        id: 2,
        oberservationPphoto: photo2.jpeg,
        observationId: 2,
        observerId: 2,
      }
      3: {
        id: 3,
        photo: photo3.jpeg,
        observationId: 2,
        observerId: 2,
      }
      4: {
        id: 4,
        photo: photo4.jpeg,
        observationId: 3,
        observerId: 2,
      }
      5: {
        id: 5,
        photo: photo5.jpeg,
        observationId: 3,
        observerId: 2,
      6: {
        id: 6,
        photo: photo6.jpeg,
        observationId: 4,
        observerId: 2,
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["incorrect username/password combination"],
    observationForm: ["Observation must have a taxa"],
  },
  session: { currentUserId: 8 }
}

```