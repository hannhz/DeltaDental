<template>
  <div class="dental-lab-app">
    <div class="form-container">
      <div class="lab-header">
        <h1><i class="fas fa-tooth"></i> DELTA DENTAL LAB</h1>
        <p>Find the Best Solution</p>
        <div class="contact-info">
          <i class="fas fa-map-marker-alt"></i> Perum Surya Asri 1 C6/22,
          Sidokepung, Buduran, Sidoarjo<br />
          <i class="fas fa-phone-alt"></i> (031) 99033739 / 081332075448
          &nbsp;|&nbsp; <i class="fas fa-envelope"></i> deltadental215@gmail.com
        </div>
      </div>

      <div class="grid-2">
        <PatientDoctorCard :form="form" />
        <ColorSpecCard
          :form="form"
          :ponic-letters="ponicLetters"
          :shade-options="shadeOptions"
        />
      </div>

      <div class="grid-2">
        <ProductKindsCard :form="form" />
        <ToothPickerCard v-model="selectedTeeth" @change="onTeethChange" />
      </div>

      <ReviewCard
        :form="form"
        :keterangan-items="keteranganItems"
        :analisa-items="analisaItems"
      />

      <NotesCard :form="form" />

      <div
        style="
          display: flex;
          justify-content: flex-end;
          gap: 20px;
          margin-top: 20px;
        "
      >
        <button @click="resetForm" class="btn-reset">
          <i class="fas fa-undo-alt"></i> Reset Form
        </button>
        <button @click="submitForm" class="btn-submit">
          <i class="fas fa-save"></i> Simpan Order / Preview
        </button>
      </div>

      <div v-if="showPreview" class="form-section preview-section">
        <div class="section-title">
          <i class="fas fa-check-circle"></i> Ringkasan Order
        </div>
        <pre class="preview-text">{{ previewText }}</pre>
      </div>

      <footer>
        <i class="fas fa-dental"></i> Delta Dental Lab – Kerja presisi, senyum
        terbaik.
      </footer>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";
// Perbaiki path karena MainForm.vue berada di folder components
import PatientDoctorCard from "./cards/PatientDoctorCard.vue";
import ColorSpecCard from "./cards/ColorSpecCard.vue";
import ProductKindsCard from "./cards/ProductKindsCard.vue";
import ToothPickerCard from "./cards/ToothPickerCard.vue";
import ReviewCard from "./cards/ReviewCard.vue";
import NotesCard from "./cards/NotesCard.vue";

// Data form utama
const form = ref({
  doctor: "Dr. Rahang Sp. Pflo",
  patient: "Tn. Soojan",
  date: "2024-05-06",
  sex: "Male",
  returnDate: "",
  occlusalStain: "No",
  ponic: "A",
  shade: "A2",
  specialNotes: "SCP Rahang Atas, Galangan Gript Rahang atas",
  selectedProducts: ["Zirconia Monolithic"],
  productDetail: "",
  otherProduct: "",
  ketNotes: "",
  analisaNotes: "",
  labNotes: "",
  progressNote: "",
  qcDesain: false,
  qcFitting: false,
  qcPorcelain: false,
  qcFinishing: false,
  qcOverall: false,
  requestStain: false,
  requestModel: false,
  requestArticulator: false,
  otherRequest: "",
});

const keteranganItems = ref([
  { name: "SCRA", status: null },
  { name: "SCRB", status: null },
  { name: "MODEL KERJA", status: null },
  { name: "ANTAGONIS", status: null },
  { name: "DIGITAN/AGIT", status: null },
  { name: "SHADE GUIDE", status: null },
  { name: "MODEL STUDY", status: null },
  { name: "CROWN LAMA", status: null },
  { name: "ARTIKULATOR", status: null },
  { name: "PERANGKAT IMP (Analog, Abutment, Transfer Coping)", status: null },
]);

const analisaItems = ref([
  { name: "CETAKAN", status: null },
  { name: "PREPARASI", status: null },
  { name: "JARAK OKLUSI", status: null },
  { name: "UNDERCUT", status: null },
  { name: "KET. SP", status: null },
]);

const selectedTeeth = ref([]);

const onTeethChange = (newSelection) => {
  selectedTeeth.value = newSelection;
};

const showPreview = ref(false);
const previewText = ref("");

const ponicLetters = computed(() =>
  Array.from({ length: 5 }, (_, index) => String.fromCharCode(65 + index)),
);

const shadeOptions = [
  "A1",
  "A2",
  "A3",
  "A3.5",
  "A4",
  "B1",
  "B2",
  "B3",
  "B4",
  "C1",
  "C2",
  "D2",
];

