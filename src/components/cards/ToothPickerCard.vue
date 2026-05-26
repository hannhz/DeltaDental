<template>
  <div class="form-section">
    <div class="section-title">
      <i class="fas fa-teeth-open"></i> Pilih Gigi (Interaktif)
    </div>

    <div class="chart-container">
      <svg
        class="dental-chart"
        viewBox="0 0 427.42 728.41"
        xmlns="http://www.w3.org/2000/svg"
        role="img"
        aria-labelledby="dental-chart-title dental-chart-desc"
      >
        <title id="dental-chart-title">Chart gigi interaktif</title>
        <desc id="dental-chart-desc">
          Klik pada gigi untuk memilih atau membatalkan pilihan. Nomor gigi
          mengikuti sistem FDI.
        </desc>
        <g
          v-for="tooth in teeth"
          :key="tooth.id"
          class="tooth-group"
          @click="toggleTooth(tooth.id)"
        >
          <path
            :d="tooth.d"
            :class="[
              'tooth-path',
              { 'tooth-path--selected': isSelected(tooth.id) },
            ]"
          />
          <text
            :x="getTextX(tooth.id)"
            :y="getTextY(tooth.id)"
            class="tooth-number"
            :class="{ 'tooth-number--selected': isSelected(tooth.id) }"
          >
            {{ tooth.id }}
          </text>
        </g>
      </svg>
    </div>

    <div class="form-field" style="margin-top: 12px">
      <label>Gigi terpilih (nomor FDI)</label>
      <input readonly :value="displaySelection" />
    </div>

    <!-- Tambahan checkbox untuk jenis restorasi -->
    <div class="restoration-section">
      <div class="product-group-title">Jenis Restorasi</div>
      <div class="products-grid">
        <label class="product-checkbox">
          <input type="checkbox" value="Crown" v-model="selectedRestorations" />
          Crown
        </label>
        <label class="product-checkbox">
          <input
            type="checkbox"
            value="Bridge"
            v-model="selectedRestorations"
          />
          Bridge
        </label>
        <label class="product-checkbox">
          <input type="checkbox" value="Inlay" v-model="selectedRestorations" />
          Inlay
        </label>
        <label class="product-checkbox">
          <input type="checkbox" value="Onlay" v-model="selectedRestorations" />
          Onlay
        </label>
        <label class="product-checkbox">
          <input
            type="checkbox"
            value="Veneer"
            v-model="selectedRestorations"
          />
          Veneer
        </label>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

const props = defineProps({
  modelValue: {
    type: Array,
    default: () => [],
  },
  restorationValue: {
    type: Array,
    default: () => [],
  },
});

const emit = defineEmits([
  "update:modelValue",
  "change",
  "update:restorationValue",
]);

