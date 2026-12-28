# Currency-Converter-JS
# 💱 Currency Converter

A simple and responsive **Currency Converter** built using HTML, CSS, and JavaScript. This project allows users to convert currencies using exchange-rate data fetched from an external API.

## 🚀 Features

- **Real-Time Exchange Rates:** Fetches the latest available exchange-rate data through an external API.
- **Multiple Currencies:** Select currencies using interactive dropdown menus.
- **Country Flags:** Automatically updates country flags based on the selected currencies.
- **Instant Conversion:** Calculates the converted amount using JavaScript.
- **Default Currency Selection:** Starts with USD (US Dollar) to INR (Indian Rupee).
- **Input Validation:** Handles empty or negative amount inputs.
- **Error Handling:** Displays an error message if exchange-rate data cannot be retrieved.
- **Modern UI:** Features a clean interface with a midnight-blue and purple gradient background.

## 🛠️ Technologies Used

- **HTML5** – Structure of the application.
- **CSS3** – Styling, layout, gradients, and hover effects.
- **JavaScript** – Application logic, DOM manipulation, and asynchronous operations.
- **Fetch API** – Fetching exchange-rate data.
- **Currency API** – Providing exchange-rate information.
- **Flags API** – Displaying country flags.

## 📂 Project Structure

```text
Currency-Converter/
│
├── index.html       # Main HTML structure
├── style.css        # Styling and layout
├── codes.js         # Currency and country code mapping
├── app.js           # Currency conversion logic
│
└── README.md        # Project documentation
```

## ⚙️ How It Works

1. Enter the amount you want to convert.
2. Select the currency you want to convert from.
3. Select the currency you want to convert to.
4. Click the **Get Exchange Rate** button.
5. The application fetches exchange-rate data from the API.
6. The converted amount is displayed on the screen.

## 🌐 APIs Used

**1. Currency Exchange API**

Used to retrieve exchange-rate information.

API Source: ("https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies")

**2. Flags API**

Used to display country flags corresponding to selected currencies.

API Source: (https://flagsapi.com/${countryCode}/flat/64.png)


## 🎯 Learning Outcomes

Through this project, I practised:

- JavaScript DOM manipulation.
- Working with external APIs.
- Using Fetch API and async/await.
- Handling asynchronous JavaScript operations.
- Working with JSON data.
- Implementing input validation and error handling.
- Styling web applications using CSS.


## 👨‍💻 Author

**Md Yusuf**

GitHub: [Yusufk8114] (https://github.com/Yusufk8114/Currency-Converter-JS)

---

⭐ If you like this project, don't forget to give it a star!
