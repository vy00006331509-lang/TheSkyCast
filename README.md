<!-- Animated header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1220,50:123B63,100:38BDF8&height=190&section=header&text=SkyCast&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=36" alt="SkyCast animated header" width="100%" />
</p><p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1000&color=38BDF8&center=true&vCenter=true&width=650&lines=Live+Weather+at+a+Glance;Search+Cities+Around+the+World;Hourly+%26+7-Day+Forecasts;Built+with+HTML%2C+CSS+%26+JavaScript" alt="Animated typing introduction" />
</p><p align="center">
  A clean, responsive weather dashboard for checking current conditions and forecasts around the world.
</p><p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Weather-Open--Meteo-38BDF8?style=for-the-badge" alt="Open-Meteo" />
</p>🌤️ About SkyCast
SkyCast is a single-page weather website that displays live weather conditions and forecasts in a modern dashboard. Search for a city or allow browser location access to check the weather where you are.
✨ Features
- 🌍 Search weather for cities around the world
- 📍 Detect weather using your current browser location
- 🌡️ Current temperature with °C / °F switching
- 💧 Humidity, wind speed and other weather details
- 🕒 Hourly weather forecast
- 📅 7-day weather forecast
- 🌅 Sunrise and sunset times
- 🔄 Automatic weather refresh every 15 minutes
- 📱 Responsive layout for desktop and mobile screens
🖥️ Run locally
No framework, build process, or API key is required.
1. Download or clone this repository.
2. Open the project folder in your code editor.
3. Open index.html in a modern browser, or run it using a local server.
Run with VS Code
Open index.html and select Open with Live Server (install the Live Server extension if needed).
Run with Python
From the project folder, run:
python -m http.server 8000
Then visit http://localhost:8000 in your browser.
Allow location access when prompted to use your current location. If you decline, SkyCast starts with Kanpur and you can search for another city.

☁️ Weather data & API
SkyCast uses the free Open-Meteo Forecast API and Geocoding API. The public, non-commercial endpoints used by this project do not require an API key. An active internet connection is required.
- Open-Meteo Forecast API documentation
- Open-Meteo Geocoding API documentation
📁 Project structure
skycast-weather-website/
├── index.html    # Website structure, styles and JavaScript
└── README.md     # Project documentation
🔐 Browser location note
Browser geolocation generally requires a secure context (HTTPS or localhost). If location detection does not work when opening the file directly, run the project with Live Server or another local server.
🤝 Contributing
Suggestions and improvements are welcome. Feel free to fork the repository and open a pull request.
📄 License
Add a license file before distributing the project under a specific open-source license.
<p align="center">
  <b>Made with ☁️ and JavaScript</b><br />
  <sub>Look up. Check the weather. Plan your day.</sub>
</p><p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:38BDF8,50:123B63,100:0B1220&height=100&section=footer" alt="Animated footer" width="100%" />
</p>
