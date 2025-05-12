
# Typing Speed Tester using React

This is a simple **Typing Speed Tester** built using **ReactJS**. It allows users to test their typing speed by displaying a random sentence which the user has to type. Once typing is complete, the app calculates **Words Per Minute (WPM)** and **accuracy**.

---

## 🚀 Features

- Displays a random sentence to type.
- Calculates and displays:
  - Typing Speed (Words Per Minute)
  - Accuracy (%)
  - Total Characters Typed
- Reset functionality to retake the test.

---

## 🛠️ Tech Stack

- **Frontend:** ReactJS
- **Styling:** CSS

---

## 📦 Installation

Follow these steps to set up the project locally:

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/your-username/typing-speed-tester.git
   cd typing-speed-tester
   ```

2. **Install Dependencies:**
   ```bash
   npm install
   ```

3. **Start the Development Server:**
   ```bash
   npm start
   ```

4. Open your browser and visit: `http://localhost:3000`

---

## 📁 Project Structure

```
typing-speed-tester/
├── public/
│   └── index.html
├── src/
│   ├── App.js
│   ├── index.js
│   └── App.css
├── package.json
└── README.md
```

---

## 🧠 How It Works

1. A random sentence is chosen from a predefined array.
2. User types into a text box.
3. Upon completion, WPM and accuracy are calculated using:
   - **WPM = (Words Typed / Time in Minutes)**
   - **Accuracy = (Correct Characters / Total Characters Typed) * 100**

---


## 📃 License

This project is licensed under the [MIT License](LICENSE).
