        {
          entities: {
            users: {
              12: {
                id: 12,
                username: 'truong', 
                about_me: 'textextext', 
                photo: photo, 
                portfolios: [ array of ids], 
                following: [array of portfolio ids], 
                liked: [array of portfolios liked], 
                comments: [array of portfolio ids]
              }
            }
            portfolio:{
              2: {
                id: 2, 
                name: 'landscape', 
                category: 'watercolors', 
                thumbnail: , 
                media: , 
                author_id: , 
                author_name: 'truong', 
                numViews: 23, 
                numFollowers: 2, 
                comments: [array of comments ids],
                numLikes: 243, 
                publishDate: 4/2/2017
              }
            }
            comments: {
              3: {
                id: 3, 
                user_id: 4, 
                portfolio_id: 4, 
                body: 'text', 
                timestamp: 3/5/17
              }
            }
          }
          ui: {
            loading: true/false 
          }
          session: {
            currentUser: {
              id: 23, 
              username: 'truong', 
              img_url: "http://image"
            }
          }
        }