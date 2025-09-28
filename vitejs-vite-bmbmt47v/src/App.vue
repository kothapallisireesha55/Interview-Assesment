<template>
  <div>
    <h1>Map with Detailed Marker Information</h1>
    <div id="map"></div>
    <!-- Map container -->
  </div>
</template>

<script>
import { onMounted } from 'vue';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css'; // Import the required Leaflet CSS

// Sample spatial data (GeoJSON format) for points with detailed information
const pointData = [
  {
    type: 'Feature',
    geometry: {
      type: 'Point',
      coordinates: [-0.09, 51.505], // Washington DC coordinates
    },
    properties: {
      name: 'Washington',
      city_info: 'Capital of the United States',
      country: 'USA',
      population_density: '1,033 people per square mile',
      description:
        'Washington D.C. is known for its neoclassical monuments, government buildings, and being the hub of U.S. politics.',
    },
  },
  {
    type: 'Feature',
    geometry: {
      type: 'Point',
      coordinates: [-0.1, 51.51], // Montana coordinates
    },
    properties: {
      name: 'Montana',
      city_info: 'A state in the Western United States',
      country: 'USA',
      population_density: '6.858 people per square mile',
      description:
        'Montana is famous for its Rocky Mountains and vast open spaces, being one of the least densely populated states in the U.S.',
    },
  },
  {
    type: 'Feature',
    geometry: {
      type: 'Point',
      coordinates: [-0.11, 51.52], // Muhsinah (Jazz Artist) coordinates
    },
    properties: {
      name: 'Muhsinah',
      city_info: 'Jazz-influenced Hip Hop Artist',
      country: 'USA',
      population_density: 'N/A',
      description:
        "Jazz-influenced hip hop artist Muhsinah plays the Black Cat (1811 14th Street NW) tonight with Exit Clov and Gods'illa.",
    },
  },
  {
    type: 'Feature',
    geometry: {
      type: 'Point',
      coordinates: [-0.12, 51.53], // New York City coordinates (Extra Marker)
    },
    properties: {
      name: 'New York City',
      city_info: 'Most populous city in the USA',
      country: 'USA',
      population_density: '27,000 people per square mile',
      description:
        'New York City is the largest city in the United States and a global hub for finance, culture, and media.',
    },
  },
  {
    type: 'Feature',
    geometry: {
      type: 'Point',
      coordinates: [-0.13, 51.54], // Los Angeles coordinates (Extra Marker)
    },
    properties: {
      name: 'Los Angeles',
      city_info: 'Largest city in California',
      country: 'USA',
      population_density: '8,500 people per square mile',
      description:
        'Los Angeles is known for its entertainment industry, including Hollywood, and is a major cultural and economic center.',
    },
  },
];

export default {
  setup() {
    onMounted(() => {
      console.log('Map initialization started');

      // Initialize the map, set initial position and zoom
      const map = L.map('map').setView([51.505, -0.09], 13); // Center around Washington DC

      // Adding OpenStreetMap tile layer
      L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '&copy; OpenStreetMap contributors',
      }).addTo(map);

      // Adding GeoJSON data (points) to the map
      L.geoJSON(pointData, {
        onEachFeature: function (feature, layer) {
          // Create a custom popup HTML structure for each marker
          const popupContent = `
          <div style="font-family: Arial, sans-serif; padding: 10px;">
            <h2 style="color: #007BFF;">${feature.properties.name}</h2>
            <p><strong>City Info:</strong> ${feature.properties.city_info}</p>
            <p><strong>Country:</strong> ${feature.properties.country}</p>
            <p><strong>Population Density:</strong> ${feature.properties.population_density}</p>
            <p><strong>Description:</strong> ${feature.properties.description}</p>
          </div>
        `;

          // Bind the custom popup to each marker
          layer.bindPopup(popupContent);

          // Add a click event listener to show detailed information when clicked
          layer.on('click', function () {
            console.log(`Clicked on ${feature.properties.name}`);
          });
        },
      }).addTo(map);

      console.log('Map initialization completed');
    });
  },
};
</script>

<style scoped>
html,
body {
  height: 100%; /* Ensure full height for both html and body */
  margin: 0; /* Remove default margin */
}

#map {
  height: 100vh; /* Full viewport height */
  width: 100vw; /* Full viewport width */
  background-color: lightgray; /* Ensures the map container is visible if map fails to load */
}
</style>
