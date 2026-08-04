<h1>
  <span class="headline">JWT Authentication in React</span>
  <span class="subhead">Conditionally Render in a Route</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to display a different page based on whether a user is signed in.

## Create the landing page

The landing page will be displayed when there is no user:

```bash
touch src/pages/Landing.jsx
```

```jsx
const Landing = () => {
  return (
    <section>
      <h1>Welcome!</h1>
      <p>Sign up or sign in to see your dashboard.</p>
    </section>
  )
}

export default Landing
```

## Create the dashboard

The dashboard needs the current user's username, so it accepts `user` as a prop:

```bash
touch src/pages/Dashboard.jsx
```

```jsx
const Dashboard = ({ user }) => {
  return (
    <section>
      <h1>Welcome, {user.username}</h1>
      <p>This page is only displayed when a user is signed in.</p>
    </section>
  )
}

export default Dashboard
```

## Conditionally render the route

Import both pages into `App.jsx`, then use a ternary in the `/` route:

```jsx
import { useState } from 'react'
import { Routes, Route } from 'react-router'

import Nav from './components/Nav'
import Landing from './pages/Landing'
import Dashboard from './pages/Dashboard'
import SignUpForm from './pages/SignUpForm'
import SignInForm from './pages/SignInForm'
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
      <Nav user={user} setUser={setUser} />

      <main className="app-main">
        <Routes>
          <Route
            path='/'
            element={user ? <Dashboard user={user} /> : <Landing />}
          />
          <Route
            path='/sign-up'
            element={<SignUpForm setUser={setUser} />}
          />
          <Route
            path='/sign-in'
            element={<SignInForm setUser={setUser} />}
          />
        </Routes>
      </main>
    </>
  )
}

export default App
```

The condition is the `user` state stored in `App`:

```jsx
user ? <Dashboard user={user} /> : <Landing />
```

- When `user` is an object, React renders `Dashboard` and passes it the user.
- When `user` is `null`, React renders `Landing`.

The `/` URL works for everyone; its content changes based on authentication state.

## Add the home link

Update the two sides of the conditional navigation:

```jsx
{user ? (
  <ul>
    <li>Welcome, {user.username}</li>
    <li><Link to='/'>Dashboard</Link></li>
    <li><Link to='/' onClick={handleSignOut}>Sign Out</Link></li>
  </ul>
) : (
  <ul>
    <li><Link to='/'>Home</Link></li>
    <li><Link to='/sign-up'>Sign Up</Link></li>
    <li><Link to='/sign-in'>Sign In</Link></li>
  </ul>
)}
```

Test the `/` route while signed in and signed out to confirm that the correct page appears.
