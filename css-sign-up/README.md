<h1>
  <span class="headline">JWT Authentication in React</span>
  <span class="subhead">CSS: App, Nav, and Sign Up</span>
</h1>

The default Vite CSS includes centered content, dark-mode rules, and button styling that usually gets in the way. I would replace it.

## Basic Styling in `App.jsx`

### 1. Update `App.jsx`

Add a `<main>` around your routes:

```jsx
import { Routes, Route } from 'react-router'
import Nav from './components/Nav'
import SignUpForm from './pages/SignUpForm'
import './App.css'

const App = () => {
  return (
    <>
      <Nav />

      <main className="app-main">
        <Routes>
          <Route path="/sign-up" element={<SignUpForm />} />
        </Routes>
      </main>
    </>
  )
}

export default App
```

### 2. Replace `index.css`

This gives the entire authentication template a clean starting point without doing too much component-specific styling.

```css
:root {
  font-family: Inter, system-ui, sans-serif;

  --color-primary: #4f46e5;
  --color-primary-dark: #4338ca;
  --color-primary-soft: #e0e7ff;
  --color-success: #15803d;
  --color-text: #1f2937;
  --color-text-light: #6b7280;
  --color-background: #f4f6f8;
  --color-surface: #ffffff;
  --color-border: #d1d5db;
  --color-error: #dc2626;
}

* {
  box-sizing: border-box;
}

body {
  min-height: 100vh;
  margin: 0;
  background-color: var(--color-background);
  color: var(--color-text);
}

button {
  cursor: pointer;
}

a {
  color: inherit;
  text-decoration: none;
}

img {
  display: block;
  max-width: 100%;
}

h1, h2, h3, p {
  margin-top: 0;
}
```

The CSS variables will be useful later because your navigation, sign-up form, sign-in form, and buttons can all share the same colors.

## Customizing the Global Styles

### Change the Font

You can use a font from [Google Fonts](https://fonts.google.com/).

For example, add this import at the very top of `index.css`:

```css
@import url('https://fonts.googleapis.com/css2?family=Nunito:wght@400;500;600;700&display=swap');
```

Then replace the font inside `:root`:

```css
:root {
  font-family: 'Nunito', sans-serif;
}
```

The new font will now be used throughout the application unless a component specifies a different font.

### Change the Color Palette

The CSS variables inside `:root` control the main colors used across the application.

To change the theme, replace these color values. For example, a green theme might use:

```css
:root {
  --color-primary: #15803d;
  --color-primary-dark: #166534;
  --color-success: #15803d;
  --color-text: #1f2937;
  --color-text-light: #6b7280;
  --color-background: #f0fdf4;
  --color-surface: #ffffff;
  --color-border: #bbf7d0;
  --color-error: #dc2626;
}
```

Components can then use the variables instead of repeating color values:

```css
button {
  background-color: var(--color-primary);
}

button:hover {
  background-color: var(--color-primary-dark);
}
```

This makes it much easier to update the entire application later.

### Change the Page Background

The global page background comes from the `body` rule:

```css
body {
  background-color: var(--color-background);
}
```

You can change the `--color-background` variable or replace this with a gradient - [The CSS Gradient Generator](https://cssgradient.io/) is a quick way to create attractive background gradients for your React app without writing the CSS by hand.

Try replacing `background-color` in `body` with the following:

```css
body {
  background: #2A7B9B;
  background: linear-gradient(90deg, rgba(42, 123, 155, 1) 0%, rgba(87, 199, 133, 1) 50%, rgba(237, 221, 83, 1) 100%);
}
```

### Styles You Should Usually Keep

Some rules are less about appearance and more about making CSS behave consistently:

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
}
```

You should usually keep these rules because they:

* Remove the browser’s default page margin
* Make element sizing easier to calculate
* Make the application fill the browser window

The font, colors, background, and other visual choices can be changed without removing these helpful defaults.

### 3. Re-create `App.css`

Import `App.css` into `App.jsx` if you deleted the import.

```js
// App.jsx
import './App.css'
```

Replace `App.css` with the following:

```css
#root {
  min-height: 100vh;
}

.app-main {
  display: flex;
  justify-content: center;
  width: 100%;
  padding: 48px 24px;
}

@media (max-width: 600px) {
  .app-main {
    padding: 32px 16px;
  }
}
```

This centers the sign-up form horizontally but does not force every component’s text to be centered.

The `#root` element is the main container that React renders your app into.  `.app-main` becomes a **Flexbox container**, allowing you to easily position its child elements.

* `min-height: 100vh` → Make the app fill at least the full browser height.

* `display: flex` → Use Flexbox for layout.

* `justify-content: center` → Center content horizontally.

* `width: 100%` → Fill the available width.

* `padding` → Add breathing room around the content.

* `@media (max-width: 600px)` → Adjust the layout for smaller screens so it looks good on mobile.


## Styling our Sign Up Form

Let's create a card to hold our Sign Up Form.  Give your `<section>` in Sign Up Form a `className="card"`.  Separate your `<h1>` and `<p>` for the error message from the form by nesting them in a `<header>` semantic tag.  Then add these css rules to `App.css`:

```css
.card header {
  margin-bottom: 24px;
  text-align: center;
}
  
.card {
  width: 100%;
  max-width: 440px;
  padding: 32px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 12px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
}
```

We'll give our error message a className of `error` and add this rule (try signing up with a username that's already taken to see this in action):

```css
.error {
  min-height: 20px;
  color: var(--color-error);
}  
```

Next we'll work on some rules for our forms:

```css
form {
  font-weight: 600;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

form input {
  padding: 12px;
  border: 1px solid var(--color-border);
  border-radius: 8px;
}

form input:focus {
  border-color: var(--color-primary);
  outline: 2px solid var(--color-primary-soft);
}
```

Finally, let's improve the look of the buttons on our form.  Group them in a `div` with a className of `actions` then add these rules:

```css
.actions {
  display: flex;
  gap: 12px;
}

.actions button {
  flex: 1;
}

button {
  padding: 12px 18px;
  color: white;
  background-color: var(--color-primary);
  border: none;
  border-radius: 8px;
  font-weight: 600;
  cursor: pointer;
}

button:hover {
  background-color: var(--color-primary-dark);
}

button:disabled {
  cursor: not-allowed;
  opacity: 0.5;
}
```

## Creating a Navbar and branding

Let's add some Brand/Logo text that will take us to our homepage - create a new `<Link>` to home, with a className of `nav-brand`:

```jsx
<Link className="nav-brand" to="/">App Name</Link>
```

Now let's use flexbox to create a nicer looking navbar with a hover effect on our links:

```css
nav {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 16px 24px;
  background-color: var(--color-surface);
  border-bottom: 1px solid var(--color-border);
}

nav ul {
  display: flex;
  gap: 16px;
  margin: 0;
  padding: 0;
  list-style: none;
}

nav a:hover {
  color: var(--color-primary);
  /* background-color: var(--color-primary-soft); */
}
```