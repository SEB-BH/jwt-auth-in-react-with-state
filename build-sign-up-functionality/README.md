<h1>
  <span class="headline">JWT Authentication in React</span>
  <span class="subhead">Build Sign-Up Functionality</span>
</h1>

**Learning objective:** By the end of this lesson, learners will be able to develop and integrate a controlled form in React to register new users, including handling form submissions and making API calls to a back-end for user creation.

## Signing up a new user

Let's start by making sure new users can sign up in our application. This will involve creating a form where users can input their details, and then sending this information to our back-end server.

### Creating our component

Let's create a component for our sign up form:

```bash
mkdir src/pages
touch src/pages/SignUpForm.jsx
```

In our `SignUpForm` component, we will add the form for our new user. A user has two attributes:

- username
- password

This password will be hashed on the back-end, so we handle it as plain text here. Additionally, we will include a password confirmation field to add a layer of client-side validation.

We've already seen forms many times, so here is the basic boilerplate:

```jsx
import { useState } from "react"

const SignUpForm = () => {

    const initialState = {
        username: '',
        password: '',
        confirmPassword: '',
    }
    const [formData, setFormData] = useState(initialState)

    const handleChange = (event) => {
        setFormData({...formData, [event.target.name]: event.target.value})
    }

    const handleSubmit = (event) => {
        event.preventDefault()
        console.log('the form was submitted - check state for formData')
    }

    return(
        <section>
            <h1>Sign Up</h1>
            <form onSubmit={handleSubmit}>
                Username:
                <input type="text" name="username" value={formData.username} onChange={handleChange} />
                Password:
                <input type="password" name="password" value={formData.password} onChange={handleChange} />
                Confirm Password:
                <input type="password" name="confirmPassword" value={formData.confirmPassword} onChange={handleChange} />
                <button type="submit">Sign Up</button>
            </form>
        </section>
    )
}

export default SignUpForm
```

### Adding our `SignUpForm` to `App.jsx`

Let's import the `SignUpForm` component into the `App` component and attach it to the `/sign-up` route, replacing our existing heading:

```jsx
// src/App.jsx

import { Routes, Route } from 'react-router' // Import React Router

import Nav from './components/Nav'
// Import the SignUpForm component
import SignUpForm from './pages/SignUpForm'

const App = () => {

  return (
    <>
      <Nav />
      {/* Add the Routes component to wrap our individual routes*/}
      <Routes>
        <Route path='/sign-up' element={<SignUpForm />} />
      </Routes>
    </>
  )
}

export default App

```

### Adding a link to the `/sign-up` route

**Add routing with React Router**

To enable navigation and routing in your React application, you need to integrate React Router. This setup allows your application to handle different URLs and display the appropriate content without reloading the page. Let's change `main.jsx` to the following:

```jsx
// src/main.jsx

import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'
import { BrowserRouter } from 'react-router'

// Wrap the App component with the BrowserRouter component to enable
// enable route handling throughout your application.
createRoot(document.getElementById('root')).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
)
```

**Add the Sign Up `Link`**

To navigate to the `/sign-up` route, we need to add a link to the `NavBar` component. We can use the `Link` component from `react-router` to create a link to the `/sign-up` route:

```jsx
// src/components/NavBar/NavBar.jsx

import { Link } from 'react-router'

const Nav = () => {
  return (
    <nav>
      <ul>
        <li><Link to='/sign-up'>Sign Up</Link></li>
      </ul>
    </nav>
  )
}

export default Nav
```

Now that we have our `SignUpForm` rendering when we navigate to `/sign-up`, we can play around with the form and try to add data.  Fill and submit the form to check that it is working correctly.

#### Front End Validation

Let's add a little bit of validation to our form.  First we'll disable the submit button until all fields have been filled out correctly.  Add this function before your return:

```js
const isFormValid = () => {
  if (formData.username && formData.password && formData.password === formData.confirmPassword) {
    // the form is valid, so return true
    return true
  } else return false
}
```

If the username exists (is filled out) and the password exists (is filled out) and the password field matches the confirmPassword field then the form is considered valid.  Now that we have this function that returns either true or false we can use it to conditionally disable our submit button:

