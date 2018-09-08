```js
{
  entities: {
    business: {
      1: {
        id: 1,
        name: "Chipotle",
        address: "28 W 40th St",
        zipCode: 10018,
        phoneNumber: '(212) 302-0650',
        state: "NY",
        city: "New York",
        stars: 4,
        review_count: 2,
        ownerId: null,
        hours: "
        Mon	10:45 am - 11:00 pm Tue	10:45 am - 11:00 pm Wed	10:45 am - 11:00 pm	Thu	10:45 am - 11:00 pm Fri	10:45 am - 11:00 pm Sat	10:45 am - 11:00 pm Sun	10:45 am - 11:00 pm"

      },
      2: {
        id: 2,
        name: "Shake Shack",
        address: "1 Old Fulton St",
        zipCode: 11201,
        phoneNumber: '(347) 435-2676',
        state: "NY",
        city: "Brooklyn",
        stars: 3.5,
        review_count: 2,
        ownerId: null,
        hours: "
        Mon	9:45 am - 9:00 pm Tue	9:45 am - 9:00 pm Wed	9:45 am - 9:00 pm	Thu	9:45 am - 9:00 pm Fri	9:45 am - 9:00 pm Sat	9:45 am - 9:00 pm Sun	9:45 am - 9:00 pm"
      },
      3: {
        id: 3,
        name: "App Academy",
        address: "22 W 38th St",
        zipCode: 10018,
        phoneNumber: '(415) 935-3408',
        state: "NY",
        city: "Manhattan",
        stars: 4.5,
        review_count: 2,
        hours: "
        Mon	9:00 am - 6:00 pm Tue	9:00 am - 6:00 pm Wed	9:00 am - 6:00 pm	Thu	9:00 am - 6:00 pm Fri	9:00 am - 6:00 pm Sat	9:00 am - 6:00 pm Sun	9:00 am - 6:00 pm"
      }
    },
    users: {
      1: {
        id: 1,
        username: "king_james",
        reviewCount: 2
      },
      2: {
        id: 2,
        username: "spaceman_101",
        reviewCount: 2
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        businessId: 1,
        body: "Chipotle all day everyday!!!!",
      },
      2: {
        id: 2,
        userId: 2,
        businessId: 3,
        body: "App Academy is the best place bootcamp out there.",
      },
      3: {
        id: 3,
        userId: 1,
        businessId: 2,
        body: "The cashier did a very bad job today",
      }
    },
    photos: {
      1: {
        id: 1,
        userId: 1,
        businessId: 1
      },
      2: {
        id: 2,
        userId: 2,
        businessId: 3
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
}
```