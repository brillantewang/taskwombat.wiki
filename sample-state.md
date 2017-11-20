### Sample State
```
{
  entities: {
    tasks: {
      1: {
        id: 1,
        type: "general moving",
        date: "11/28/17",
        time: "8:00am",
        location: "341 Harvest Moon Ln, San Francisco, CA, 93127",
        description: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.",
        vehicle_needed: true,
        user_id: 11,
        tasker_id: 28,
        complete: false
      },
      2: {
        id: 2,
        type: "cleaning",
        date: "10/29/17",
        time: "4:30pm",
        location: "342 Harvest Lake Ln, San Francisco, CA, 93127",
        description: "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat.",
        vehicle_needed: false,
        user_id: 11,
        tasker_id: 31,
        complete: true
      }
    },
    users: {
      11: {
        id: 11,
        first_name: "John",
        last_name: "Smith",
        email: "john.smith@gmail.com",
        password_digest: "455145515415",
        session_token: "414161611",
        user_task_ids: [5, 6, 1, 2],
        is_tasker: false,
        reviews: 0,
        completed_tasks: 0,
        percent_positive: null,
        tasker_description: "",
        price: null,
        tasker_task_ids: []
      },
      7: {
        id: 7,
        first_name: "Kelly",
        last_name: "Jung",
        email: "kelly.jung@gmail.com",
        password_digest: "455145515415",
        session_token: "414161611",
        task_ids: [3, 18],
        is_tasker: true,
        reviews: 91,
        completed_tasks: 140,
        percent_positive: "98%",
        tasker_description: "I can help you with anything.",
        price: "$55/hr",
        tasker_task_ids: [18, 3, 19]
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
  },
  session: {
    currentUser: {
      id: 11,
      first_name: "John",
      last_name: "Smith",
      email: "john.smith@gmail.com",
      password_digest: "455145515415",
      session_token: "414161611",
      task_ids: [5, 6, 1, 2]
    }
  }
}
```