```jsx
<button type="submit" disabled={!isFormValid()}>Sign Up</button>
```

If the form is not (!) valid, then the button will be disabled.

Next let's add a place where we can display error messages from the server.  Create a piece of state called `message`. Initialize it as an empty string.

```js
const [message, setMessage] = useState('')
```

A `message` property in state that will handle future error messages from the server, such as the username already being taken. Server interactions can result in various responses, and handling these appropriately enhances user experience.

Let's display the error message to our user with a `<p>` tag under our header:

```jsx
<h1>Sign Up</h1>
<p>{message}</p>
```

Finally, let's give the user the option to cancel and navigate back to home.  Import `useNavigate`:

```js
import { useNavigate } from 'react-router'
```
Add a `Cancel` button to our form.

```jsx
const navigate = useNavigate()

<button type="button" onClick={() => navigate('/')}>Cancel</button>
```

Specifying `type="button"` on our Cancel button ensures it won't accidentally submit our form.

## Pass the sign-up form's data to a service function

First, we'll create a `services` directory and a nested `auth.js` file:

```bash
mkdir src/services
touch src/services/auth.js
```

Next, we'll define our `signUp` method in the `auth.js`:

```javascript
// src/services/auth.js

// Use the `VITE_BACK_END_SERVER_URL` environment variable to set the base URL.
// Note the `/auth` path added to the server URL that forms the base URL for
// all the requests in this service.
const BASE_URL = `${import.meta.env.VITE_BACK_END_SERVER_URL}/auth`

const signUp = async (formData) => {
  try {
    // makes a post request to the server
    const res = await fetch(`${BASE_URL}/sign-up`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(formData),
    })

    const data = await res.json()

    // if there is an error in the response, throw error to catch
    if (data.err) {
      throw new Error(data.err)
    }

    // if we recieve a token back (success) store the token in the browser and return the payload (user data) to use somewhere else in our app
    if (data.token) {
      localStorage.setItem('token', data.token)
      return JSON.parse(atob(data.token.split('.')[1])).payload
    }

    // for anything else throw an error
    throw new Error('Invalid response from server')
  } catch (err) {
    console.log(err)
    throw new Error(err)
  }
}

export {
  signUp,
}
```

If there is a token in the response, then we:

- Store the token (`data.token`) in local storage with the key `token`.
- Return the payload from the token. Let's break down how this happens working from the first operation to the last:
  - `data.token.split('.')[1]` - Split the token into three parts using the `.` character. We're only interested in the second part of the token (the payload) so we select the second element of the array.
  - `atob()` - Decode this part of the token from base64 (an encoded - not encrypted - string) into human readable text.
  - `JSON.parse().payload` - Parse the decoded payload into a JavaScript object and get the specific data we attached in the back-end - the user payload data.

If everything goes well, an object that looks like `{ username: 'user', _id: '6785cc89a998cb8ea1d14725' }` will be returned from this function.

## Using the `signUp()` authentication service

Now that our service function is built, we'll return to the `SignUpForm` component and modify the `handleSubmit()` function in our `SignUpForm` to use the authService function.

Start with the import:

```jsx
// SignUpForm.jsx

// Existing imports
import { useState } from 'react'
import { useNavigate } from 'react-router'

// Import the signUp() function from the authService
import { signUp } from "../services/auth"
```

Then use it in the `handleSubmit()` function:

```js
const handleSubmit = async (event) => {
  event.preventDefault()
  try {
    const newUser = await signUp(formData)
    setFormData(initialState)
  } catch(err) {
    setMessage(err.message)
  }
}
```

Take note of the `try...catch` block in the `handleSubmit()` function. If an error occurs in the `signUp()` function, the error message will be stored in the `message` state, which is displayed to the user in the form.

We have received the new user, but this form is not the best place to store it because other parts of the app will need it. In the next section, we will store the user in `App` and pass what each component needs through props.

Be sure to clear out your error message when users begin typing again:

```js
const handleChange = (event) => {
  setMessage('')
  setFormData({...formData, [event.target.name]: event.target.value})
}
```
