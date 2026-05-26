<template>
  <div class="form-section">
    <div class="section-title">
      <i class="fas fa-palette"></i> Spesifikasi Warna & Pontic
    </div>
    <div class="form-field">
      <label>Occlusal stain</label>
      <div class="radio-group">
        <label
          ><input type="radio" value="Yes" v-model="form.occlusalStain" />
          Yes</label
        >
        <label
          ><input type="radio" value="No" v-model="form.occlusalStain" />
          No</label
        >
      </div>
    </div>
    <div class="form-field">
      <label>Pontic (A - E)</label>
      <select v-model="form.ponic">
        <option v-for="letter in ponicLetters" :key="letter" :value="letter">
          {{ letter }}
        </option>
      </select>
    </div>
    <div class="form-field">
      <label>Shade</label>
      <select v-model="form.shade">
        <option v-for="shade in shadeOptions" :key="shade" :value="shade">
          {{ shade }}
        </option>
      </select>
    </div>
    <div class="form-field">
      <label>Catatan Khusus (SCP / Galangan)</label>
      <input
        v-model="form.specialNotes"
        placeholder="SCP Rahang Atas, Galangan Gript Rahang atas"
      />
    </div>
  </div>
</template>

<script>
export default {
  name: "ColorSpecCard",
  props: {
    form: {
      type: Object,
      required: true,
    },
    ponicLetters: {
      type: Array,
      required: true,
    },
    shadeOptions: {
      type: Array,
      required: true,
    },
  },
};
</script>
