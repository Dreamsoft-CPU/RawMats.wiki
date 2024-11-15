# Coding with Test-driven Development
## What is test-driven development?
**Test-driven development** is a process of creating tests before actually creating the code for the project itself. It is a cycle of writing tests, running the tests, coding the actual code that aims to pass the test, running the tests to make sure it passes, and then the cycle starts over and over again.

> [!IMPORTANT]  
> We are current following this format as we are basing off a high-fidelity design. If we code the tests first that base off the UI/UX design we have made, we ensure our application's code actually follows the design we have made for it.

### Why are we following this format?


### Dependencies
- Jest
- React-testing-library
- Of course, Next.js

## Process example
The repository already includes the dependencies and have already been set up for the environment of the project itself. To take you through the process, and yes this is for the development team, here is an example.

We are gonna create an example LoginButton component.
```ts
import React from 'react'

const LoginButton = () => {
  return (
    <div>LoginButton</div>
  )
}

export default LoginButton
```

Now we create a LoginButton test file in the "__tests__" folder and import screen, render, fireEvent as we intend to test that its components render on the screen, and then the LoginButton actually works when it is clicked.
```ts
import { screen, render, fireEvent } from '@testing-library/react'

describe('Login Button', () => {
  it('should render', () => {
    expect(true).toBe(true)
  })
})

```

Let's write a test, and run it:
```ts

describe('Login Button', () => {
  it('should render on screen', () => {
    render(<LoginButton />)
    const button = screen.getByRole('button', { name: /login/i })
    expect(button).toBeInTheDocument()
  })
```

And you'd expect it to fail because there's nothing in the button component yet.
![image](https://github.com/user-attachments/assets/bd6b9714-34cf-48aa-bb51-edc3f7c639ab)

Let's write a few tests to test the functionality including the POST request.
```ts
describe('Login Button', () => {
  it('should render on screen', () => {
    render(<LoginButton />)
    const button = screen.getByRole('button', { name: /login/i })
    expect(button).toBeInTheDocument()
  })

  it('should have primary background color and white text', () => {
    render(<LoginButton />)
    const button = screen.getByRole('button', { name: /login/i })
    expect(button).toHaveClass('bg-primary text-white')
  })

  it('should fire an event when clicked', () => {
    const mockOnClick = jest.fn()
    render(<LoginButton onClick={mockOnClick} />)
    const button = screen.getByRole('button', { name: /login/i })
    fireEvent.click(button)
    expect(mockOnClick).toHaveBeenCalledTimes(1)
  })

  it('should send a POST request with email and password when clicked', async () => {
    const mockEmail = 'test@example.com'
    const mockPassword = 'password123'
    render(<LoginButton email={mockEmail} password={mockPassword} />)
    const button = screen.getByRole('button', { name: /login/i })
    fireEvent.click(button)

    expect(global.fetch).toHaveBeenCalledWith('/api/login', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ email: mockEmail, password: mockPassword }),
    })
  })
})
```

You'll run it again and it fails. Now let's code the actual code that aims to pass these tests.
```ts
'use client'

import { useState } from 'react'
import { Button } from "@/components/ui/button"

interface LoginButtonProps {
  email?: string
  password?: string
  onClick?: () => void
}

export default function LoginButton({ 
  email = '', 
  password = '', 
  onClick 
}: LoginButtonProps = {}) {
  const [isLoading, setIsLoading] = useState(false)

  const handleLogin = async () => {
    if (!email || !password) {
      console.error('Email and password are required')
      return
    }

    setIsLoading(true)
    try {
      const response = await fetch('/api/login', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({ email, password }),
      })

      const data = await response.json()
      
      if (data.success) {
        console.log('Login successful')
      } else {
        console.error('Login failed')
      }

      onClick?.()
    } catch (error) {
      console.error('Login error:', error)
    } finally {
      setIsLoading(false)
    }
  }

  return (
    <Button 
      onClick={handleLogin} 
      className="bg-primary text-white hover:bg-primary/90" 
      disabled={isLoading || !email || !password}
    >
      {isLoading ? 'Logging in...' : 'Login'}
    </Button>
  )
}
```

Now all the tests pass! You can now move on to the next component, but still start with the same process.
![image](https://github.com/user-attachments/assets/8694a2fb-a99a-447d-a2bd-314f3bb64f88)

## Extras
It would also be good if you have coverage reports just like in the last image given. It will be useful to check how many lines in your code you actually covered. More coverage, better results. Thank you for reading this page. Happy coding!



