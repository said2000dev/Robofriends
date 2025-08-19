# Robot Search App 🤖

A simple and interactive React application that displays a collection of robot cards with search functionality. Users can browse through different robots and filter them using the search box.

## 🚀 Features

- **Robot Gallery**: Displays a collection of robot cards with unique avatars
- **Search Functionality**: Real-time search to filter robots by name
- **Responsive Design**: Clean and modern UI with Tachyons CSS framework
- **Scrollable Interface**: Smooth scrolling through the robot collection
- **Dynamic Avatars**: Each robot has a unique avatar generated from RoboHash

## 🛠️ Tech Stack

### Frontend
- **React** (18+) - JavaScript library for building user interfaces
- **React DOM** - DOM rendering for React components
- **Create React App** - Bootstrap and build tool

### Styling
- **Tachyons CSS** - Functional CSS framework for rapid UI development
- **Custom CSS** - Gradient backgrounds and additional styling

### APIs & External Services
- **RoboHash API** - Generates unique robot avatars based on user IDs

### Development Tools
- **Service Worker** - For offline capabilities and caching
- **ES6+ JavaScript** - Modern JavaScript features

## 📁 Project Structure

```
robot-app/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── Card.js          # Individual robot card component
│   │   ├── CardList.js      # Container for robot cards
│   │   ├── SearchBox.js     # Search input component
│   │   └── Scroll.js        # Scrollable container wrapper
│   ├── containers/
│   │   └── App.js           # Main application container
│   ├── data/
│   │   └── robots.js        # Mock robot data
│   ├── index.css            # Global styles
│   ├── index.js             # Application entry point
│   └── registerServiceWorker.js
└── README.md
```

## 🚦 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd robot-app
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Start the development server:
```bash
npm start
# or
yarn start
```

4. Open your browser and navigate to `http://localhost:3000`

### Building for Production

```bash
npm run build
# or
yarn build
```

## 🎨 Component Overview

### Card Component
Displays individual robot information including:
- Unique robot avatar from RoboHash
- Robot name and email
- Hover effects and styling

### SearchBox Component
- Real-time search input
- Filters robots by name as you type

### CardList Component
- Renders multiple Card components
- Maps through robot data array

### Scroll Component
- Provides scrollable container for the robot list
- Fixed height with custom scrollbar styling

## 🎯 Key Features Explained

### Dynamic Robot Avatars
Each robot gets a unique avatar generated using the RoboHash API:
```javascript
src={`https://robohash.org/${id}?size=200x200`}
```

### Search Functionality
The app filters robots in real-time based on the search input, making it easy to find specific robots by name.

### Responsive Design
Built with Tachyons CSS classes for:
- Responsive layout (`tc`, `dib`)
- Spacing (`pa3`, `ma2`)
- Colors and themes (`bg-light-green`, `bg-lightest-blue`)
- Interactive effects (`grow`, `shadow-5`)

## 🔧 Customization

You can easily customize the app by:
- Adding more robots to the `robots.js` file
- Modifying the card styling in `Card.js`
- Changing the search functionality in `SearchBox.js`
- Updating the gradient background in `index.css`

## 📝 License

This project is created for educational purposes and demonstration of React fundamentals.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements!

---

Built with ❤️ using React and modern web technologies