```js
{
  entities: {
    users: {
      1: {
        id: 1,
        email: “lu@gmail.com”,
      }
      2: {
        id: 2,
        email: “sporty@gmail.com”,
      }
    },
    products: {
      1: {
        id: 1,
        name: "lululemon Align™ Tank Top",
        price: 68,
        category: "womens",
        subcategory: "womens-shirts",
        details: ["Designed for Yoga", "Feels Butter-Soft", "Light Support"],
        description: "The lululemon Align™ collection, powered by Nulu™ fabric, is so weightless and buttery soft, all you feel is your practice.",
        colours: ["Poolside", "Green Foliage", "White", "Black"],
        sizes: ["0", "2", "4", "6", "8", "10", "12", "14", "16", "18", "20"],
        featuredProduct: true,
        imageUrl: "image1.png"
      }
      2: {
        id: 2,
        name: "License to Train Jogger",
        price: 128,
        category: "mens",
        subcategory: "mens-pants",
        details: ["Designed for Training", "Abrasion-Resistant, Swift Fabric", "Classic-Tapered Fit"],
        description: "The abrasion-resistant fabric on these versatile joggers can handle burpees and backpacking.",
        colours: ["Black", "Cassis", "Graphite Grey"],
        sizes: ["XS", "S", "M", "L", "XL", "XXL"],
        featuredProduct: true,
        imageUrl: "image2.png"
      }
    },
    cartItems: {
      1: {
        id: 1,
        userId: 1,
        productId: 1,
        quantity: 1,
        colour: "White",
        size: "8"
      }
      2: {
        id: 2,
        userId: 1,
        productId: 2,
        quantity: 1,
        colour: "Graphite Grey",
        size: "M"
      }  
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        productId: 1,
        rating: 5,
        subject: "Awesome",
        reviewBody: "Looks great and shipped fast",
        bodyType: "Curvy",
        workoutOccasion: "Cycle",
        sizePurchased: "4",
        usualSize: "4",
        fit: "True to Size",
        nickname: "Louie",
        email: "lu@gmail.com"
      }
      2: {
        id: 2,
        userId: 2,
        productId: 2,
        rating: 4,
        subject: "Great pants",
        reviewBody: "Great materials and fit. Perfect for training",
        bodyType: "Lean",
        workoutOccasion: "Run",
        sizePurchased: "M",
        usualSize: "M",
        fit: "Runs small",
        nickname: "Sporty123",
        email: "sporty@gmail.com"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: [“Incorrect username/password combination”],
    reviewForm: [“Missing field(s) in review”]
  },
  session: { currentUserId: 1 }
}
```