# ⚡ SpeedType: High-Performance Typing Tester

[![GitHub License](https://img.shields.io/github/license/parths19/speed_tester?style=flat-square&color=6366f1)](LICENSE)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

**SpeedType** is a minimalist, professional-grade typing speed tester designed to help developers and students track their WPM (Words Per Minute) and accuracy with a sleek, distraction-free interface.

🔗 **Repository:** [github.com/parths19/speed_tester](https://github.com/parths19/speed_tester)

---

## ✨ Key Features

- **🕒 Real-time Analytics:** Live tracking of WPM, Accuracy, and Character count as you type.
- **🎯 Precision Logic:** Advanced algorithm that calculates accuracy by comparing input strings with the source text in real-time.
- **⌨️ Minimalist UI:** A "Cyber-Dark" theme designed to reduce visual clutter and maximize focus.
- **🔄 Dynamic Text Generation:** Randomized text samples to ensure every test provides a unique challenge.
- **📱 Responsive Design:** Fully optimized for different screen sizes, ensuring a smooth experience across devices.

---

## 🛠️ Tech Stack

| Category | Tools |
| :--- | :--- |
| **Framework** | React 19 |
| **Logic** | JavaScript (Strict Mode) |
| **Styling** | Tailwind CSS, Lucide Icons |
| **State Management** | React Hooks (useState, useEffect, useRef) |


---

## 🚀 Technical Challenges Overcome

### 1. Accurate WPM Calculation
Implemented a standardized WPM formula: `(Characters / 5) / Time`. This ensures consistent results regardless of the length of the words typed.

### 2. Low-Latency Input Handling
Used `useRef` and optimized React renders to ensure that even at typing speeds of 100+ WPM, there is zero "input lag" in the UI.

### 3. State Synchronization
Managed complex countdown timers and results states to ensure the test stops exactly when the timer hits zero, preventing "extra" character counts.

---

## 📦 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/parths19/speed_tester.git](https://github.com/parths19/speed_tester.git)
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

---
Developed with ⚡ by Parth Shrivastava.
