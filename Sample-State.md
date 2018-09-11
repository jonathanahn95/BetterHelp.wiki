# Sample State

```js
{
  entities: {
    business: {
      1: {
        id: 1,
        ownerId: "",
        name: "Chipotle",
        address: "28 W 40th St",
        hours: "
        Mon	10:45 am - 11:00 pm Tue	10:45 am - 11:00 pm Wed	10:45 am - 11:00 pm	Thu	10:45 am - 11:00 pm Fri	10:45 am - 11:00 pm Sat	10:45 am - 11:00 pm Sun	10:45 am - 11:00 pm"
        phoneNumber: '(212) 302-0650',
        website: 'https://www.chipotle.com/',
        city: "New York",
        state: "NY",
        zipCode: 10018,
        businessCategoryId: 1,
        latitude: 13.7,
        longitude: 20.4,
        reviews: {
          1: {
            id: 1,
            user_id: 1,
            rating: 4,
            business_id: 1,
            body: "Chipotle all day everyday!!!!",
          }
        }
      },
      2: {
        id: 1,
        ownerId: "",
        name: "Shake Shack",
        address: "1 Old Fulton St",
        hours: "
        Mon	9:45 am - 9:00 pm Tue	9:45 am - 9:00 pm Wed	9:45 am - 9:00 pm	Thu	9:45 am - 9:00 pm Fri	9:45 am - 9:00 pm Sat	9:45 am - 9:00 pm Sun	9:45 am - 9:00 pm"
        phoneNumber: '(347) 435-2676',
        website: 'https://www.shake-shack.com/',
        city: "Brooklyn",
        state: "NY",
        zipCode: 11201,
        businessCategoryId: 1,
        latitude: 20.7,
        longitude: 20.0,
        reviews: {
          2: {
            id: 2,
            user_id: 2,
            rating: 5,
            business_id: 3,
            body: "App Academy is the best place bootcamp out there.",
          }
        }
      },
      3: {
        id: 1,
        ownerId: "",
        name: "App Academy",
        address: "22 W 38th St",
        hours: "
        Mon	9:00 am - 6:00 pm Tue	9:00 am - 6:00 pm Wed	9:00 am - 6:00 pm	Thu	9:00 am - 6:00 pm Fri	9:00 am - 6:00 pm Sat	9:00 am - 6:00 pm Sun	9:00 am - 6:00 pm"
        phoneNumber: '(415) 935-3408',
        website: 'https://www.app-academy.io/',
        city: "Manhttan",
        state: "NY",
        zipCode: 10018,
        businessCategoryId: 2,
        latitude: 45.7,
        longitude: 30.8,
        reviews: {
        3: {
          id: 3,
          user_id: 1,
          rating: 2,
          business_id: 2,
          body: "The cashier did a very bad job today",
        }
      }
    },
    users: {
      1: {
        id: 1,
        fname: "Lebron",
        lname: "James",
        email: "kingjames@gmail.com",
        zipCode: 13364,
        birthday: "12/30/1985",
      },
      2: {
        id: 2,
        fname: "Bob",
        lname: "Wade",
        email: "bobwade@gmail.com",
        zipCode: 10018,
        birthday: "06/21/2000",
      }
    },
    business_category: {
      1: {
        id: 1,
        category: "Restaurant",
      },
      2: {
        id: 2,
        category: "Bootcamp",
      }
    },
    photos: {
      1: {
        id: 1,
        user_id: 1,
        business_id: 1,
      },
      2: {
        id: 2,
        user_id: 2,
        business_id: 3,
      }
    }
  },
  ui: {
   loading: true/false
  },
  errors: {
    login: ["Incorrect username/password"],
    reviews: ["Body cannot be blank"],
  },
  session: { currentUserId: 25 }
/// have a businessId array to keep track of the search results
}
```