// Data gigi (sama seperti sebelumnya, sudah lengkap)
const teeth = [
  {
    id: 11,
    d: "M201.25,55.74c7.9.06,10.54-5.2,13.17-15.72,2.63-10.52,2.63-31.61,0-36.91-2.63-5.3-13.17-2.76-23.71-.23-10.56,2.54-21.12,5.08-21.12,10.36s4.76,42.3,31.67,42.49Z",
  },
  {
    id: 12,
    d: "M165.88,24.06s-5.5-13.8-22.03-2.94c-16.55,10.87-22.08,13.58-16.55,21.89,5.52,8.3,16.55,27.65,33.08,25.01,16.5-2.64,16.5-27.37,5.5-43.95Z",
  },
  {
    id: 13,
    d: "M131.03,95.25c2.92-.7,5.26-2.79,6.38-5.57,2.36-5.85,4.95-17.03-2.15-29.47-10.42-18.26-15.63-23.5-28.67-15.8-13.06,7.71-18.28,15.48-15.67,23.31,2.61,7.82,15.67,20.91,23.49,26.15,5,3.35,12.12,2.46,16.61,1.39Z",
  },
  {
    id: 14,
    d: "M113.94,129.28s7.97-18.5-2.66-31.8c-10.63-13.31-18.62-21.3-31.93-16.08-13.33,5.23-26.68,23.75-10.66,37.09,15.99,13.33,34.62,23.99,45.25,10.78Z",
  },
  {
    id: 15,
    d: "M79.77,170.95c4.45.64,9.05-.52,12.47-3.41,2.4-2.03,4.7-4.97,5.75-9.16,2.66-10.59-15.97-29.21-31.97-34.58-16.02-5.38-34.42,12.9-21.37,29.14,9.83,12.23,17.39,15.47,35.12,18.01Z",
  },
  {
    id: 16,
    d: "M82.01,222c5.25-8.69,10.65-31.82-5.33-42.45-20.94-13.93-32.03-18.64-42.73-8.03-10.71,10.62-22.85,40.95-5.35,55.83,18.73,15.92,41.59,14.21,53.42-5.35Z",
  },
  {
    id: 17,
    d: "M33.95,235.32s-18.75-7.96-24.11,8.01c-5.37,15.98-5.37,34.61,13.4,45.19,18.73,10.56,40.11,7.82,45.44-16.09,5.33-23.9-18.69-34.48-34.73-37.11Z",
  },
  {
    id: 18,
    d: "M68.68,325.52s-8.01-26.51-26.71-29.09c-18.73-2.58-34.82-5.18-40.19,13.47-5.37,18.67,0,39.93,34.84,42.36,34.73,2.42,32.06-26.75,32.06-26.75Z",
  },
  {
    id: 21,
    d: "M230.41,55.95c-7.89-.06-10.52-5.35-13.15-15.91-2.63-10.56-2.63-31.66,0-36.9,2.63-5.25,13.15-2.51,23.65.23,10.5,2.73,20.98,5.46,20.98,10.72s-4.72,42.05-31.49,41.86Z",
  },
  {
    id: 22,
    d: "M265.57,24.91s5.45-13.63,21.78-2.55c16.31,11.07,21.74,13.84,16.31,22-5.43,8.16-16.31,27.21-32.64,24.37-16.36-2.84-16.36-27.49-5.45-43.82Z",
  },
  {
    id: 23,
    d: "M299.99,96.14c-2.88-.72-5.18-2.83-6.29-5.59-2.33-5.83-4.88-16.96,2.12-29.23,10.25-17.97,15.37-23.08,28.17-15.26,12.78,7.82,17.89,15.57,15.33,23.27-2.55,7.7-15.33,20.5-23.01,25.61-4.91,3.27-11.91,2.31-16.33,1.2Z",
  },
  {
    id: 24,
    d: "M316.78,130.02s-7.82-18.4,2.61-31.47c10.42-13.06,18.23-20.88,31.23-15.56,12.98,5.31,25.95,23.7,10.39,36.72-15.59,13.04-33.8,23.46-44.22,10.31Z",
  },
  {
    id: 25,
    d: "M350.21,171.42c-4.34.61-8.84-.54-12.18-3.41-2.34-2.02-4.59-4.94-5.62-9.08-2.6-10.49,15.61-28.78,31.19-33.96,15.56-5.17,33.37,12.94,20.74,28.85-9.53,12-16.87,15.17-34.13,17.61Z",
  },
  {
    id: 26,
    d: "M348.02,221.83c-5.13-8.58-10.4-31.45,5.2-41.91,20.37-13.67,31.13-18.27,41.48-7.79,10.35,10.47,22.05,40.26,5.17,54.89-18.12,15.71-40.33,14.1-51.86-5.19Z",
  },
  {
    id: 27,
    d: "M394.7,234.87s18.1-7.86,23.26,7.8c5.16,15.66,5.16,33.93-12.92,44.44-18.11,10.53-38.85,8-44.04-15.55-5.19-23.55,18.16-34.06,33.69-36.7Z",
  },
  {
    id: 28,
    d: "M361.01,323.93s7.79-26.21,25.93-28.91c18.11-2.69,33.61-5.36,38.77,12.89,5.16,18.24,0,39.15-33.6,41.99-33.7,2.84-31.11-25.97-31.11-25.97Z",
  },
  {
    id: 31,
    d: "M201.25,672.75c7.9-.17,10.54,5.04,13.17,15.53,2.63,10.49,2.63,31.57,0,36.91-2.63,5.34-13.17,2.96-23.71.57-10.56-2.39-21.12-4.77-21.12-10.06,0-5.28,4.76-42.37,31.67-42.95Z",
  },
  {
    id: 32,
    d: "M165.88,704.95s-5.5,13.88-22.03,3.26c-16.55-10.63-22.08-13.26-16.55-21.65,5.52-8.38,16.55-27.89,33.08-25.49,16.5,2.4,16.5,27.13,5.5,43.88Z",
  },
  {
    id: 33,
    d: "M131.03,634.26c2.92.66,5.26,2.72,6.38,5.48,2.36,5.81,4.95,16.95-2.15,29.5-10.42,18.41-15.63,23.73-28.67,16.22-13.06-7.52-18.28-15.22-15.67-23.08,2.61-7.86,15.67-21.14,23.49-26.49,5-3.42,12.12-2.64,16.61-1.63Z",
  },
  {
    id: 34,
    d: "M113.94,600.48s7.97,18.39-2.66,31.83c-10.63,13.46-18.62,21.57-31.93,16.54-13.33-5.04-26.68-23.36-10.66-36.94,15.99-13.56,34.62-24.49,45.25-11.44Z",
  },
  {
    id: 35,
    d: "M79.77,559.31c4.45-.7,9.05.39,12.47,3.23,2.4,1.99,4.7,4.91,5.75,9.08,2.66,10.56-15.97,29.44-31.97,35.05-16.02,5.61-34.42-12.4-21.37-28.83,9.83-12.37,17.39-15.73,35.12-18.52Z",
  },
  {
    id: 36,
    d: "M82.01,508.23c5.25,8.61,10.65,31.67-5.33,42.52-20.94,14.23-32.03,19.11-42.73,8.65-10.71-10.46-22.85-40.61-5.35-55.75,18.73-16.2,41.59-14.82,53.42,4.58Z",
  },
  {
    id: 37,
    d: "M33.95,495.6s-18.75,8.23-24.11-7.66c-5.37-15.9-5.37-34.54,13.4-45.39,18.73-10.83,40.11-8.4,45.44,15.43,5.33,23.82-18.69,34.75-34.73,37.62Z",
  },
  {
    id: 38,
    d: "M68.68,404.9s-8.01,26.62-26.71,29.47c-18.73,2.85-34.82,5.69-40.19-12.89-5.37-18.59,0-39.93,34.84-42.87,34.73-2.93,32.06,26.29,32.06,26.29Z",
  },
  {
    id: 41,
    d: "M230.41,672.12c-7.89.17-10.52,5.5-13.15,16.1-2.63,10.6-2.63,31.69,0,36.9,2.63,5.21,13.15,2.32,23.65-.57,10.5-2.88,20.98-5.77,20.98-11.03s-4.72-41.98-31.49-41.41Z",
  },
  {
    id: 42,
    d: "M265.57,702.65s5.45,13.55,21.78,2.23c16.31-11.31,21.74-14.16,16.31-22.23-5.43-8.08-16.31-26.98-32.64-23.9-16.36,3.08-16.36,27.72-5.45,43.9Z",
  },
  {
    id: 43,
    d: "M299.99,630.92c-2.88.77-5.18,2.9-6.29,5.69-2.33,5.87-4.88,17.03,2.12,29.2,10.25,17.82,15.37,22.86,28.17,14.85,12.78-8,17.89-15.83,15.33-23.5-2.55-7.67-15.33-20.28-23.01-25.27-4.91-3.19-11.91-2.14-16.33-.96Z",
  },
  {
    id: 44,
    d: "M316.78,596.79s-7.82,18.51,2.61,31.43c10.42,12.91,18.23,20.61,31.23,15.1,12.98-5.5,25.95-24.08,10.39-36.87-15.59-12.81-33.8-22.97-44.22-9.67Z",
  },
  {
    id: 45,
    d: "M350.21,554.91c-4.34-.55-8.84.67-12.18,3.59-2.34,2.05-4.59,5-5.62,9.17-2.6,10.53,15.61,28.56,31.19,33.51,15.56,4.94,33.37-13.43,20.74-29.15-9.53-11.86-16.87-14.93-34.13-17.11Z",
  },
  {
    id: 46,
    d: "M348.02,504.53c-5.13,8.66-10.4,31.6,5.2,41.83,20.37,13.37,31.13,17.81,41.48,7.19,10.35-10.62,22.05-40.58,5.17-54.97-18.12-15.45-40.33-13.51-51.86,5.95Z",
  },
  {
    id: 47,
    d: "M394.7,490.81s18.1,7.59,23.26-8.14c5.16-15.73,5.16-34-12.92-44.25-18.11-10.26-38.85-7.43-44.04,16.19-5.19,23.63,18.16,33.8,33.69,36.21Z",
  },
  {
    id: 48,
    d: "M361.01,402.24s7.79,26.1,25.93,28.53c18.11,2.42,33.61,4.87,38.77-13.46,5.16-18.32,0-39.15-33.6-41.5-33.7-2.35-31.11,26.43-31.11,26.43Z",
  },
];

