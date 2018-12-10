```js
{
    entities: {
      users: {
        1: {
          id: 1,
          email: "fake_email1@random.com",
          first_name: "Jenn",
          last_name: "Harver"
        },
        2: {
          id: 2,
          email: "fake_email2@random.com",
          first_name: "George",
          last_name: "Foreman"
        },
        3: {
          id: 3,
          email: "fake_email3@random.com",
          first_name: "Jon",
          last_name: "Snow"
        }
      },
      businesses: {
        1: {
          id: 1,
          biz_id: "Sushi",
          price: "$$$",
          address: "100 Imagination Lane",
          city: "San Francisco",
          lat: 37.7914530,
          lng: -122.4041203
        },
        2: {
          id: 2,
          biz_id: "Korean BBQ",
          price: "$$",
          address: "200 Mirage Way",
          city: "San Francisco",
          lat: 37.602934,
          lng: -122.5028349
        },
        3: {
          id: 3,
          biz_id: "Coffee Shop",
          price: "$",
          address: "300 Lost Drive",
          city: "San Francisco",
          lat: 37.429353,
          lng: -122.2034958
        }
      },
      reviews: {
        1: {
          id: 1,
          userId: 1,
          bizId: 1,
          body: "Best Sushi",
          rating: 5
        },
        2: {
          id: 2,
          userId: 2,
          bizId: 2,
          body: "Great food",
          rating: 4
        }
        3: {
          id: 3,
          userId: 3,
          bizId: 3,
          body: "Standard coffee",
          rating: 3
        }
      },
      tags: {
        1: {
          id: 1,
          name: "sushi"
        },
        2: {
          id: 2,
          name: "bbq"
        },
        3: {
          id: 3,
          name: "coffee"
        }
      },
      taggings: {
        1: {
          id: 1,
          tagId: 1,
          bizId: 1,
        },
        2: {
          id: 2,
          tagId: 2,
          bizId: 2,
        }
        3: {
          id: 3,
          tagId: 3,
          bizId: 3,
        }
      }
    },
    errors: {
      signUp: ["Email can not be empty"],
      session: ["Invalid Credentials"],
      reviewForm: ["Review can not be empty"]
    },
    session: { currentUserId: 1 }
  }
```