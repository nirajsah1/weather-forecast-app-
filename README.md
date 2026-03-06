# weather-forecast-app-
Weather Forecast Web Application using HTML, CSS, Java-Script

🌦 Weather Forecast Web Application
Project Overview
The Weather Forecast Web Application is a web-based application that allows users to check real-time weather information for any city.
The application uses the OpenWeatherMap API to fetch live weather data and displays details such as temperature, weather condition, wind speed, and current date & time.
This project is built using HTML, CSS, JavaScript, and jQuery.

Features
•	 Search weather by city name
•	 Display current temperature in Celsius
•	 Show weather description (cloudy, clear, rain, etc.)
•	 Display wind speed
•	 Show current date and time
•	 Clean and responsive user interface
•	 Animated weather display

🛠Technologies Used
•	HTML5 – Structure of the web page
•	CSS3 – Styling and layout
•	JavaScript – Application logic
•	jQuery – DOM manipulation and API call handling
•	Moment.js – Date and time formatting
•	OpenWeatherMap API – Fetch real-time weather data

 Project Structure
weather-forecast-app
│
├── index.html      # Main webpage
├── style.css       # Styling of the application
├── script.js       # Weather API logic
└── README.md       # Project documentation

How It Works
1.	The user enters a city name in the input field.
2.	When the Get Weather button is clicked, a request is sent to the OpenWeatherMap API.
3.	The API returns weather data in JSON format.
4.	JavaScript processes the data and displays:
o	City name
o	Current temperature
o	Weather description
o	Wind speed
o	Weather icon
o	Current date and time

Application Preview
Weather information displayed in a card-style interface with animated effects.

 API Used
OpenWeatherMap API
https://openweathermap.org/api

How to Run the Project
Method 1: Run Locally
1.	Download or clone the repository
git clone https://github.com/yourusername/weather-forecast-app.git
2.	Open the project folder.
3.	Run the project by opening:
index.html
in any web browser.

Method 2: Run via GitHub Pages
After uploading the project to GitHub, enable GitHub Pages from repository settings to run the application online.

 API Key Setup
1.	Create an account on OpenWeatherMap.
2.	Generate a free API key.
3.	Replace the API key in script.js:
const apiKey = "YOUR_API_KEY";

 Future Improvements
•	5-day weather forecast
•	Temperature unit conversion (°C / °F)
•	Location-based weather detection
•	Mobile responsive design
•	Dark mode UI

 Author
Niraj Kumar
B.Tech Computer Science (2023–2027)