const resetForm = () => {
  form.value = {
    doctor: "",
    patient: "",
    date: new Date().toISOString().slice(0, 10),
    sex: "Male",
    returnDate: "",
    occlusalStain: "No",
    ponic: "A",
    shade: "A2",
    specialNotes: "",
    selectedProducts: [],
    productDetail: "",
    otherProduct: "",
    ketNotes: "",
    analisaNotes: "",
    labNotes: "",
    progressNote: "",
    qcDesain: false,
    qcFitting: false,
    qcPorcelain: false,
    qcFinishing: false,
    qcOverall: false,
    requestStain: false,
    requestModel: false,
    requestArticulator: false,
    otherRequest: "",
  };
  keteranganItems.value.forEach((item) => (item.status = null));
  analisaItems.value.forEach((item) => (item.status = null));
  selectedTeeth.value = [];
  showPreview.value = false;
};

const submitForm = () => {
  const keteranganStr = keteranganItems.value
    .map((item) => `${item.name}: ${item.status || "-"}`)
    .join(", ");
  const analisaStr = analisaItems.value
    .map((item) => `${item.name}: ${item.status || "-"}`)
    .join(", ");
  const productsStr = form.value.selectedProducts.length
    ? form.value.selectedProducts.join(", ")
    : "Tidak ada produk dipilih";

  let summary = `========= DELTA DENTAL ORDER =========\n`;
  summary += `Dokter: ${form.value.doctor || "-"} | Pasien: ${form.value.patient || "-"} | Tanggal: ${form.value.date}\n`;
  summary += `Jenis Kelamin: ${form.value.sex} | Return date: ${form.value.returnDate || "-"}\n`;
  summary += `Occlusal stain: ${form.value.occlusalStain} | Pontic: ${form.value.ponic} | Shade: ${form.value.shade}\n`;
  summary += `Produk: ${productsStr} ${form.value.productDetail ? "(" + form.value.productDetail + ")" : ""}\n`;
  summary += `Other Produk: ${form.value.otherProduct || "-"}\n`;
  summary += `\n--- FORM KETERANGAN ---\n${keteranganStr}\n`;
  summary += `\n--- ANALISA ---\n${analisaStr}\n`;
  summary += `\n--- QC ---\nDesain OK:${form.value.qcDesain} Fitting:${form.value.qcFitting} Porcelain:${form.value.qcPorcelain} Finishing:${form.value.qcFinishing} Overall OK:${form.value.qcOverall}\n`;
  summary += `\nCatatan Lab: ${form.value.labNotes || "-"}\nCatatan Tambahan: ${form.value.ketNotes || "-"}\nAnalisa note: ${form.value.analisaNotes || "-"}\nProgress: ${form.value.progressNote || "-"}`;
  previewText.value = summary;
  showPreview.value = true;
};
</script>

<style>
/* Variabel warna - gaya segar seperti gambar dental lab */
.dental-lab-app {
  --lab-bg-start: #eef5f0;
  --lab-bg-mid: #e0ece6;
  --lab-bg-end: #d2e4db;
  --lab-surface: #ffffff;
  --lab-panel: #f8fffb;
  --lab-border: #cbdcd2;
  --lab-border-soft: #ddebe3;
  --lab-border-strong: #b8cfc2;
  --lab-accent: #2c7a5e;
  --lab-accent-strong: #1f5e48;
  --lab-accent-soft: #e4f3ec;
  --lab-text: #2c4a3e;
  --lab-text-strong: #1a3a2e;
  --lab-text-muted: #6c8b7c;
  --lab-table-head: #eef3ef;
  --lab-table-border: #cbddd3;
  --lab-focus: rgba(44, 122, 94, 0.2);
  --lab-warning-bg: #fff2e0;
  --lab-warning-border: #ffcf9a;
  --lab-warning-text: #b45f1b;
}

.dental-lab-app {
  background: radial-gradient(
    circle at top,
    var(--lab-bg-start) 0%,
    var(--lab-bg-mid) 55%,
    var(--lab-bg-end) 100%
  );
  width: 100%;
  min-height: 100vh;
  padding: 40px 24px 56px;
  box-sizing: border-box;
  font-family:
    "Inter",
    system-ui,
    -apple-system,
    "Segoe UI",
    Roboto,
    sans-serif;
}

