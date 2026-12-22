# 🌦️ Weather App

A responsive weather application that displays real-time weather information and a 5-day forecast using the OpenWeather API.

The application uses a Cloudflare Workers backend to securely handle API requests without exposing the API key in the frontend code.

## 📌 About the Project

The Weather App is a web-based application developed using HTML, CSS, and JavaScript. It allows users to search for a city and view its current weather information using real-time data from the OpenWeather API.

The project helped me practise front-end web development, API integration, and JavaScript concepts.

## ✨ Features

- 🌍 Search weather information by city name.
- 🌡️ Display current temperature.
- ☁️ Show current weather conditions.
- 💧 Display humidity levels.
- 💨 Display wind speed.
- 📅 Show a 5-day weather forecast.
- 🌤️ Display weather icons based on weather conditions.
- 📱 Responsive design for different screen sizes.
- ⚡ Fetch real-time weather information through the backend API.
- ❌ Display error messages for invalid city names.

## 🛠️ Technologies Used

- **HTML5** – Structure of the application.
- **CSS3** – Styling and responsive design.
- **JavaScript** – Application logic and backend API communication.
- **Cloudflare Workers** – Handles backend API requests.
- **OpenWeather API** – Provides real-time weather information and forecast data.
- **GitHub Pages** – Hosts the frontend application.

## 📂 Project Structure



```text
weather-app/
│
├── index.html       # Main webpage structure
├── style.css        # Styling and layout
├── script.js        # Weather app functionality
└── README.md        # Project documentation
```


## Project Screenshot

![Weather App Screenshot](IMG_20261208_160816.jpg)

## Security

- The OpenWeather API key is not stored in the frontend code.
- API requests are handled through a Cloudflare Worker backend.
- The API key is securely stored as a Cloudflare Worker secret named "OPENWEATHER_API_KEY".
- CORS and rate limiting are configured in the backend to help protect the API.

## How to Run the Project

1. Open the live Weather App using the link below.
2. Enter a city name in the search box.
3. Click the Search button to view current weather information.
4. Use the Refresh Weather button to update the weather.
5. Click Use My Location to get weather information for your current location.

**Live Application:** [Open Weather App](https://gumauma2006-sketch.github.io/weather-app/)

## Author

**G. Umadevi**  
B.Tech – Computer Science and Engineering

**GitHub:** [gumauma2006-sketch](https://github.com/gumauma2006-sketch)

This project was developed to gain practical experience in frontend development, API integration, responsive web design, and backend communication.
