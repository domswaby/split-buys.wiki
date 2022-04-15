```javascript
{
  entities: {
    expenses: {
      1: {
        id: 1,
        title: "groceries",
        amount: 50.45,
        dateIncurred: 2022-03-12T13:37:27+00:00,
        dueDate: 2022-04-12T13:37:27+00:00 
   
      },
      2: {
        id: 2,
        title: "Peter Luger steakhouse meal",
        amount: 123.17,
        dateIncurred: 2022-02-28T10:37:36+00:00,
        dueDate: 2022-03-01T10:37:36+00:00 
      }
    },
    users: {
      11: {
        id: 11,
        username: "bread_sharer",       
      },
      25: {
        id: 25,
        username: "best_roomie",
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
    login: ["Incorrect username/password"],
    commentForm: ["Comment body cannot be blank"],
  },
  session: { currentUserId: 70 }
}```
