<template>
  <div class="form-section">
    <div class="section-title">
      <i class="fas fa-user-md"></i> Data Pasien & Dokter
    </div>
    <div class="form-field">
      <label>Dr / Dokter</label>
      <input v-model="form.doctor" placeholder="Dr. Rahang Sp. Pflo" />
    </div>
    <div class="form-field">
      <label>Patient</label>
      <input v-model="form.patient" placeholder="Tn. Soojan" />
    </div>
    <div class="form-field">
      <label>Date</label>
      <input type="date" v-model="form.date" />
    </div>
    <div class="form-field">
      <label>Sex</label>
      <div class="radio-group">
        <label
          ><input type="radio" value="Male" v-model="form.sex" /> Male</label
        >
        <label
          ><input type="radio" value="Female" v-model="form.sex" />
          Female</label
        >
      </div>
    </div>
    <div class="form-field">
      <label>Return date</label>
      <input type="date" v-model="form.returnDate" />
    </div>
  </div>
</template>

<script>
export default {
  name: "PatientDoctorCard",
  props: {
    form: {
      type: Object,
      required: true,
    },
  },
};
</script>
