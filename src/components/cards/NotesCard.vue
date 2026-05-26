<template>
  <div class="form-section">
    <div class="section-title">
      <i class="fas fa-sticky-note"></i> Catatan Lab & Permintaan Tambahan
    </div>
    <div class="grid-2">
      <div>
        <div class="form-field">
          <label>Catatan Khusus Lab</label>
          <textarea
            rows="3"
            v-model="form.labNotes"
            placeholder="SCP Rahang Atas, Galangan Gript Rahang atas, atau permintaan khusus lainnya ..."
          ></textarea>
        </div>
      </div>
      <div>
        <div class="section-title" style="margin-bottom: 12px">
          <i class="fas fa-microscope"></i> Permintaan Tambahan
        </div>
        <label
          ><input type="checkbox" v-model="form.requestStain" /> Tambahan
          occlusal stain khusus</label
        >
        <br />
        <label
          ><input type="checkbox" v-model="form.requestModel" /> Model Study
          tambahan</label
        >
        <br />
        <label
          ><input type="checkbox" v-model="form.requestArticulator" />
          Articulator request</label
        >
        <div class="form-field" style="margin-top: 12px">
          <label>Lainnya</label>
          <input v-model="form.otherRequest" placeholder="Sebutkan" />
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "NotesCard",
  props: {
    form: {
      type: Object,
      required: true,
    },
  },
};
</script>
