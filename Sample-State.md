```js {
  entities: {
    users:{
      1:{
        id: 1
        username: alo172
        sessionToken:314159
        passwordDigest: password12233$
      },

      12:{
        id: 12, 
        username: bob149,
        sessionToken: 951413,
        passwordDigest: starwars7777779%
      },

      31:{
        id: 31, 
        username: billy999,
        sessionToken: 646718,
        passwordDigest: kakarot1919&
      }
    },

    listings:{
      7:{ 
        id: 7,
        ownerId: 1,
        reservedStatus: true
      },

      17:{
        id: 17,
        ownerId: 31,
        reservedStatus: true
      }
    },

    reservations:{
      3:{ 
        Id: 3, 
        listingId: 7,
        reserverId: 12, 
        reservationStatus: true,
        longitude: ,
        latitude: ,
        reservationStart: 09/09/2022,
        ReservationEnd: 09/16/2022
      },

      6:{ 
        Id: 6, 
        listingId: 17,
        reserverId: null, 
        reservationStatus: true,
        longitude: ,
        latitude: ,
        reservationStart: 12/25/2022,
        reservationEnd: 01/02/2022
      }
    },

    reviews:{ 
    


    },
  }

  ui:{
    modal: true/false
  }

  session:{
    id:
  },

  errors: {
    login: ["Incorrect username or password"]
    signup: ["Password does not meet the minimum requirement"]
    form: ["Can not submit with blank field"]
  }

}