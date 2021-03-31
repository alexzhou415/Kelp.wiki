```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "BarnacleBoy",
        email: "lovebarnacles@cmail.com",
        location: "Bikini Bottom",
      },
      2: {
        id: 2,
        username: "MermaidMan",
        email: "goucla@cmail.com",
        location: "San Diego",
      }
    },
    businesses: {
      3: {
        id: 3,
        name: "Krusty Krab",
        creatorId: 1,
        address: "831 Bottom Feeder Lane, Ocean 92453",
        rating: 4.6,
        website: "krustykrab.net",
        category: "Restaurant",
      },
      4: {
        id: 4,
        name: "Chum Bucket",
        creatorId: 1,
        address: "832 Bottom Feeder Lane, Ocean 92453",
        rating: 1.2,
        website: "whatstheformula.onion",
        category: "Restaurant",
      }
    },
    reviews: {
      5: {
        id: 5,
        body: "Great place, I got the Krabby Patty!",
        rating: 5
        businessId: 3,
        authorId: 2,
      },
      6: {
        id: 6,
        body: "Would not recommend, also smelled weird inside...",
        rating: 1,
        businessId: 4,
        authorId: 2,
      }
    },
    tags: {
      7: {
        id: 7,
        name: "Burgers",
      },
      8: {
        id: 8,
        name: "Chum",
      }
    },
    businessTags: {
      9: {
        id: 9,
        tagId: 7,
        businessId: 3,
      },
      10: {
        id: 10,
        tagId: 8,
        businessId: 4,
      }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["The email address or password you entered is incorrect"],
    review: ["Please enter text for your review", "Please pick a rating for your review"]
  },
  session: {currentUserId: 1}

}
```