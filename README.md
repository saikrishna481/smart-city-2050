# smart-city-2050
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SMART CITY 2050</title>

<link rel="stylesheet"
href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css"/>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  padding: 20px;
  background: #061426;
  color: white;
  font-family: Arial, sans-serif;
  text-align: center;
}

header {
  padding: 25px 10px;
  border-bottom: 2px solid #00e5ff;
  margin-bottom: 25px;
}

h1 {
  color: #00e5ff;
  font-size: 34px;
}

.subtitle {
  color: #9bdfff;
}

.dashboard {
  display: grid;
  grid-template-columns:
  repeat(auto-fit,minmax(250px,1fr));
  gap: 18px;
  max-width: 1100px;
  margin: auto;
}

.card {
  background: #102b45;
  border: 1px solid #00e5ff;
  border-radius: 16px;
  padding: 22px;
  box-shadow: 0 0 12px #003d5c;
}

.card h2 {
  color: #00e5ff;
}

.big {
  font-size: 35px;
  font-weight: bold;
  color: #00e5ff;
}

input {
  width: 65%;
  max-width: 220px;
  padding: 12px;
  border-radius: 8px;
  border: none;
  margin: 5px;
}

button {
  background: #00d5ff;
  color: #001525;
  border: none;
  padding: 12px 17px;
  margin: 5px;
  border-radius: 8px;
  font-weight: bold;
  cursor: pointer;
}

button:hover {
  background: white;
}

.forecast {
  display: grid;
  grid-template-columns:
  repeat(auto-fit,minmax(125px,1fr));
  gap: 12px;
  max-width: 1100px;
  margin: 20px auto;
}

.day-card {
  background: #102b45;
  border: 1px solid #00e5ff;
  border-radius: 12px;
  padding: 12px 5px;
}

.day-card h3 {
  color: #00e5ff;
}

#city-map {
  height: 350px;
  width: 100%;
  border-radius: 12px;
  margin-top: 15px;
}

#message {
  color: #00ff99;
  margin: 15px;
}

.status {
  color: #00ff99;
  font-weight: bold;
}

footer {
  margin-top: 35px;
  padding: 20px;
  color: #8abbd2;
}
</style>
</head>

<body>

<header>
  <h1>🏙️ SMART CITY 2050</h1>
  <p class="subtitle">
    FUTURE CITY MANAGEMENT SYSTEM
  </p>
  <p>Technology for a Better Tomorrow 🌍</p>
</header>

<h2>🌦️ LIVE CITY WEATHER</h2>

<input id="city" value="Hyderabad"
placeholder="Enter City Name">

<button onclick="getWeather()">Check Weather</button>

<p id="message">Loading...</p>

<div class="dashboard">

  <div class="card">
    <h2 id="place">🌍 City Weather</h2>
    <div class="big" id="temp">--°C</div>
    <p id="condition">Waiting for data</p>
    <p id="humidity">Humidity: --</p>
    <p id="wind">Wind: --</p>
    <p id="rain">Rain: --</p>
  </div>

  <div class="card">
    <h2>🌫️ AIR QUALITY</h2>
    <div class="big" id="aqi">--</div>
    <h3 id="aqi-status">Waiting...</h3>
    <p id="pm25">PM2.5: --</p>
    <p id="pm10">PM10: --</p>
    <p id="pollution-alert">Loading...</p>
  </div>

</div>

<h2>📅 7 DAYS WEATHER FORECAST</h2>
<div id="forecast" class="forecast">
  Loading forecast...
</div>

<h2>🗺️ SMART CITY LIVE MAP</h2>

<div class="card">
  <h3 id="map-title">City Location</h3>
  <div id="city-map"></div>
  <p>📍 Interactive City Map</p>
</div>

<h2>🚦 SMART TRAFFIC CONTROL</h2>

<div class="dashboard">

  <div class="card">
    <h2>Traffic Signal</h2>
    <div class="big" id="traffic">🔴 RED</div>
    <button onclick="changeTraffic()">
      Change Signal
    </button>
  </div>

  <div class="card">
    <h2>💡 STREET LIGHTS</h2>
    <div class="big" id="lights">OFF</div>
    <button onclick="toggleLights()">
      ON / OFF
    </button>
  </div>

  <div class="card">
    <h2>💧 WATER TANK</h2>
    <div class="big" id="water">50%</div>
    <p>Tank Level (Simulation)</p>
    <button onclick="addWater()">Add Water</button>
    <button onclick="useWater()">Use Water</button>
  </div>

</div>

<footer>
  <h3>SMART CITY 2050</h3>
  <p>Designed for Science Fair Project</p>
  <p>Smart Technology | Clean Environment | Better Future</p>
</footer>

<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<script>

// WEATHER CODE DESCRIPTIONS
const weatherCodes = {
  0:"☀️ Clear Sky",
  1:"🌤️ Mainly Clear",
  2:"⛅ Partly Cloudy",
  3:"☁️ Cloudy",
  45:"🌫️ Fog",
  48:"🌫️ Fog",
  51:"🌦️ Drizzle",
  53:"🌦️ Drizzle",
  55:"🌧️ Drizzle",
  61:"🌧️ Rain",
  63:"🌧️ Rain",
  65:"🌧️ Heavy Rain",
  71:"❄️ Snow",
  80:"🌦️ Rain Showers",
  95:"⛈️ Thunderstorm"
};

// MAP
let cityMap = null;
let cityMarker = null;

