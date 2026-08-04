 😎 Having trouble with this? That's ok, a lot is going on here! Try debugging any problems you have, but if you need it, there is a solution below.

### Solution

First - the `userService.js` file:

```javascript
// src/services/userService.js

const BASE_URL = `${import.meta.env.VITE_BACK_END_SERVER_URL}/users`;

const index = async () => {
  try {
    const res = await fetch(BASE_URL);

    const data = await res.json();

    if (data.err) {
      throw new Error(data.err);
    }

    return data
  } catch (err) {
    console.log(err);
    throw new Error(err);
  }
};


export {
  index,
};
```

Next, the `Dashboard` component:

```jsx
// src/components/Dashboard/Dashboard.jsx

import { useEffect } from 'react';

import * as userService from '../../services/userService';

const Dashboard = ({ user }) => {

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const fetchedUsers = await userService.index();
        console.log(fetchedUsers);
      } catch (err) {
        console.log(err)
      }
    }
    if (user) fetchUsers();
  }, [user]);

  return (
    <main>
      <h1>Welcome, {user.username}</h1>
      <p>
        This is the dashboard page where you can see a list of all the users.
      </p>
    </main>
  );
};

export default Dashboard;

```