<h1>
  <span class="headline">JWT Authentication in React</span>
  <span class="subhead">Setup</span>
</h1>

## Set up the Express API

The app we're building in this lecture will require a back-end to handle requests from your React app. If you already have the Express API with JWT Authentication template set up, skip to the **Use an existing Express API with JWT Authentication template** section below. Otherwise, start from here and follow the steps to set up your development environment.


Move into the `~/code/ga/lectures/express-api-jwt-auth-template` directory:

```bash
cd ~/code/ga/lectures/express-api-jwt-auth-template
```

Open the project in VS Code:

```bash
code .
```

Open the integrated terminal in VS Code and run the server:

```bash
npm run dev
```

You should see a message that the Express app is ready and that you've connected to a MongoDB database. Troubleshoot any errors before continuing.

## Set up the React front-end

Return to your terminal window, and navigate to your `~/code/ga/lectures` directory:

```bash
cd ~/code/ga/lectures
```

Create a new Vite React application:

```bash
npm create vite@latest react-jwt-authentication-template -- --template react
```

Navigate into the project and install its dependencies:

```bash
cd react-jwt-authentication-template
npm install
```

We will also need to install React Router for this application:

```bash
npm i react-router
```

Open the project directory in VS Code:

```bash
code .
```

### Add environment variables

We need to create a `.env` file that will contain our backend URL:

```bash
touch .env
```

Then add the following line to the `.env` file:

```plaintext
VITE_BACK_END_SERVER_URL=http://localhost:3000
```

Also, add `.env` to the list in your `.gitignore` file so that our local version doesn't travel with the final deployed app.

### Clear `App.jsx`

Open the `App.jsx` file in the `src` directory and replace the contents of it with the following:

```jsx
// src/App.jsx

import Nav from './components/Nav'

const App = () => {
  
  return (
    <>
      <Nav />
      <h1>Hello, friend!</h1>
    </>
  );
};

export default App

```


### Replace `index.css`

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


### Create a `Nav`

Now let's create our `Nav` component. First, we'll need to create a `components` directory with a `Nav` directory inside it and a `Nav.jsx` component file inside it:

```bash
mkdir src/components
touch src/components/Nav.jsx
```

Add the following to the new `Nav` component:

```jsx
// src/components/Nav.jsx

const Nav = () => {
  return (
    <nav>
      <p>Navbar contents will go here.</p>
    </nav>
  )
}

export default Nav

```

**Import and render the `Nav` component that we just made in the `App` component.**

### Start the development server

To start the development server and view our app in the browser, we'll use the following command:

```bash
npm run dev
```

If you're not running any other React apps, you should see that `Vite` is available on port number 5173. Open your browser and navigate to [`http://localhost:5173/`](http://localhost:5173). You should see the text **Nav contents will go here** and a **Hello, friend!** heading on the page.

### GitHub setup

To add this project to GitHub, initialize a Git repository:

```bash
git init
git add .
git commit -m 'init commit'
```

Make a new repository on [GitHub](https://github.com/) named `react-jwt-auth-template`.

Link your local project to your remote GitHub repo:

```bash
git remote add origin https://github.com/<github-username>/react-jwt-auth-template.git
git push origin main
```

> 🚨 Do not copy the above command. It will not work. Your GitHub username will replace `<github-username>` (including the `<` and `>`) in the URL above.


