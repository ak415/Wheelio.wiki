# Sample State

```js
{
  entities: {
    reviews: {
      1: {
        id: 1,
        body: "My camry has been extremely reliable. Great MPG and low maintenance costs.",
        user_id: 11,
        car_id: 2,
        upvotes: 12,
        // current_user_upvotes allows us to know whether to post or delete a user's upvote!
        current_user_upvotes: false
        user_rating: 9
      },
      2: {
        id: 2,
        body: "The Q5 has been the best purchase I've made since I turned 52. One of the smoothest rides I've ever experienced",
        user_id: 25,
        car_id: 14,
        upvotes: 45,
        current_user_upvotes: true
        user_rating: 10
      },
      3: {
        id: 3,
        body: "I cannot believe I spent over $30k on this car. It's garbage. Stay away from Jaguars people. Highly unreliable",
        user_id: 25,
        car_id: 19,
        upvotes: 16,
        current_user_upvotes: true
        user_rating: 2
      }
    },
    users: {
      11: {
        id: 11,
        username: "Bob_BMW",
        email: "Bob_BMW@gmail.com", 
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/2x/Auto-Bmw-Vehicle-Transportation-Transport-Car-1745056.jpg"
      }
      23: {
        id: 23,
        username: "Max_Maserati",
        email: "Max_Maserati@gmail.com",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/2x/Motor-Automobile-Maserati-Car-Motor-Vehicle-344254.jpg"
      },
      25: {
        id: 25,
        username: "Tom_Toyota",
        email: "Tommy_Toyota@gmail.com",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/2x/Eco-friendly-Mirai-Toyota-Ecv-1614065.jpg"
      }
    },
     cars { 
     1: {
       id: 1,
       year: 2015,
       make: ‘Toyota’,
       model: ‘Corolla’,
       description: "The Toyota Corolla is a line of subcompact and compact cars manufactured by Toyota. Introduced in 1966, the Corolla was the best-selling car worldwide by 1974 and has been one of the best-selling cars in the world since then.",
       mpg: 27,
       mpg-city: 22,
       mpg-highway: 32,
       0-60: 7.8,
       price: 18900
     }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: {
    // NOTE: This user is not stored in the users slice as well
    // If we do want to store it there, we only need an ID here
    // For example: `currentUserId: 57`
    currentUser: {
      id: 57,
      username: "Tom_Toyota",
      img_url: "http://maxpixel.freegreatpicture.com/static/photo/2x/Eco-friendly-Mirai-Toyota-Ecv-1614065.jpg"
    }
  }
}
```