.form-container {
  width: 100%;
  max-width: none;
  margin: 0;
  background: var(--lab-surface);
  border-radius: 28px;
  box-shadow: 0 22px 45px -18px rgba(0, 0, 0, 0.12);
  padding: 30px 36px 36px;
  box-sizing: border-box;
  border: 1px solid var(--lab-border);
  text-align: left;
}

.lab-header {
  text-align: center;
  border-bottom: 1px solid var(--lab-border);
  padding-bottom: 18px;
  margin-bottom: 28px;
}

.lab-header h1 {
  font-size: 2.2rem;
  color: var(--lab-accent-strong);
  font-weight: 700;
  letter-spacing: 0.6px;
  margin-bottom: 6px;
}

.contact-info {
  background: var(--lab-accent-soft);
  display: inline-block;
  padding: 8px 18px;
  border-radius: 999px;
  font-size: 0.78rem;
  margin-top: 12px;
  color: var(--lab-text);
  border: 1px solid var(--lab-border);
}

.grid-2 {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 22px;
}

.split-layout {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(0, 0.85fr);
  gap: 24px;
  align-items: start;
}

.split-left,
.split-right {
  display: flex;
  flex-direction: column;
  gap: 24px;
}

.form-section {
  background: var(--lab-panel);
  border-radius: 22px;
  padding: 20px 22px 18px;
  margin-bottom: 24px;
  border: 1px solid var(--lab-border-soft);
  box-shadow: 0 10px 25px -20px rgba(0, 0, 0, 0.08);
  transition: all 0.2s;
}

.tooth-picker-panel .dental-selector {
  max-width: 100%;
  padding: 20px;
}

.tooth-picker-panel .selector-header {
  margin-bottom: 14px;
}

.tooth-picker-panel .selection-badge {
  padding: 10px 14px;
}

.tooth-picker-panel .selection-count {
  width: 38px;
  height: 38px;
  font-size: 0.95rem;
}

.tooth-picker-panel .chart-shell {
  padding: 12px;
  border-radius: 20px;
}

.tooth-picker-panel .dental-chart {
  max-width: clamp(240px, 32vw, 420px);
}

.tooth-picker-panel .selector-footer {
  margin-top: 12px;
  padding: 12px 14px;
}

.section-title {
  font-size: 1.18rem;
  font-weight: 700;
  border-left: 5px solid var(--lab-accent);
  padding-left: 12px;
  margin-bottom: 16px;
  color: var(--lab-text-strong);
  display: flex;
  align-items: center;
  gap: 10px;
  letter-spacing: 0.2px;
}

.form-field {
  margin-bottom: 16px;
  min-width: 0;
}

label {
  font-weight: 600;
  display: block;
  margin-bottom: 6px;
  color: var(--lab-text);
  font-size: 0.82rem;
  letter-spacing: 0.2px;
}

input:not([type="radio"]):not([type="checkbox"]),
select,
textarea {
  width: 100%;
  padding: 10px 14px;
  border: 1px solid var(--lab-border-strong);
  border-radius: 14px;
  font-size: 0.88rem;
  background: var(--lab-surface);
  color: var(--lab-text-strong);
  box-sizing: border-box;
  transition:
    border-color 0.2s,
    box-shadow 0.2s;
}

input:not([type="radio"]):not([type="checkbox"])::placeholder,
textarea::placeholder {
  color: #6f857a;
}

input:not([type="radio"]):not([type="checkbox"]):focus,
select:focus,
textarea:focus {
  outline: none;
  border-color: var(--lab-accent);
  box-shadow: 0 0 0 3px var(--lab-focus);
}

.radio-group {
  display: flex;
  gap: 20px;
  align-items: center;
  flex-wrap: wrap;
}

.radio-group label {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  margin: 0;
  font-weight: 600;
}

.radio-group input,
.styled-table input[type="radio"],
.styled-table input[type="checkbox"] {
  width: auto;
  padding: 0;
  border-radius: 999px;
}

/* Grid untuk produk dengan checkbox */
.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 12px 20px;
  margin-bottom: 8px;
}

.product-checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 500;
  color: var(--lab-text-strong);
  margin: 0;
  cursor: pointer;
}

.product-checkbox input[type="checkbox"] {
  width: 18px;
  height: 18px;
  margin: 0;
  accent-color: var(--lab-accent);
}

.product-group-title {
  font-weight: 700;
  color: var(--lab-accent-strong);
  margin-top: 8px;
  margin-bottom: 4px;
  font-size: 0.85rem;
  grid-column: 1 / -1;
  border-bottom: 1px dashed var(--lab-border);
  padding-bottom: 4px;
}

.product-other-input {
  grid-column: 1 / -1;
}

