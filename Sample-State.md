```js
{
  entities: {
    business: {
      1: {
        id: 1,
        name: "Chipotle",
        address: "28 W 40th St",
        zip_code: 10018,
        phone_number: '(212) 302-0650',
        state: "NY",
        city: "New York",
        stars: 4,
        review_count: 2,
        owner_id: null,
        hours: "
        Mon	10:45 am - 11:00 pm Tue	10:45 am - 11:00 pm Wed	10:45 am - 11:00 pm	Thu	10:45 am - 11:00 pm Fri	10:45 am - 11:00 pm Sat	10:45 am - 11:00 pm Sun	10:45 am - 11:00 pm"

      },
      2: {
        id: 2,
        name: "Shake Shack",
        address: "1 Old Fulton St",
        zip_code: 11201,
        phone_number: '(347) 435-2676',
        state: "NY",
        city: "Brooklyn",
        stars: 3.5,
        review_count: 2,
        owner_id: null,
        hours: "
        Mon	9:45 am - 9:00 pm Tue	9:45 am - 9:00 pm Wed	9:45 am - 9:00 pm	Thu	9:45 am - 9:00 pm Fri	9:45 am - 9:00 pm Sat	9:45 am - 9:00 pm Sun	9:45 am - 9:00 pm"
      },
      3: {
        id: 3,
        name: "App Academy",
        address: "22 W 38th St",
        zip_code: 10018,
        phone_number: '(415) 935-3408',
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
        reviewCount: 2,
        imgUrl: "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSG9BOlUlDMIKU2rNt6nnqNGVMuwj3RAJkiBVpYLpm0yEoeYzar",
      },
      2: {
        id: 2,
        username: "spaceman_101",
        reviewCount: 2,
        imgUrl: "http://profilepicturesdp.com/wp-content/uploads/2018/06/default-user-profile-picture-1.png",
      }
    },
    reviews: {
      1: {
        id: 1,
        user_id: 1,
        business_id: 1,
        body: "Chipotle all day everyday!!!!",
      },
      2: {
        id: 2,
        user_id: 2,
        business_id: 3,
        body: "App Academy is the best place bootcamp out there.",
      },
      3: {
        id: 3,
        user_id: 1,
        business_id: 2,
        body: "The cashier did a very bad job today",
      }
    },
    photos: {
      1: {
        id: 1,
        user_id: 1,
        business_id: 1,
        img_url: "https://s3-media2.fl.yelpcdn.com/bphoto/mjfi10i-doDaeo5L-8hXZA/ls.jpg",
      },
      2: {
        id: 2,
        user_id: 2,
        business_id: 3,
        img_url: "https://lh5.googleusercontent.com/p/AF1QipMaxOypoNKxYoUihfS5j76R1Klz741tGjFG6Drj=w239-h160-k-no",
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