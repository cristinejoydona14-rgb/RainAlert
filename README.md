
# 🌧️ Rain Alert
### Interactive Rainfall Monitoring System

## About the Project

Rain Alert is a web-based Interactive Rainfall Monitoring System designed to provide weather information and rainfall monitoring for selected cities in the Philippines.

The system combines Leaflet.js and OpenWeather API to display current weather conditions, rainfall information, and weather forecasts through an interactive map.

## Objectives

- Provide accessible weather information for selected Philippine cities.
- Monitor rainfall conditions using an interactive map.
- Display current weather conditions and upcoming forecasts.
- Help users identify locations experiencing or expecting rain.
- Demonstrate the integration of web technologies and external APIs.

## System Features

### 1. Interactive Map
- Displays selected Philippine cities.
- Provides clickable city markers.
- Allows users to select locations directly on the map.
- Uses OpenStreetMap through Leaflet.js.

### 2. Current Weather Monitoring
Displays:
- Weather description
- Temperature
- Feels-like temperature
- Humidity
- Wind speed
- Rainfall amount during the last hour

### 3. 24-Hour Weather Forecast
- Displays forecasts in three-hour intervals.
- Shows temperature information.
- Displays probability of precipitation.
- Provides weather icons and forecast times.

### 4. Rain Alert System
- Detects current rainfall conditions.
- Identifies possible rainfall within the next nine hours.
- Displays warning messages.
- Updates alerts based on the selected location.

### 5. Weather Map Layers
The system provides five selectable map layers:

- Rainfall
- Clouds
- Temperature
- Wind
- Pressure

An opacity slider is also available to adjust the visibility of map layers.

### 6. City Rain Status
The system monitors the following cities:

1. Manila
2. Baguio City
3. Iloilo City
4. Cebu City
5. Tacloban City
6. Davao City
7. Zamboanga City
8. Cagayan de Oro
9. Malaybalay
10. Manolo Fortich

### 7. Automatic Weather Updates
- Refreshes monitored city information every 10 minutes.
- Uses temporary caching to reduce repeated API requests.
- Updates city markers based on their latest weather information.

## Technologies Used

| Technology | Description |
|---|---|
| HTML5 | Structures the webpage |
| CSS3 | Designs the interface |
| JavaScript | Handles system functionality |
| Leaflet.js | Creates the interactive map |
| OpenStreetMap | Provides map tiles |
| OpenWeather API | Provides weather and forecast data |

## Project Structure

```text
Rain-Alert/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## Installation and Setup

1. Download or clone the project repository.
2. Place all project files inside the same folder.
3. Open `index.html` using a web browser.
4. Obtain a valid API key from OpenWeather.
5. Enter the API key in the provided input field.
6. Start monitoring to load weather information.

## How to Use the System

1. Launch the Rain Alert website.
2. Enter your OpenWeather API key.
3. Press Start Monitoring.
4. Wait for the city weather information to appear.
5. Click a city marker to view its current weather.
6. Select another location on the map to check its weather.
7. Enable or disable weather map layers.
8. Adjust the opacity slider when needed.
9. Review the rainfall alerts and 24-hour forecast.

## System Requirements

- Computer or laptop
- Modern web browser
- Stable internet connection
- Valid OpenWeather API key

## Limitations and Security

- The system requires an internet connection.
- Weather information depends on OpenWeather API availability.
- Only configured cities are automatically monitored.
- The API key is entered and used in the browser, so it may be exposed. This version is intended for classroom demonstration. A production deployment should use a secure server-side proxy.

## Conclusion

Rain Alert demonstrates how HTML, CSS, JavaScript, interactive mapping, and weather APIs can work together to create a rainfall monitoring system. It provides users with an accessible way to view weather conditions, rainfall alerts, and forecasts for selected locations in the Philippines.

---

**Project Name:** Rain Alert: Interactive Rainfall Monitoring System

**Project Type:** Web-Based Application
