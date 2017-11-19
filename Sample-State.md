`{
  entities: {
    users: {
      1: {
        id: 1,
        username: "mike",
        password_digest: "10s0ldofson1un2nks-jsnfjssfs/"
        session_token: "0909is90fis0910-190sfsz.ffs1e"
        email: "mike@gmail.com"
      }
    },
    events: {
      1: {
        id: 1,
        organizer_id: 1,
        title: "Christmas in the Park",
        location: "Golden Gate Park, San Francisco, CA, 94111",
        start_date_time: "2017-12-18 18:00 PST",
        end_date_time: "2017-12-18 22:00 PST",
        img_url: "fakeimageurl@hosting.com",
        description: "Tis the season!",
        privacy: "Public",
        event_type: "Party or Social Gathering",
        event_topic:  "Seasonal & Holiday"
      }
    },
    tickets: {
      1: {
        id: 1,
        event_id: 1,
        name: "general",
        quantity: 200,
        price: 15
      }
    },
    registrations: {
      1: {
        id: 1
        user_id: 1,
        ticket_id: 1
        num_tickets: 2,
      }
    }
  }

  session: {
    currentUser: {
      id: 1,
      username: "mike",
      email: "mike@gmail.com"
      bookmarks: [1]
      tickets: [1]
    }
  }

  errors: {
    login: ["Username already taken"],
    eventForm: ["Location must be provided"]
  }
}`