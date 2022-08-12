```js {
  entities: {
    users:{
      1:{
        Id: 1
        Username: alo172
        Session_token:314159
        Password_digest: password12233$
      },

      12:{
        id: 12, 
        username: bob149,
        session _token: 951413,
        password_digest: starwars7777779%
      }

      31:{
        id: 31, 
        username: billy999,
        session _token: 646718,
        password_digest: kakarot1919&
      }
    },

    listings:{
      7:{ 
        id: 7,
        owner_id: 1,
        reserved_status: true
      }

      17:{
        id: 17,
        owner_id: 31,
        reserved_status: true
      }
    },

    reservations:{
      3:{ 
        Id: 3, 
        Listing_id: 7,
        Reserver_id: 12, 
        Reservation_status: true,
        longitude: ,
        latitude: ,
        Reservation_start: 09/09/2022,
        Reservation_end: 09/16/2022
      },

      6:{ 
        Id: 6, 
        Listing_id: 17,
        Reserver_id: null, 
        Reservation_status: true,
        longitude: ,
        latitude: ,
        Reservation_start: 12/25/2022,
        Reservation_end: 01/02/2022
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

}```