// Koordinat teks untuk setiap gigi (x, y)
// Nilai ini diperkirakan berdasarkan posisi masing-masing gigi pada chart
const textPositions = {
  11: { x: 198, y: 30 },
  12: { x: 155, y: 45 },
  13: { x: 120, y: 75 },
  14: { x: 95, y: 115 },
  15: { x: 75, y: 155 },
  16: { x: 60, y: 212 },
  17: { x: 50, y: 270 },
  18: { x: 45, y: 332 },

  21: { x: 235, y: 30 },
  22: { x: 275, y: 45 },
  23: { x: 310, y: 75 },
  24: { x: 335, y: 115 },
  25: { x: 355, y: 155 },
  26: { x: 370, y: 212 },
  27: { x: 380, y: 270 },
  28: { x: 385, y: 332 },

  31: { x: 196, y: 700 },
  32: { x: 155, y: 680 },
  33: { x: 120, y: 655 },
  34: { x: 97, y: 615 },
  35: { x: 80, y: 575 },
  36: { x: 65, y: 525 },
  37: { x: 48, y: 464 },
  38: { x: 43, y: 405 },

  41: { x: 238, y: 700 },
  42: { x: 275, y: 680 },
  43: { x: 308, y: 655 },
  44: { x: 337, y: 615 },
  45: { x: 355, y: 573 },
  46: { x: 367, y: 525 },
  47: { x: 383, y: 464 },
  48: { x: 387, y: 405 },
};

