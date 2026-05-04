<script setup>
import { computed } from 'vue'

const props = defineProps({
  data: {
    type: Object,
    required: true,
    default: () => ({})
  }
})

const fmt = (date) => date ? date.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' }) : '—'

const statusClass = computed(() => {
  const s = props.data.SRStatus?.toLowerCase() || ''
  if (s.startsWith('closed')) return 'status-closed'
  if (s === 'open') return 'status-open'
  return ''
})
</script>

<template>
  <tr>
    <td class="mono">{{ data.ServiceRequestNum }}</td>
    <td>{{ data.SRType }}</td>
    <td><span :class="['badge', statusClass]">{{ data.SRStatus }}</span></td>
    <td>{{ data.Agency }}</td>
    <td>{{ fmt(data.CreatedDate) }}</td>
    <td>{{ fmt(data.CloseDate) }}</td>
    <td>{{ data.Neighborhood }}</td>
    <td>{{ data.PoliceDistrict }}</td>
  </tr>
</template>

<style scoped>
tr {
  border-bottom: 1px solid #e5e7eb;
  transition: background 0.1s;
}

tr:hover {
  background: #f8f9ff;
}

td {
  padding: 0.55rem 0.75rem;
  vertical-align: middle;
  color: #222;
}

.mono {
  font-family: monospace;
  font-size: 0.8rem;
  color: #666;
}

.badge {
  display: inline-block;
  padding: 0.2rem 0.5rem;
  border-radius: 999px;
  font-size: 0.75rem;
  font-weight: 600;
  white-space: nowrap;
  background: #e5e7eb;
  color: #444;
}

.status-open {
  background: #dcfce7;
  color: #166534;
}

.status-closed {
  background: #f1f5f9;
  color: #475569;
}
</style>
