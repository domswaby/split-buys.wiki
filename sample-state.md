```javascript
{
  entities: {
    expenses: {
      1: {
        id: 1,
        title: "groceries",
        payer_id: 5,
        amount: 50.45,
        dateIncurred: 2022-03-12T13:37:27+00:00,
        split_type: "equal",
        expenders: [10, 4, 7, 16],
        comments: [21, 32, 6]
      },
      2: {
        id: 2,
        title: "Peter Luger steakhouse meal",
        payer_id: 19,
        amount: 123.17,
        dateIncurred: 2022-02-28T10:37:36+00:00,
        split_type: "equal",
        expenders: [13, 18, 25, 3],
        comments: [45, 43, 23, 27]
      }
    },
    users: {
      11: {
        id: 11,
        username: "bread_sharer",   
        email: "bread@gmail.com",
        friends: [5,9,4,3],
        expenses: [8,3,4,19]    
      },
      25: {
        id: 25,
        username: "best_roomie",
        email: "best_roomie@gmail.com",
        friends: [5,18,10,3],
        expenses: [10,19,6,7]
      }
    },
    comments: {
        1: {
           id: 1, 
           author_id: 2,
           expense_id: 1, 
           body: "Due date is next month but feel free to pay me now!"
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    session: ["Incorrect username/password"],
    comments: ["Comment body cannot be blank"],
    friendships: ["Can't find that user"]
  },
  session: { id: 70 }
}
```
