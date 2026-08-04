## 1. Install Ant Design

```bash
npm install antd
```

We can wrap the form in Ant Design’s `Spin`. Its `spinning` prop controls whether the loading state appears, and wrapping children creates an embedded loading state over that content. ([Ant Design][1])

## 2. Update `SignUpForm.jsx`

```jsx
import { useState } from 'react'
import { useNavigate } from 'react-router'
import { Spin } from 'antd'

import { signUp } from '../services/auth'
import './AuthForm.css'

const SignUpForm = () => {
  const navigate = useNavigate()

  const initialState = {
    username: '',
    password: '',
    confirmPassword: '',
  }

  const [formData, setFormData] = useState(initialState)

  const [feedback, setFeedback] = useState({
    message: '',
    type: '',
  })

  const [isSubmitting, setIsSubmitting] = useState(false)

  const handleChange = (event) => {
    setFeedback({
      message: '',
      type: '',
    })

    setFormData({
      ...formData,
      [event.target.name]: event.target.value,
    })
  }

  const handleSubmit = async (event) => {
    event.preventDefault()

    setIsSubmitting(true)

    try {
      await signUp({
        username: formData.username.trim(),
        password: formData.password,
      })

      setFormData(initialState)

      setFeedback({
        message: 'Account created successfully.',
        type: 'success',
      })

      // Once the sign-in page exists, we could use:
      // navigate('/sign-in')
    } catch (err) {
      setFeedback({
        message: err.message,
        type: 'error',
      })
    } finally {
      setIsSubmitting(false)
    }
  }

  const isFormValid = Boolean(
    formData.username.trim() &&
    formData.password &&
    formData.password === formData.confirmPassword
  )

  const passwordsDoNotMatch =
    formData.confirmPassword &&
    formData.password !== formData.confirmPassword

  return (
    <section className="auth-page">
      <div className="auth-card">
        <header className="auth-header">
          <h1>Create an account</h1>
          <p>Enter your details to get started.</p>
        </header>

        {feedback.message && (
          <p
            className={`auth-feedback auth-feedback--${feedback.type}`}
            role={feedback.type === 'error' ? 'alert' : 'status'}
          >
            {feedback.message}
          </p>
        )}

        <Spin spinning={isSubmitting}>
          <form className="auth-form" onSubmit={handleSubmit}>
            <div className="auth-field">
              <label htmlFor="username">Username</label>

              <input
                id="username"
                type="text"
                name="username"
                value={formData.username}
                onChange={handleChange}
                autoComplete="username"
                placeholder="Choose a username"
                required
              />
            </div>

            <div className="auth-field">
              <label htmlFor="password">Password</label>

              <input
                id="password"
                type="password"
                name="password"
                value={formData.password}
                onChange={handleChange}
                autoComplete="new-password"
                placeholder="Create a password"
                required
              />
            </div>

            <div className="auth-field">
              <label htmlFor="confirmPassword">Confirm password</label>

              <input
                id="confirmPassword"
                type="password"
                name="confirmPassword"
                value={formData.confirmPassword}
                onChange={handleChange}
                autoComplete="new-password"
                placeholder="Enter your password again"
                required
              />

              {passwordsDoNotMatch && (
                <p className="auth-field-error">
                  Passwords do not match.
                </p>
              )}
            </div>

            <div className="auth-actions">
              <button
                className="auth-button auth-button--primary"
                type="submit"
                disabled={!isFormValid || isSubmitting}
              >
                Sign Up
              </button>

              <button
                className="auth-button auth-button--secondary"
                type="button"
                onClick={() => navigate('/')}
                disabled={isSubmitting}
              >
                Cancel
              </button>
            </div>
          </form>
        </Spin>
      </div>
    </section>
  )
}

export default SignUpForm
```

### Why exclude `confirmPassword` from `signUp()`?

`confirmPassword` is only needed by the frontend to check that the user typed the same password twice. The backend only needs:

