<h1>
  <span class="headline">JWT Authentication in React</span>
  <span class="subhead">Build Sign-In Functionality</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to create and implement a form in a React application that allows existing users to sign in by submitting their credentials and handling the response from a back-end.

## Signing in an existing user

We have established a pattern for creating a user from our React app to our back-end app. We can now take some of the principles established to help us log the user into our React app.

### Creating our sign in form

Let's create, import, and render the sign in form we will be using for this process:

```bash
touch src/pages/SignInForm.jsx
```

Next, we'll add the code to our `SignInForm`. Notice how similar it is to the `SignUpForm` as you go through it:

```jsx
// src/pages/SignInForm.jsx

import { useNavigate } from "react-router"
import { useState } from "react"

const SignInForm = ({ setUser }) => {

    const navigate = useNavigate()

    const initialState = {
        username: '',
        password: '',
    }
    const [formData, setFormData] = useState(initialState)
    const [message, setMessage] = useState('')

    const handleChange = (event) => {
        setMessage('')
        setFormData({...formData, [event.target.name]: event.target.value})
    }

    const handleSubmit = async (event) => {
        event.preventDefault()
        try {

        } catch(err) {
            setMessage(err.message)
        }
    }

    return(
        <section className="card">
            <header>
            <h1>Sign In</h1>
            <p className="error">{message}</p>
            </header>

            <form onSubmit={handleSubmit}>
                Username:
                <input type="text" name="username" value={formData.username} required onChange={handleChange} />
                Password:
                <input type="password" name="password" value={formData.password} required onChange={handleChange} />
                <div className="actions">
                    <button type="submit">Sign In</button>
                    <button type="button" onClick={() => navigate('/')}>Cancel</button>
                </div>
            </form>
        </section>
    )
}

export default SignInForm
```

### Import and render the `SignInForm` component

With the `SignInForm` component created, we can now import and render it in our `App` component when the user navigates to the `/sign-in` route:

```jsx
// App.jsx

import { useState } from 'react'
import { Routes, Route } from 'react-router'
import Nav from './components/Nav'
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
          <Route path='/sign-up' element={<SignUpForm setUser={setUser} />} />
          <Route path='/sign-in' element={<SignInForm setUser={setUser} />} />
        </Routes>
      </main>
    </>
  )
}

export default App
```

Finally, add a new link in our the nav bar so users can navigate to the sign-in form:

```jsx
// src/components/NavBar/NavBar.jsx

    return (
        <nav>
            <Link className="nav-brand" to="/">App Name</Link>
            { user ? (
            <ul>
                <li>Welcome, {user.username}</li>
                <li><Link to='/' onClick={handleSignOut}>Sign Out</Link></li>
            </ul>
            ) : (
            <ul>
                <li><Link to='/sign-up'>Sign Up</Link></li>
                <li><Link to='/sign-in'>Sign In</Link></li>
            </ul>
            )}
        </nav>
    )
```

Remember, our app will not work until we stub up and export the `signIn()` service function. We'll do that next.

## Add the `signIn()` service function

Our next step is to navigate to the `auth.js` service file and add a new `signIn()` function. This function will send the user's credentials to the back-end for verification and handle the response.

This function will be extremely similar to the `signUp()` function we created previously.

```javascript
// src/services/auth.js

const signIn = async (formData) => {
  try {
    const res = await fetch(`${BASE_URL}/sign-in`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(formData),
    })

    const data = await res.json()

    if (data.err) {
      throw new Error(data.err)
    }

    if (data.token) {
      localStorage.setItem('token', data.token)
      return JSON.parse(atob(data.token.split('.')[1])).payload
    }

    throw new Error('Invalid response from server')
  } catch (err) {
    console.log(err)
    throw new Error(err)
  }
}
```

### Update `handleSubmit`

In the `SignInForm` component, import the `signIn` service and update the `handleSubmit` to use the service:

```js
// SignInForm.jsx
import { signIn } from "../services/auth"


// handleSubmit function
    const handleSubmit = async (event) => {
        event.preventDefault()
        try {
            const signedInUser = await signIn(formData)
            setUser(signedInUser)
            setFormData(initialState)
            navigate('/')
        } catch(err) {
            setMessage(err.message)
        }
    }
```

> 🚀 The `signUp()` and `signIn()` functions are extremely similar. It is so similar that you could likely refactor these two functions into a single function on your own!

### Test it out!

We can now try to sign in an existing user from our database. If everything works, you should be able to see your username in the nav after signing in!

With this functionality in place, we can now sign up, sign in, and sign out users. We have the basic functionality of a user authentication system in place!