const getTextX = (id) => textPositions[id]?.x || 200;
const getTextY = (id) => textPositions[id]?.y || 400;

// Logika gigi
const selectedIds = computed(() => props.modelValue.map((v) => Number(v)));
const selectedSet = computed(() => new Set(selectedIds.value));
const displaySelection = computed(() => {
  if (!selectedIds.value.length) return "Belum ada gigi dipilih";
  return selectedIds.value.join(", ");
});
const isSelected = (id) => selectedSet.value.has(id);
const toggleTooth = (id) => {
  const next = isSelected(id)
    ? selectedIds.value.filter((i) => i !== id)
    : [...selectedIds.value, id];
  emit("update:modelValue", next);
  emit("change", next);
};

// Logika restorasi
const selectedRestorations = computed({
  get: () => props.restorationValue,
  set: (val) => emit("update:restorationValue", val),
});
</script>

<style scoped>
/* Gaya konsisten dengan ProductKindsCard */
/*.form-section {
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  padding: 20px;
  background: #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
}*/

.section-title {
  font-size: 1.1rem;
  font-weight: 600;
  margin-bottom: 18px;
  display: flex;
  align-items: center;
  gap: 8px;
  color: #1e293b;
  border-left: 4px solid #1e8a5c;
  padding-left: 12px;
}
.section-title i {
  color: #1e8a5c;
  font-size: 1.2rem;
}

.chart-container {
  background: #ffffff;
  border-radius: 12px;
  padding: 16px;
  margin-bottom: 8px;
  display: flex;
  justify-content: center;
  border: 1px solid #eef2f6;
}

.dental-chart {
  display: block;
  width: 100%;
  height: auto;
  max-width: clamp(220px, 30vw, 380px);
  margin: 0 auto;
}

.tooth-group {
  cursor: pointer;
}

.tooth-path {
  fill: #e2f0ea;
  stroke: #5c8f76;
  stroke-width: 1.2;
  transition: none;
}

/* Hover dihilangkan total */
.tooth-group:hover .tooth-path {
  /* Tidak ada perubahan */
}

.tooth-path--selected {
  fill: #1e8a5c;
  stroke: #0f5a3c;
}

/* Nomor gigi */
.tooth-number {
  font-size: 20px;
  font-weight: bold;
  fill: #2d6a4f;
  text-anchor: middle;
  dominant-baseline: middle;
  pointer-events: none; /* Agar klik tetap pada path */
  font-family: sans-serif;
}

.tooth-number--selected {
  fill: #ffffff;
  font-weight: bold;
}

.form-field {
  margin-top: 16px;
}
.form-field label {
  display: block;
  font-size: 0.85rem;
  font-weight: 600;
  margin-bottom: 6px;
  color: #334155;
}
.form-field input {
  width: 100%;
  padding: 10px 12px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 0.9rem;
  background: #ffffff;
}
.form-field input[readonly] {
  background: #f8fafc;
  cursor: default;
}

/* Gaya untuk bagian restorasi */
.restoration-section {
  margin-top: 20px;
}
.product-group-title {
  font-weight: 600;
  font-size: 0.9rem;
  color: #1e293b;
  margin: 12px 0 10px 0;
  padding-bottom: 4px;
  border-bottom: 1px solid #e2e8f0;
}
.products-grid {
  display: flex;
  flex-wrap: wrap;
  gap: 12px 20px;
  align-items: center;
}
.product-checkbox {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  font-size: 0.9rem;
  cursor: pointer;
  color: #334155;
}
.product-checkbox input {
  margin: 0;
  width: 16px;
  height: 16px;
  cursor: pointer;
  accent-color: #1e8a5c;
}
</style>
