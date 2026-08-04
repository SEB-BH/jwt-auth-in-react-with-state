<h1>
  <span class="headline">JWT Authentication in React</span>
  <span class="subhead">Store the User in App</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to store the current user in `App` and share it with components using props.

When a user signs up, the `SignUpForm` receives the newly created user:

```jsx
const newUser = await signUp(formData)
```

The navigation also needs that user so it can show the username. We will keep the `user` state in `App`, the closest component above both `Nav` and `SignUpForm`.

## Add the user state to `App`

Import `useState` and create the state:

```jsx
import { useState } from 'react'
import { Routes, Route } from 'react-router'

import Nav from './components/Nav'
import SignUpForm from './pages/SignUpForm'
import './App.css'

const App = () => {

  const [user, setUser] = useState(null)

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

The user starts as `null` because nobody is signed in yet.

We pass different props based on what each component needs:

- `Nav` receives `user` because it needs to read the current user.
- `SignUpForm` receives `setUser` because it needs to update the current user.

## Read the user in `Nav`

Update `Nav` so it accepts the `user` prop:

```jsx
import { Link } from 'react-router'

const Nav = ({ user }) => {
  return (
    <nav>
      <Link className="nav-brand" to="/">App Name</Link>

      {user ? (
        <ul>
          <li>Welcome, {user.username}</li>
        </ul>
      ) : (
        <ul>
          <li><Link to='/sign-up'>Sign Up</Link></li>
        </ul>
      )}
    </nav>
  )
}

export default Nav
```

When `user` contains an object, the navigation displays the username. When `user` is `null`, it displays the sign-up link.

## Update the user after sign-up

Accept `setUser` as a prop in `SignUpForm`:

```jsx
const SignUpForm = ({ setUser }) => {
```

Then update `handleSubmit`:

```jsx
const handleSubmit = async (event) => {
  event.preventDefault()

  try {
    const newUser = await signUp(formData)
    setUser(newUser)
    setFormData(initialState)
    navigate('/')
  } catch(err) {
    setMessage(err.message)
  }
}
```

`signUp()` returns the user stored in the token. `setUser(newUser)` saves that user in `App`, causing `App` and the components receiving its props to re-render.

The data travels through the app like this:

```text
SignUpForm calls signUp(formData)
→ the service returns newUser
→ SignUpForm calls setUser(newUser)
→ App stores the user
→ App passes user to Nav
→ Nav displays the username
```

This is an example of **lifting state**. The state lives in the nearest shared parent, while props carry the value and update function to the components that need them.

Keep `formData` and `message` inside `SignUpForm`; no other component needs them.
