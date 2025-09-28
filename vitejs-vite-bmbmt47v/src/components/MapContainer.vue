<template>
  <div id="map" style="height: 100vh; width: 100%"></div>
</template>

<script>
import { onMounted } from 'vue';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css'; // Make sure to import this CSS

export default {
  setup() {
    console.log('MapContainer component mounted');
    onMounted(() => {
      console.log('Map initialization started');

      const map = L.map('map').setView([51.505, -0.09], 13);

      // Adding OpenStreetMap tile layer
      L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '&copy; OpenStreetMap contributors',
      }).addTo(map);

      // Adding a marker
      L.marker([51.5, -0.09])
        .addTo(map)
        .bindPopup('A pretty CSS3 popup.')
        .openPopup();

      console.log('Map initialization completed');
    });
  },
};
</script>

<style scoped>
/* Optional scoped styles */
#map {
  height: 100vh;
  width: 100%;
}
</style>