function showCityMap(lat,lon,name) {

  if (!cityMap) {
    cityMap = L.map("city-map").setView(
      [lat,lon],12
    );

    L.tileLayer(
      "https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png",
      {
        attribution:"© OpenStreetMap contributors",
        maxZoom:19
      }
    ).addTo(cityMap);

  } else {
    cityMap.setView([lat,lon],12);
  }

  if (cityMarker) {
    cityMap.removeLayer(cityMarker);
  }

  cityMarker = L.marker([lat,lon])
    .addTo(cityMap)
    .bindPopup("🏙️ "+name+" Smart City")
    .openPopup();

  document.getElementById("map-title").innerText =
    "📍 "+name+" Location";

  setTimeout(() => cityMap.invalidateSize(),300);
}

// WEATHER FUNCTION
async function getWeather() {

  const city =
    document.getElementById("city").value.trim();

  const message =
    document.getElementById("message");

  if (!city) {
    message.innerText="Enter a city name";
    return;
  }

  message.innerText="Loading weather...";

  try {

    const geoResponse = await fetch(
      "https://geocoding-api.open-meteo.com/v1/search?name="
      +encodeURIComponent(city)+"&count=1"
    );

    const geoData = await geoResponse.json();

    if (!geoData.results || !geoData.results.length) {
      throw new Error("City not found");
    }

    const place = geoData.results[0];

    const url =
      `https://api.open-meteo.com/v1/forecast?latitude=${place.latitude}&longitude=${place.longitude}&current=temperature_2m,relative_humidity_2m,precipitation,weather_code,wind_speed_10m&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max&forecast_days=7&timezone=auto`;

    const response = await fetch(url);
    const data = await response.json();

    const w = data.current;
    const d = data.daily;

    document.getElementById("place").innerText =
      place.name+" Weather";

    document.getElementById("temp").innerText =
      w.temperature_2m+"°C";

    document.getElementById("condition").innerText =
      weatherCodes[w.weather_code] || "Weather update";

    document.getElementById("humidity").innerText =
      "Humidity: "+w.relative_humidity_2m+"%";

    document.getElementById("wind").innerText =
      "Wind: "+w.wind_speed_10m+" km/h";

    document.getElementById("rain").innerText =
      "Rain: "+w.precipitation+" mm";

    // SEVEN DAY FORECAST

    let forecastHTML="";

    d.time.forEach((date,i) => {

      const day = new Date(date+"T12:00:00")
        .toLocaleDateString("en-US",
        {weekday:"short"});

      forecastHTML += `
        <div class="day-card">
          <h3>${day}</h3>
          <p>${weatherCodes[d.weather_code[i]] || "🌡️"}</p>
          <p>Max: ${d.temperature_2m_max[i]}°C</p>
          <p>Min: ${d.temperature_2m_min[i]}°C</p>
          <p>Rain: ${d.precipitation_probability_max[i] ?? "N/A"}%</p>
        </div>
      `;
    });

    document.getElementById("forecast").innerHTML =
      forecastHTML;

    // MAP
    showCityMap(place.latitude,place.longitude,place.name);

    // AIR QUALITY
    await getPollution(place.latitude,place.longitude);

    message.innerText="Weather updated successfully!";

  } catch(error) {

    message.innerText="Error: "+error.message;

  }
}

// POLLUTION MONITOR
async function getPollution(lat,lon) {

  try {

    const url =
      `https://air-quality-api.open-meteo.com/v1/air-quality?latitude=${lat}&longitude=${lon}&current=pm2_5,pm10,us_aqi`;

    const response = await fetch(url);
    const data = await response.json();

    const air = data.current;
    const aqi = air.us_aqi;

    if (aqi == null) {
      throw new Error("AQI unavailable");
    }

    let status="";
    let alert="";

    if (aqi<=50) {
      status="GOOD 🟢";
      alert="Air quality is good.";
    } else if (aqi<=100) {
      status="MODERATE 🟡";
      alert="Air quality is acceptable.";
    } else if (aqi<=150) {
      status="SENSITIVE GROUPS ⚠️";
      alert="Sensitive groups should take care.";
    } else if (aqi<=200) {
      status="UNHEALTHY 🟠";
      alert="Air pollution is high.";
    } else if (aqi<=300) {
      status="VERY UNHEALTHY 🔴";
      alert="Air quality is very poor.";
    } else {
      status="HAZARDOUS 🟣";
      alert="Air pollution is extremely high.";
    }

    document.getElementById("aqi").innerText=aqi;
    document.getElementById("aqi-status").innerText=status;

    document.getElementById("pm25").innerText=
      "PM2.5: "+air.pm2_5+" µg/m³";

    document.getElementById("pm10").innerText=
      "PM10: "+air.pm10+" µg/m³";

    document.getElementById("pollution-alert").innerText=
      alert;

  } catch(error) {

    document.getElementById("aqi-status").innerText=
      "Data unavailable";

    document.getElementById("pollution-alert").innerText=
      "Could not load air quality data.";

  }
}

// TRAFFIC SIGNAL
let signalIndex=0;

const signals=[
  "🔴 RED",
  "🟡 YELLOW",
  "🟢 GREEN"
];

function changeTraffic() {

  signalIndex=(signalIndex+1)%3;

  document.getElementById("traffic").innerText=
    signals[signalIndex];

}

// STREET LIGHT
let light=false;

function toggleLights() {

  light=!light;

  document.getElementById("lights").innerText=
    light?"💡 ON":"OFF";

}

// WATER TANK
let waterLevel=50;

function updateWater() {

  document.getElementById("water").innerText=
    waterLevel+"%";

}

function addWater() {

  waterLevel=Math.min(100,waterLevel+10);
  updateWater();

}

function useWater() {

  waterLevel=Math.max(0,waterLevel-10);
  updateWater();

}

// START
getWeather();

</script>

</body>
</html>
