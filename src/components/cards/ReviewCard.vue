<template>
  <div class="form-section">
    <div class="section-title">
      <i class="fas fa-clipboard-list"></i> FORM KETERANGAN
    </div>
    <table class="styled-table">
      <thead>
        <tr>
          <th>NO</th>
          <th>FORM KETERANGAN</th>
          <th>ADA</th>
          <th>TIDAK ADA</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(item, idx) in keteranganItems" :key="idx">
          <td>{{ idx + 1 }}</td>
          <td style="text-align: left">{{ item.name }}</td>
          <td>
            <input
              type="radio"
              :name="'keterangan' + idx"
              value="ADA"
              v-model="item.status"
            />
          </td>
          <td>
            <input
              type="radio"
              :name="'keterangan' + idx"
              value="TDAH"
              v-model="item.status"
            />
          </td>
        </tr>
      </tbody>
    </table>
    <div class="form-field">
      <label>NOTES:</label>
      <textarea
        rows="2"
        v-model="form.ketNotes"
        placeholder="Catatan tambahan keterangan"
      ></textarea>
    </div>

    <div class="section-title" style="margin-top: 18px">
      <i class="fas fa-chart-line"></i> ANALISA
    </div>
    <table class="styled-table">
      <thead>
        <tr>
          <th>NO</th>
          <th>ANALISA</th>
          <th>OKE</th>
          <th>KURANG</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(ana, idx) in analisaItems" :key="idx">
          <td>{{ idx + 1 }}</td>
          <td style="text-align: left">{{ ana.name }}</td>
          <td>
            <input
              type="radio"
              :name="'analisa' + idx"
              value="OKE"
              v-model="ana.status"
            />
          </td>
          <td>
            <input
              type="radio"
              :name="'analisa' + idx"
              value="KURANG"
              v-model="ana.status"
            />
          </td>
        </tr>
      </tbody>
    </table>
    <div class="form-field">
      <label>NOTES:</label>
      <input
        v-model="form.analisaNotes"
        placeholder="Keterangan lebih lanjut jika ada kekurangan"
      />
    </div>

    <div class="section-title" style="margin-top: 18px">
      <i class="fas fa-drafting-compass"></i> QUALITY CONTROL
    </div>
    <table class="styled-table">
      <thead>
        <tr>
          <th>Desain</th>
          <th>Fitting</th>
          <th>Porcelain</th>
          <th>Finishing</th>
          <th>OK</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><input type="checkbox" v-model="form.qcDesain" />OK</td>
          <td><input type="checkbox" v-model="form.qcFitting" />OK</td>
          <td><input type="checkbox" v-model="form.qcPorcelain" />OK</td>
          <td><input type="checkbox" v-model="form.qcFinishing" />OK</td>
          <td>
            <input type="checkbox" v-model="form.qcOverall" />FINAL OK
          </td>
        </tr>
      </tbody>
    </table>
    <div class="form-field">
      <label>Catatan proses</label>
      <input
        v-model="form.progressNote"
        placeholder="Contoh: desain sudah sesuai, perlu adjustment sedikit"
      />
    </div>
  </div>
</template>

<script>
export default {
  name: "ReviewCard",
  props: {
    form: {
      type: Object,
      required: true,
    },
    keteranganItems: {
      type: Array,
      required: true,
    },
    analisaItems: {
      type: Array,
      required: true,
    },
  },
};
</script>
