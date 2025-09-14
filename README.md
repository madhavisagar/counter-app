# Assignment-2 Counter Application

A beautiful React counter application showcasing both Class and Function components side by side.

## Features

- ✨ **Attractive UI** with modern gradient design and smooth animations
- 🔒 **Minimum value constraint** - counters cannot go below 0
- 🏗️ **Dual Implementation** - Both Class and Function components
- 📱 **Responsive design** - Works on desktop and mobile
- 🎯 **Clean Architecture** - Proper component separation

## Components

### Class Component Counter
- Traditional React class-based component
- Uses `this.state` and `this.setState()` for state management
- Includes increment, decrement, and reset functionality

### Function Component Counter  
- Modern React functional component
- Uses React Hooks (`useState`) for state management
- Same functionality as class component

## How to Run

### Prerequisites
- Node.js (version 14.0 or higher)
- npm (comes with Node.js)

### Installation & Running
1. Open terminal/command prompt in the project folder
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm start
   ```
4. Open your browser to `http://localhost:3000`
5. The app will automatically reload when you make changes!

## Project Structure

```
counterAPP/
├── public/
│   └── index.html          # HTML template
├── src/
│   ├── App.js              # Main App component
│   ├── App.css             # App-specific styles
│   ├── ClassCounter.js     # Class-based counter component
│   ├── FunctionCounter.js  # Function-based counter component
│   ├── Counter.css         # Counter components styling
│   ├── index.js            # App entry point
│   └── index.css           # Global styles
├── package.json            # Project configuration & dependencies
└── README.md               # Documentation
```

## Requirements Met

✅ Attractive UI with modern design  
✅ Counter cannot go below 0  
✅ Proper heading for both Class and Function components  
✅ Both components displayed in a row layout  
✅ Main heading "Assignment-2 Counter Application"

## Technologies Used

- React 18 with Hooks
- Create React App (react-scripts)
- Modern ES6+ JavaScript
- CSS3 with Flexbox & modern features
- JSX for component templating

## Available Scripts

- `npm start` - Runs the app in development mode on http://localhost:3000
- `npm run build` - Builds the app for production
- `npm test` - Launches the test runner
- `npm run eject` - Ejects from Create React App (one-way operation)

Enjoy your beautiful counter application! 🎉