.styled-table {
  width: 100%;
  border-collapse: collapse;
  margin: 12px 0 6px;
  font-size: 0.82rem;
  background: var(--lab-surface);
  border-radius: 12px;
  overflow: hidden;
}

.styled-table th,
.styled-table td {
  border: 1px solid var(--lab-table-border);
  padding: 10px 8px;
  text-align: center;
}

.styled-table th {
  background: var(--lab-table-head);
  color: var(--lab-text-strong);
  text-transform: uppercase;
  letter-spacing: 0.6px;
  font-size: 0.72rem;
}

.btn-reset,
.btn-submit {
  border: none;
  padding: 12px 28px;
  border-radius: 999px;
  font-weight: 700;
  cursor: pointer;
  transition:
    transform 0.2s ease,
    box-shadow 0.2s ease;
}

.btn-reset {
  background: #496b5a;
  color: #ffffff;
}

.btn-submit {
  background: var(--lab-accent);
  color: #ffffff;
}

.btn-reset:hover,
.btn-submit:hover {
  transform: translateY(-1px);
  box-shadow: 0 8px 18px -12px rgba(13, 48, 73, 0.45);
}

.preview-section {
  background: var(--lab-accent-soft);
}

.preview-text {
  white-space: pre-wrap;
  background: var(--lab-surface);
  padding: 14px;
  border-radius: 14px;
  font-size: 0.8rem;
  border: 1px solid var(--lab-border);
}

footer {
  text-align: center;
  margin-top: 30px;
  font-size: 0.75rem;
  color: var(--lab-text-muted);
}

/* ========== MEDIA QUERIES HANYA UNTUK MOBILE ========== */
@media (max-width: 780px) {
  .form-container {
    padding: 18px 16px;
  }
  .grid-2 {
    grid-template-columns: 1fr;
    gap: 12px;
  }
  .split-layout {
    grid-template-columns: 1fr;
  }
  .split-left,
  .split-right {
    gap: 16px;
  }
  .products-grid {
    grid-template-columns: 1fr 1fr;
  }
  .lab-header h1 {
    font-size: 1.7rem;
  }
}

@media (max-width: 640px) {
  .dental-lab-app {
    padding: 20px 12px 32px;
  }
  .form-container {
    padding: 16px 14px;
  }
  .lab-header h1 {
    font-size: 1.4rem;
  }
  .lab-header p {
    font-size: 0.85rem;
  }
  .contact-info {
    font-size: 0.7rem;
    padding: 6px 12px;
    line-height: 1.4;
  }
  .section-title {
    font-size: 1rem;
  }
  .form-field label {
    font-size: 0.75rem;
  }
  input:not([type="radio"]):not([type="checkbox"]),
  select,
  textarea {
    font-size: 0.85rem;
    padding: 8px 12px;
  }
  .products-grid {
    grid-template-columns: 1fr;
    gap: 8px;
  }
  .styled-table th,
  .styled-table td {
    padding: 6px 4px;
    font-size: 0.7rem;
  }
  .btn-reset,
  .btn-submit {
    padding: 8px 18px;
    font-size: 0.85rem;
  }
  div[style*="justify-content: flex-end"] {
    gap: 12px !important;
    flex-wrap: wrap;
    justify-content: center !important;
  }
  .styled-table {
    display: block;
    overflow-x: auto;
    white-space: nowrap;
  }
  .tooth-picker-panel .dental-chart {
    max-width: 100%;
    transform: scale(0.95);
    transform-origin: center;
  }
  .tooth-picker-panel .chart-shell {
    overflow-x: auto;
    padding: 8px;
  }
  .preview-text {
    font-size: 0.7rem;
    padding: 10px;
  }
}

@media (max-width: 480px) {
  .lab-header h1 {
    font-size: 1.2rem;
  }
  .contact-info {
    font-size: 0.65rem;
    word-break: break-word;
    text-align: center;
  }
  .form-section {
    padding: 14px 12px;
  }
  .radio-group {
    gap: 12px;
    flex-wrap: wrap;
  }
  .radio-group label {
    font-size: 0.75rem;
  }
  .styled-table th,
  .styled-table td {
    padding: 5px 3px;
    font-size: 0.65rem;
  }
  .btn-reset,
  .btn-submit {
    width: 100%;
    justify-content: center;
  }
  div[style*="display: flex; justify-content: flex-end"] {
    flex-direction: column;
    align-items: stretch;
  }
  .tooth-picker-panel .dental-chart {
    transform: scale(0.85);
  }
}
</style>
