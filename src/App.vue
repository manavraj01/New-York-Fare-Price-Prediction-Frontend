<template>
  <div id="app">
    <h1>NY Taxi Fare Prediction</h1>

    <div id="map"></div>

    <div class="card">
      <label>Passenger Count:</label>
      <select v-model.number="passenger_count">
        <option v-for="n in 6" :key="n" :value="n">{{ n }}</option>
      </select>

      <label>Pickup Date:</label>
      <input type="date" v-model="pickupDate" />

      <label>Pickup Time:</label>
      <input type="time" v-model="pickupTime" />

      <div v-if="distanceKm !== null" class="distance">
        <strong>Distance:</strong> {{ distanceKm }} km
      </div>

      <button @click="predictFare" :disabled="loading">
        <span v-if="loading">Predicting...</span>
        <span v-else>Predict Fare</span>
      </button>

      <div v-if="predictedFare !== null" class="result">
        <h2>Predicted Fare: ${{ predictedFare.toFixed(2) }}</h2>
      </div>
    </div>
  </div>
</template>

<script>
import L from 'leaflet'
import pickupIconUrl from './assets/pickup.png'
import dropoffIconUrl from './assets/dropoff.png'

export default {
  data() {
    return {
      pickup_latitude: null,
      pickup_longitude: null,
      dropoff_latitude: null,
      dropoff_longitude: null,
      passenger_count: 1,
      pickupDate: '2025-09-20',
      pickupTime: '15:00',
      predictedFare: null,
      distanceKm: null,
      map: null,
      pickupMarker: null,
      dropoffMarker: null,
      routeLine: null,
      loading: false
    }
  },
  mounted() {
    const nyBounds = L.latLngBounds([40.4774, -74.2591], [40.9176, -73.7004])

    this.map = L.map('map', { maxBounds: nyBounds, maxBoundsViscosity: 1.0 })
      .setView([40.7128, -74.0060], 12)

    L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
      attribution: '&copy; OpenStreetMap contributors'
    }).addTo(this.map)

    const pickupIcon = L.icon({ iconUrl: pickupIconUrl, iconSize: [35, 35] })
    const dropoffIcon = L.icon({ iconUrl: dropoffIconUrl, iconSize: [35, 35] })

    this.map.on('click', (e) => {
      if (!nyBounds.contains(e.latlng)) {
        alert('Location must be inside NYC!')
        return
      }

      if (!this.pickup_latitude) {
        this.pickup_latitude = e.latlng.lat
        this.pickup_longitude = e.latlng.lng
        this.pickupMarker = L.marker(e.latlng, { icon: pickupIcon, draggable: true })
          .addTo(this.map)
          .bindPopup('Pickup Location')
          .openPopup()
        this.pickupMarker.on('dragend', (ev) => {
          const latlng = ev.target.getLatLng()
          this.pickup_latitude = latlng.lat
          this.pickup_longitude = latlng.lng
          this.updateRoute()
        })
      } else {
        this.dropoff_latitude = e.latlng.lat
        this.dropoff_longitude = e.latlng.lng
        if (this.dropoffMarker) {
          this.dropoffMarker.setLatLng(e.latlng)
        } else {
          this.dropoffMarker = L.marker(e.latlng, { icon: dropoffIcon, draggable: true })
            .addTo(this.map)
            .bindPopup('Dropoff Location')
            .openPopup()
          this.dropoffMarker.on('dragend', (ev) => {
            const latlng = ev.target.getLatLng()
            this.dropoff_latitude = latlng.lat
            this.dropoff_longitude = latlng.lng
            this.updateRoute()
          })
        }
      }

      this.updateRoute()
    })
  },
  methods: {
    updateRoute() {
      if (this.pickup_latitude && this.pickup_longitude && this.dropoff_latitude && this.dropoff_longitude) {
        const latlngs = [
          [this.pickup_latitude, this.pickup_longitude],
          [this.dropoff_latitude, this.dropoff_longitude]
        ]
        if (this.routeLine) {
          this.routeLine.setLatLngs(latlngs)
        } else {
          this.routeLine = L.polyline(latlngs, { color: 'blue', weight: 4 }).addTo(this.map)
        }
        this.distanceKm = this.calculateDistance(
          this.pickup_latitude, this.pickup_longitude,
          this.dropoff_latitude, this.dropoff_longitude
        ).toFixed(2)
      }
    },
    calculateDistance(lat1, lon1, lat2, lon2) {
      const toRad = (val) => val * Math.PI / 180
      const dLat = toRad(lat2 - lat1)
      const dLon = toRad(lon2 - lon1)
      const a = Math.sin(dLat / 2) ** 2 +
                Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLon / 2) ** 2
      const c = 2 * Math.asin(Math.sqrt(a))
      return 6367 * c
    },
    async predictFare() {
  if (!this.pickup_latitude || !this.pickup_longitude || !this.dropoff_latitude || !this.dropoff_longitude) {
    alert('Please select both pickup and dropoff locations.')
    return
  }

  this.loading = true

  // Parse date/time
  const [year, month, day] = this.pickupDate.split('-').map(Number)
  const [hour, minute] = this.pickupTime.split(':').map(Number)
  const dateObj = new Date(year, month - 1, day, hour, minute)
  const weekday = dateObj.getDay() // 0=Sunday, 6=Saturday

  // Format pickup_datetime as YYYY-MM-DD HH:MM:SS
  const pickup_datetime = `${year}-${String(month).padStart(2,'0')}-${String(day).padStart(2,'0')} ${String(hour).padStart(2,'0')}:${String(minute).padStart(2,'0')}:00`

  const payload = {
    pickup_datetime,
    pickup_longitude: this.pickup_longitude,
    pickup_latitude: this.pickup_latitude,
    dropoff_longitude: this.dropoff_longitude,
    dropoff_latitude: this.dropoff_latitude,
    passenger_count: this.passenger_count,
    pickup_year: year,
    pickup_month: month,
    pickup_day: day,
    weekday,
    pickup_hour: hour,
    distance: parseFloat(this.distanceKm)
  }

  try {
    const backendUrl = import.meta.env.VITE_BACKEND_URL

   const res = await fetch(`${backendUrl}/predict`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload)
    })
    const data = await res.json()
    this.predictedFare = data.predicted_fare
  } catch (err) {
    alert('Error predicting fare: ' + err)
  } finally {
    this.loading = false
  }
}

  }
}
</script>

<style>
body { font-family: Arial; background: #f5f5f5; padding: 20px; }
#app { max-width: 700px; margin: auto; }
h1 { text-align: center; color: #333; margin-bottom: 20px; }
#map { height: 450px; border-radius: 10px; box-shadow: 0 3px 10px rgba(0,0,0,0.2); margin-bottom: 20px; }
.card { background: #fff; padding: 20px; border-radius: 10px; box-shadow: 0 3px 10px rgba(0,0,0,0.1); }
label { display: block; margin-bottom: 5px; color: #555; font-weight: bold; }
select, input[type="date"], input[type="time"] {
  width: 100%;
  padding: 8px;
  margin-bottom: 15px;
  border-radius: 5px;
  border: 1px solid #ccc;
}
button { width: 100%; padding: 10px; border: none; border-radius: 5px; background: #4CAF50; color: #fff; font-size: 1em; cursor: pointer; }
button:hover { background: #45a049; }
.result { text-align: center; margin-top: 15px; font-size: 1.3em; color: #222; }
.distance { margin-bottom: 15px; font-size: 1.1em; color: #333; }
</style>
  