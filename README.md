# smart-city-2050
<!DOCTYPE html>
<html>
<head>
<title>Smart City 2050</title>
</head>
<body>

<h1>🏙️ SMART CITY 2050</h1>
<h2>🌦️ Live Weather Monitor</h2>

<input id="city" value="Hyderabad"
placeholder="Enter City Name">

<button onclick="getWeather()">
Check Weather
</button>

<div class="card">
<h2 id="place">City Weather</h2>
<h1 id="temp">-- °C</h1>
<p id="condition">Waiting for data...</p>
<p id="humidity">Humidity: --</p>
<p id="wind">Wind: --</p>
<p id="rain">Rain: --</p>
</div>

<p id="error"></p>

<script>
async function getWeather() {
 const city = document.getElementById("city").value.trim();
 const error = document.getElementById("error");

 if (!city) {
   error.innerText = "Enter a city name";
   return;
 }

 error.innerText = "Loading...";

 try {
  const geo = await fetch(
   "https://geocoding-api.open-meteo.com/v1/search?name="
   + encodeURIComponent(city) + "&count=1"
  );

  const location = await geo.json();

  if (!location.results || !location.results.length) {
   throw new Error("City not found");
  }

  const place = location.results[0];

  const response = await fetch(
   `https://api.open-meteo.com/v1/forecast?latitude=${place.latitude}&longitude=${place.longitude}&current=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation,weather_code,wind_speed_10m&timezone=auto`
  );

  const data = await response.json();
  const w = data.current;

  const codes = {
   0:"Clear Sky ☀️",
   1:"Mainly Clear 🌤️",
   2:"Partly Cloudy ⛅",
   3:"Cloudy ☁️",
   45:"Fog 🌫️",
   51:"Light Drizzle 🌦️",
   61:"Rain 🌧️",
   63:"Moderate Rain 🌧️",
   65:"Heavy Rain 🌧️",
   95:"Thunderstorm ⛈️"
  };

  document.getElementById("place").innerText =
   place.name + " Weather";

  document.getElementById("temp").innerText =
   w.temperature_2m + " °C";

  document.getElementById("condition").innerText =
   codes[w.weather_code] || "Weather Code: " + w.weather_code;

  document.getElementById("humidity").innerText =
   "Humidity: " + w.relative_humidity_2m + "%";

  document.getElementById("wind").innerText =
   "Wind: " + w.wind_speed_10m + " km/h";

  document.getElementById("rain").innerText =
   "Precipitation: " + w.precipitation + " mm";

  error.innerText = "Updated successfully!";
 } catch (e) {
  error.innerText = "Error: " + e.message;
 }
}

getWeather();
</script>

  
<h2>📅 7 DAYS WEATHER FORECAST</h2>

<h2>🚨 AIR POLLUTION MONITOR</h2>

<div class="card" id="pollution">
  <h2>🌫️ Air Quality</h2>
  <h1 id="aqi">--</h1>
  <h3 id="aqi-status">Waiting for data...</h3>
  <p id="pm25">PM2.5: --</p>
  <p id="pm10">PM10: --</p>
  <p id="pollution-alert">Loading...</p>
  </div>
  
<div id="forecast" class="forecast">
  Loading forecast...
  </div>
  
</body>
</html>
