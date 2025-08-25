# oddball-code-challenge-repo-1756158968630

# Coding Challenge

## Problem Description
Hello Tanner Heffner! As a Full Stack Engineer at Wilcore, you will be tasked with developing form-related services and features for VA.gov. Your coding challenge will involve creating a simple form application using React and Ruby on Rails that adheres to accessibility standards and features dynamic schema-based forms.

You will need to implement a multi-step form that collects user information and validate the input data. Your solution should include front-end components built with React and a back-end API built with Ruby on Rails. The form should follow the VA Design System and be compliant with WCAG accessibility guidelines.

## Requirements
1. Build a multi-step form using React that allows users to input their personal information, including:
   - Name
   - Email
   - Phone Number
   - Address

2. Implement data validation to ensure:
   - The email must be in a valid format.
   - Phone number should only contain digits.
   - Required fields cannot be empty.

3. Develop a Ruby on Rails API to handle form submissions. The API should:
   - Accept JSON data from the front-end.
   - Store the submitted data in a database (you can use SQLite for simplicity).
   - Return appropriate success or error messages based on the submission status.

4. Ensure that the application is compliant with Section 508 accessibility standards.

5. Include unit tests for both the React components and the Rails API.

## Technical Specifications
- **Front-End**: React (using functional components and hooks)
- **Back-End**: Ruby on Rails (with RESTful API)
- **Database**: SQLite
- **Accessibility**: WCAG and Section 508 standards
- **Validation**: Use form validation libraries or custom validation logic
- **Testing**: Use Jest for React and RSpec for Rails

## Evaluation Criteria
- **Functionality**: Does the application work as intended? Does it meet the functional requirements?
- **Code Quality**: Is the code well-structured, readable, and maintainable? Are best practices followed?
- **Accessibility**: Does the form adhere to accessibility standards?
- **Testing**: Are there adequate unit tests for both the front-end and back-end?
- **User Experience**: Is the form user-friendly and intuitive?

## Submission Instructions
1. Fork this repository and clone it to your local machine.
2. Implement the challenge in your forked repository.
3. Once completed, push your changes to the repository.
4. Submit a pull request to the original repository along with a brief explanation of your implementation and any additional notes regarding your design choices or any challenges you faced.

---

# Starter Code Files

### `form_app/frontend/src/App.js`
```javascript
import React, { useState } from 'react';
import './App.css';

const App = () => {
    const [step, setStep] = useState(1);
    const [formData, setFormData] = useState({
        name: '',
        email: '',
        phone: '',
        address: ''
    });

    const handleChange = (e) => {
        setFormData({ ...formData, [e.target.name]: e.target.value });
    };

    const handleSubmit = async (e) => {
        e.preventDefault();
        // Add validation logic here
        await fetch('http://localhost:3000/api/forms', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify(formData)
        });
    };

    return (
        <div className="App">
            <h1>Multi-Step Form</h1>
            <form onSubmit={handleSubmit}>
                {step === 1 && (
                    <div>
                        <label>
                            Name:
                            <input type="text" name="name" value={formData.name} onChange={handleChange} required />
                        </label>
                        <button type="button" onClick={() => setStep(2)}>Next</button>
                    </div>
                )}
                {step === 2 && (
                    <div>
                        <label>
                            Email:
                            <input type="email" name="email" value={formData.email} onChange={handleChange} required />
                        </label>
                        <label>
                            Phone:
                            <input type="tel" name="phone" value={formData.phone} onChange={handleChange} required />
                        </label>
                        <button type="button" onClick={() => setStep(1)}>Back</button>
                        <button type="submit">Submit</button>
                    </div>
                )}
            </form>
        </div>
    );
};

export default App;
```

### `form_app/backend/app/controllers/forms_controller.rb`
```ruby
class FormsController < ApplicationController
  def create
    form_submission = FormSubmission.new(form_params)
    if form_submission.save
      render json: { message: 'Form submitted successfully!' }, status: :created
    else
      render json: { errors: form_submission.errors.full_messages }, status: :unprocessable_entity
    end
  end

  private

  def form_params
    params.require(:form_submission).permit(:name, :email, :phone, :address)
  end
end
```

### `form_app/backend/app/models/form_submission.rb`
```ruby
class FormSubmission < ApplicationRecord
  validates :name, presence: true
  validates :email, presence: true, format: { with: URI::MailTo::EMAIL_REGEXP }
  validates :phone, presence: true, numericality: true
  validates :address, presence: true
end
```

### Known Bugs
1. The email validation in the back-end does not handle edge cases such as missing "@" or domain parts.
2. The front-end does not display error messages when form submission fails; it should provide feedback to users.
3. The phone number field allows non-numeric characters despite validation.

Good luck, Tanner! Show us your skills as a Full Stack Engineer!