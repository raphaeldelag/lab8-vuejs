<script setup>
import { ref, onMounted } from 'vue'
import * as d3 from 'd3'
import { DataRow } from './components'

const dataArray = ref([])

onMounted(async () => {
  const parseDate = d3.timeParse('%-m/%-d/%Y %I:%M:%S %p')

  const lines = await d3.csv('./balt_311.csv')
  const processed = lines.map(d => ({
    ServiceRequestNum: d.ServiceRequestNum.trim(),
    SRType: d.SRType.trim(),
    SRStatus: d.SRStatus.trim(),
    Agency: d.Agency.trim(),
    CreatedDate: parseDate(d.CreatedDate),
    CloseDate: parseDate(d.CloseDate),
    Address: d.Address.trim(),
    Neighborhood: d.Neighborhood.trim(),
    PoliceDistrict: d.PoliceDistrict.trim(),
    Latitude: +d.Latitude,
    Longitude: +d.Longitude,
  }))

  dataArray.value = processed
})
</script>

<template>
  <div class="container">
    <h1>311 Service Calls — Baltimore City, 2025</h1>
    <p v-if="dataArray.length === 0" class="loading">Loading data…</p>
    <p v-else class="record-count">{{ dataArray.length.toLocaleString() }} records</p>

    <div class="table-wrap" v-if="dataArray.length > 0">
      <table>
        <thead>
          <tr>
            <th>Request #</th>
            <th>Type</th>
            <th>Status</th>
            <th>Agency</th>
            <th>Opened</th>
            <th>Closed</th>
            <th>Neighborhood</th>
            <th>District</th>
          </tr>
        </thead>
        <tbody>
          <DataRow
            v-for="(data, index) in dataArray.slice(0, 100)"
            :key="index"
            :data="data"
          />
        </tbody>
      </table>
    </div>
  </div>
</template>

<style scoped>
.container {
  font-family: system-ui, -apple-system, sans-serif;
  padding: 1.5rem 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: 0.25rem;
}

.record-count {
  font-size: 0.9rem;
  color: #666;
  margin-bottom: 1rem;
}

.loading {
  color: #999;
}

.table-wrap {
  overflow-x: auto;
}

table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.875rem;
}

thead tr {
  background: #1a1a2e;
  color: #fff;
}

th {
  padding: 0.6rem 0.75rem;
  text-align: left;
  font-weight: 600;
  white-space: nowrap;
}
</style>