```js
{
  username,
  password,
}
```

## 3. Create `pages/AuthForm.css`

I would call this `AuthForm.css` rather than `SignUpForm.css` because the sign-in page can reuse most of these classes later.

```css
.auth-page {
  display: flex;
  justify-content: center;
  width: 100%;
}

.auth-card {
  width: 100%;
  max-width: 440px;
  padding: 32px;
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 16px;
  box-shadow: 0 12px 32px rgba(31, 41, 55, 0.08);
}

.auth-header {
  margin-bottom: 24px;
  text-align: center;
}

.auth-header h1 {
  margin-bottom: 8px;
  font-size: 2rem;
  line-height: 1.2;
}

.auth-header p {
  margin-bottom: 0;
  color: var(--color-text-light);
}

.auth-form {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.auth-field {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.auth-field label {
  font-size: 0.95rem;
  font-weight: 600;
}

.auth-field input {
  width: 100%;
  padding: 12px 14px;
  color: var(--color-text);
  background-color: var(--color-surface);
  border: 1px solid var(--color-border);
  border-radius: 8px;
  transition:
    border-color 0.2s,
    box-shadow 0.2s;
}

.auth-field input::placeholder {
  color: var(--color-text-light);
}

.auth-field input:hover {
  border-color: var(--color-primary);
}

.auth-field input:focus {
  border-color: var(--color-primary);
  outline: 3px solid var(--color-primary-soft);
}

.auth-field-error {
  margin: 0;
  color: var(--color-error);
  font-size: 0.875rem;
}

.auth-feedback {
  margin-bottom: 20px;
  padding: 12px 14px;
  border-radius: 8px;
  font-size: 0.95rem;
}

.auth-feedback--error {
  color: var(--color-error);
  background-color: #fef2f2;
  border: 1px solid #fecaca;
}

.auth-feedback--success {
  color: var(--color-success);
  background-color: #f0fdf4;
  border: 1px solid #bbf7d0;
}

.auth-actions {
  display: flex;
  gap: 12px;
  margin-top: 4px;
}

.auth-button {
  flex: 1;
  padding: 12px 18px;
  border: 1px solid transparent;
  border-radius: 8px;
  font-weight: 600;
  transition:
    background-color 0.2s,
    border-color 0.2s,
    transform 0.1s;
}

.auth-button:hover:not(:disabled) {
  transform: translateY(-1px);
}

.auth-button:active:not(:disabled) {
  transform: translateY(0);
}

.auth-button:disabled {
  cursor: not-allowed;
  opacity: 0.55;
}

.auth-button--primary {
  color: white;
  background-color: var(--color-primary);
}

.auth-button--primary:hover:not(:disabled) {
  background-color: var(--color-primary-dark);
}

.auth-button--secondary {
  color: var(--color-text);
  background-color: var(--color-surface);
  border-color: var(--color-border);
}

.auth-button--secondary:hover:not(:disabled) {
  background-color: var(--color-background);
  border-color: var(--color-text-light);
}

@media (max-width: 480px) {
  .auth-card {
    padding: 24px 20px;
  }

  .auth-header h1 {
    font-size: 1.75rem;
  }

  .auth-actions {
    flex-direction: column;
  }
}
```

## 4. Add two variables to `index.css`

Add these alongside the other variables in `:root`:

```css
:root {
  /* Existing variables... */

  --color-primary-soft: #e0e7ff;
  --color-success: #15803d;
}
```

`--color-primary-soft` controls the input focus outline. Students changing the primary theme color should also change its softer matching color.

For example, a green theme could use:

```css
--color-primary: #15803d;
--color-primary-dark: #166534;
--color-primary-soft: #dcfce7;
```

The future `SignInForm` can import the same `AuthForm.css` and use the same `auth-page`, `auth-card`, `auth-form`, `auth-field`, and button classes.

[1]: https://ant.design/components/spin/ "Spin - Ant Design"
