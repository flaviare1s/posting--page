# Posting Page

[![pt-BR](https://img.shields.io/badge/lang-pt--BR-green.svg)](README.md)
[![en](https://img.shields.io/badge/lang-en-red.svg)](README.en.md)

A simple and elegant web application for creating and publishing posts, integrated with the JSONPlaceholder API. This project simulates the post creation functionality similar to social networks like Facebook and LinkedIn.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## ✨ Features

- ✏️ Create posts with title and content
- 🔌 REST API integration (JSONPlaceholder)
- 👁️ Real-time post preview
- ✅ Visual success/error feedback
- 📱 Responsive and adaptive design
- ♿ Accessibility with ARIA attributes
- 🎨 Modern interface with gradients and animations

## 🛠️ Technologies Used

- **HTML5** - Semantic structure
- **CSS3** - Styling and responsiveness
- **JavaScript (ES6+)** - Logic and API integration
- **Fetch API** - HTTP requests
- **JSONPlaceholder** - REST API for testing

## 🚀 How to Run

### Option 1: Live Server (Recommended)

1. Clone or download this repository:

```bash
git clone https://github.com/flaviare1s/posting--page.git
cd posting--page
```

2. Open the project in Visual Studio Code

3. Install the **Live Server** extension (if you don't have it yet)

4. Right-click on the `index.html` file

5. Select "Open with Live Server"

### Option 2: Open Directly in Browser

1. Navigate to the project folder

2. Double-click the `index.html` file

3. The project will open in your default browser

## 📂 Project Structure

```
posting--page/
│
├── index.html          # HTML page structure
├── style.css           # Styles and layout
├── main.js             # JavaScript logic and API integration
├── README.md           # Project documentation (Portuguese)
└── README.en.md        # Project documentation (English)
```

## 💡 How to Use

1. **Enter the Title**: Type the title of your post in the first field

2. **Write the Content**: Type the post content in the text area

3. **Publish**: Click the "Publicar Post" button

4. **View**: See the preview of your post in the card on the right

5. **Confirmation**: A success message will appear with the ID of the created post

## 🔌 API Integration

The application uses the JSONPlaceholder API to simulate POST requests:

- **URL**: `https://jsonplaceholder.typicode.com/posts`
- **Method**: POST
- **Headers**: `Content-type: application/json; charset=UTF-8`
- **Body**: JSON object with title, body, and userId

### Request Example:

```javascript
const data = {
  title: "My Title",
  body: "My content",
  userId: 1,
};

fetch("https://jsonplaceholder.typicode.com/posts", {
  method: "POST",
  body: JSON.stringify(data),
  headers: {
    "Content-type": "application/json; charset=UTF-8",
  },
});
```

## 🎨 Design Features

- Modern gradient in orange tones
- Cards with soft shadows
- Smooth button animations
- Responsive mobile layout
- Clean and readable typography
- Visual feedback for interactions

## ⚡ Extra Features Implemented

- **Real-Time Preview**: View the post as you type
- **Field Validation**: Prevents submission of empty fields
- **Status Feedback**: Success, error, and loading messages
- **Auto-Clear**: Form is reset after successful publication
- **Console Logging**: Logs for debugging and tracking

## 📱 Responsiveness

The project is fully responsive and adapts to different screen sizes:

- **Desktop**: Two-column layout
- **Tablet/Mobile**: Stacked single-column layout

## ⚠️ Error Handling

The application has error handling for:

- API request failures
- Empty fields
- Connection issues
- Invalid responses

## 📚 Learning and Applied Concepts

This project was developed as part of the DEVstart course track 2 certification project, applying fundamental web development concepts:

- **DOM Manipulation**: Selection and modification of HTML elements
- **Event Listeners**: Capturing and handling user events
- **Async/Await**: Modern asynchronous requests
- **Fetch API**: REST API integration
- **ES6+ Features**: Arrow functions, template literals, destructuring
- **CSS Grid & Flexbox**: Modern responsive layout
- **Best Practices**: Clean, semantic, and accessible code

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests.

## Deploy

https://flaviare1s.github.io/posting--page/

## 📝 License

This project is open source and available under the MIT License.

## 👤 Author

**Flavio Reis**

- GitHub: [@flaviare1s](https://github.com/flaviare1s)

---

⭐ If this project was helpful to you, consider giving it a star!

## 🇧🇷 [Versão em Português](README.md)
