# VitalIndex– Personalized Body Mass Analyzer

A simple and elegant Body Mass Index (BMI) Calculator built using Node.js and Express.js.
This web application allows users to enter their name, height (in meters), and weight (in kilograms) to calculate their BMI and instantly view their health category with a clean, responsive interface.

## Project Overview

This project demonstrates:

- Backend development using Express.js
- Handling form data using body-parser
- Dynamic HTML rendering with template literals
- BMI calculation logic
- Conditional category classification
- Basic UI styling using embedded CSS

## BMI Formula

BMI is calculated using:

    BMI = Weight (kg) / (Height (m) × Height (m))

### BMI Categories

| Category      | BMI Range      |
|--------------|---------------|
| Underweight  | < 18.5        |
| Normal       | 18.5 – 24.9   |
| Overweight   | 25 – 29.9     |
| Obese        | ≥ 30          |

## Features

- Clean and simple UI
- Personalized greeting using user's name
- Accurate BMI calculation
- Color-coded BMI category display
- Reference table for BMI classification
- Option to calculate again

## Tech Stack

- Node.js
- Express.js
- Body-Parser
- HTML
- CSS

## Project Structure

```
BMI-Calculator/
│
├── app.js
├── package.json
└── README.md
```

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/naveena-zen/bmi-calculator.git
```

### 2. Navigate to Project Folder

```
cd bmi-calculator
```

### 3. Install Dependencies

```
npm install
```

### 4. Run the Application

```
node app.js
```

### 5. Open in Browser

Visit:

```
http://localhost:3000
```

## Application Flow

1. User enters name, height, and weight.
2. Form submits data via POST request.
3. Server calculates BMI.
4. BMI category is determined.
5. Result page is displayed dynamically.

## Learning Outcomes

- Understanding Express routing
- Middleware usage
- Handling POST requests
- Server-side rendering with template literals
- Basic health metric implementation

## Future Improvements

- Add proper input validation
- Add metric/imperial unit toggle
- Store results in database
- Add authentication
- Deploy to cloud (Render / Railway / Vercel)
