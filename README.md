# 🌤️ Weather App - React

A beautiful and responsive weather application built with React that provides real-time weather information for cities worldwide.


## ✨ Features

- 🔍 **City Search** - Get weather data for any city
- 🌡️ **Temperature Display** - Shows current temperature in Celsius
- 💧 **Humidity Information** - Displays current humidity percentage
- 💨 **Wind Speed** - Shows wind speed in appropriate units
- 🌤️ **Weather Icons** - Dynamic icons based on weather conditions
- 📱 **Responsive Design** - Works on all device sizes
- 🎨 **Modern UI** - Gradient background with clean layout

## 🛠️ Technologies Used

- **React** - Frontend framework
- **Vite** - Build tool and development server
- **CSS3** - Styling with modern CSS features
- **OpenWeatherMap API** - Weather data provider
- **Git & GitHub** - Version control



## 🔧 Installation & Setup

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn
- OpenWeatherMap API key

### Steps to Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/Maham38/Weather_App_usingReact.git
   cd Weather_App_usingReact
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:
   ```env
   VITE_APP_ID=your_openweathermap_api_key_here
   ```

4. **Get an API key**
   - Sign up at [OpenWeatherMap](https://openweathermap.org/api)
   - Get your free API key
   - Add it to the `.env` file

5. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

6. **Open in browser**
   Navigate to `http://localhost:5173`

## 🎯 How to Use

1. **Default View**: The app loads with New York's weather by default
2. **Search for City**: Type any city name in the search bar
3. **Get Results**: Click the search icon or press Enter
4. **View Details**: See temperature, humidity, wind speed, and weather icon

## 🌤️ Weather Conditions Supported

- ☀️ Clear sky
- ⛅ Few clouds
- ☁️ Cloudy
- 🌧️ Rain
- 🌦️ Drizzle
- ❄️ Snow
- 💨 Windy

## 🔐 API Configuration

The app uses OpenWeatherMap API with the following configuration:
- **Base URL**: `https://api.openweathermap.org/data/2.5/weather`
- **Units**: Metric (Celsius)
- **Parameters**: City name, API key
- **Response**: JSON format with weather data

## 📱 Responsive Design

The app is designed to work on:
- Desktop (1024px and above)
- Tablet (768px - 1023px)
- Mobile (up to 767px)



---

⭐ **If you found this project helpful, please give it a star!** ⭐
