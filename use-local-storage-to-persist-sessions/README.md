<h1>
  <span class="headline">JWT Authentication in React</span>
  <span class="subhead">Use <code>localStorage</code> to Persist Sessions</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to restore the current user from a JWT stored in `localStorage`.

## Why the user disappears after a refresh

The `signUp()` service already stores the token:

```javascript
if (data.token) {
  localStorage.setItem('token', data.token)
  return JSON.parse(atob(data.token.split('.')[1])).payload
}
```

Updating `user` state keeps the user signed in while the app is running. A browser refresh restarts the React app, however, so state returns to its initial value.

The token remains in `localStorage`. We can use it to choose the initial value of `user` in `App`.

## Read the user from the token

Add this helper above the `App` component:

```jsx
const getUserFromToken = () => {
  const token = localStorage.getItem('token')

  if (!token) return null

  return JSON.parse(atob(token.split('.')[1])).payload
}
```

Then use the helper when creating the state:

```jsx
const App = () => {
  const [user, setUser] = useState(getUserFromToken())

  // return statement
}
```

Notice that we pass the function's returned value to `useState`:

```jsx
useState(getUserFromToken())
```

- If there is no token, the function returns `null`.
- If there is a token, the function decodes its payload and returns the user.

The completed beginning of `App.jsx` now looks like this:

```jsx
import { useState } from 'react'
import { Routes, Route } from 'react-router'

import Nav from './components/Nav'
import SignUpForm from './pages/SignUpForm'
import './App.css'

const getUserFromToken = () => {
  const token = localStorage.getItem('token')

  if (!token) return null

  return JSON.parse(atob(token.split('.')[1])).payload
}

const App = () => {
  const [user, setUser] = useState(getUserFromToken())

  return (
    <>
      <Nav user={user} />

      <main className="app-main">
        <Routes>
          <Route
            path='/sign-up'
            element={<SignUpForm setUser={setUser} />}
          />
        </Routes>
      </main>
    </>
  )
}

export default App
```

Sign up and refresh the page. The username should remain in the navigation because `App` restores the user from the stored token.

> The payload is encoded, not encrypted. Do not place passwords or other secret information inside a JWT payload.
