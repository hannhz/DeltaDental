<template>
  <div class="form-section">
    <div class="section-title">
      <i class="fas fa-boxes"></i> KINDS OF PRODUCT
    </div>
    <div class="products-grid">
      <div class="product-group-title">All Porcelain</div>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Zirconia Monolithic"
          v-model="form.selectedProducts"
        />
        Zirconia Monolithic
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Zirconia Layered"
          v-model="form.selectedProducts"
        />
        Zirconia Layered
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="E-max Press"
          v-model="form.selectedProducts"
        />
        E-max Press
      </label>

      <div class="product-group-title">Implant</div>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Implant (All Porcelain)"
          v-model="form.selectedProducts"
        />
        All Porcelain
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Implant (Pfm)"
          v-model="form.selectedProducts"
        />
        Pfm
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Implant (Surgical Guide)"
          v-model="form.selectedProducts"
        />
        Surgical Guide
      </label>

      <div class="product-group-title">Metal & Porcelain</div>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Pfm (Metal & Porcelain)"
          v-model="form.selectedProducts"
        />
        Pfm
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Full Cast"
          v-model="form.selectedProducts"
        />
        Full Cast
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Inlay / Onlay"
          v-model="form.selectedProducts"
        />
        Inlay / Onlay
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Pin / Post Core"
          v-model="form.selectedProducts"
        />
        Pin / Post Core
      </label>
      <label class="product-checkbox">
        <input type="checkbox" value="Magnit" v-model="form.selectedProducts" />
        Magnit
      </label>

      <div class="product-group-title">Removable</div>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Thermosens"
          v-model="form.selectedProducts"
        />
        Thermosens
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Valplast"
          v-model="form.selectedProducts"
        />
        Valplast
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Acrylic"
          v-model="form.selectedProducts"
        />
        Acrylic
      </label>

      <div class="product-group-title">Orthodonty</div>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Clear Retainer"
          v-model="form.selectedProducts"
        />
        Clear Retainer
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Try Bleaching"
          v-model="form.selectedProducts"
        />
        Try Bleaching
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Mouth Guard"
          v-model="form.selectedProducts"
        />
        Mouth Guard
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Night Guard"
          v-model="form.selectedProducts"
        />
        Night Guard
      </label>
      <label class="product-checkbox">
        <input
          type="checkbox"
          value="Ortho + Ekspansion Screw"
          v-model="form.selectedProducts"
        />
        Ortho + Ekspansion Screw
      </label>

      <div class="product-group-title">Other</div>
      <div class="product-other-input">
        <input v-model="form.otherProduct" placeholder="Tulis produk lainnya" />
      </div>
    </div>
    <div class="form-field" style="margin-top: 12px">
      <label>Detail / Spesifikasi tambahan</label>
      <input
        v-model="form.productDetail"
        placeholder="Misal: warna, ukuran, implan merk"
      />
    </div>
  </div>
</template>

<script>
export default {
  name: "ProductKindsCard",
  props: {
    form: {
      type: Object,
      required: true,
    },
  },
};
</script>
