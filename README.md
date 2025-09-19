# oddball-code-challenge-repo-1758248814543-sampson-full-stack

# Coding Challenge

## Problem Description
Hello Bryce! In this challenge, you will be tasked to demonstrate your skills for a full stack position at Wilcore. This challenge is designed to be appropriate for junior level developers. You will create a simple web application that includes both front-end and back-end components.

## Requirements
1. Build a front-end application using React that allows users to submit a form with their name and email.
2. Create a back-end API using Ruby on Rails that handles the form submission and stores the data.
3. Ensure the application uses validation for both the front-end and back-end.
4. The application should return a success message upon successful submission.

## Technical Specifications  
- You will be using JavaScript for the front-end (React) and Ruby on Rails for the back-end.
- The application should adhere to basic accessibility standards.
- The front-end should make REST API calls to the back-end to submit the form data.
- The application should be completable in 90 minutes.

## Starter Files

### File 1: `app/controllers/form_controller.rb`
```ruby
class FormController < ApplicationController
  def create
    user = User.new(user_params)
    if user.save
      render json: { message: 'Form submitted successfully!' }, status: :created
    else
      render json: { errors: user.errors.full_messages }, status: :unprocessable_entity
    end
  end

  private
  def user_params
    params.require(:user).permit(:name, :email)
  end
end
```

### File 2: `app/views/form/index.html.erb`
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Form Submission</title>
</head>
<body>
    <div id="app"></div>
    <script src="app.js"></script>
</body>
</html>
```

### File 3: `src/App.js`
```javascript
import React, { useState } from 'react';

function App() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [message, setMessage] = useState('');

  const handleSubmit = async (e) => {
    e.preventDefault();
    const response = await fetch('/form', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ user: { name, email } }),
    });

    if (response.ok) {
      setMessage('Form submitted successfully!');
    } else {
      const errorData = await response.json();
      setMessage('Error: ' + errorData.errors.join(', '));
    }
  };

  return (
    <div>
      <h1>Submit Your Information</h1>
      <form onSubmit={handleSubmit}>
        <input 
          type="text" 
          placeholder="Name" 
          value={name} 
          onChange={(e) => setName(e.target.value)} 
          required 
        />
        <input 
          type="email" 
          placeholder="Email" 
          value={email} 
          onChange={(e) => setEmail(e.target.value)} 
          required 
        />
        <button type="submit">Submit</button>
      </form>
      {message && <p>{message}</p>}
    </div>
  );
}

export default App;
```

## Sample Data (if applicable)
For testing purposes, you can use the following sample data:
```json
{
  "user": {
    "name": "John Doe",
    "email": "john.doe@example.com"
  }
}
```

## Evaluation Criteria
- Correctness: The application should function correctly with successful form submissions.
- Code Quality: Code should be clean, well-structured, and easy to understand.
- Accessibility: The application should incorporate basic accessibility features.

## Submission Instructions
Please submit your completed project as a ZIP file containing all relevant code files, including the back-end and front-end components. Ensure that the application can be run using standard Ruby on Rails and React setup commands.