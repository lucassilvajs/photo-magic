<template>
  <div v-if="show" class="modal-backdrop" @click.self="closeModal">
    <div class="modal-content">
      <h3 class="mb-3">Digite o texto</h3>
      <input v-model="inputValue" type="text" class="form-control mb-3" placeholder="Digite algo...">
      <div class="d-flex justify-content-end gap-2">
        <button class="btn btn-secondary mr-2" @click="closeModal">Cancelar</button>
        <button class="btn btn-primary" @click="save">Salvar</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "ModalTexto",
  props: {
    show: {
      type: Boolean,
      default: false
    },
    value: {
      type: String,
      default: ''
    }
  },
  data() {
    return {
      inputValue: this.value
    };
  },
  watch: {
    value(val) {
      this.inputValue = val;
    },
    show(val) {
      if (!val) this.inputValue = this.value;
    }
  },
  methods: {
    closeModal() {
      this.$emit('close');
    },
    save() {
      this.$emit('save', this.inputValue);
      this.closeModal();
    }
  }
};
</script>

<style scoped>
.modal-backdrop {
  position: fixed;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(0,0,0,0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}
.modal-content {
  background: #fff;
  border-radius: 8px;
  padding: 2rem;
  min-width: 320px;
  max-width: 90vw;
  box-shadow: 0 8px 32px rgba(0,0,0,0.2);
}
.form-control {
  width: 100%;
  padding: 0.5rem 1rem;
  border: 1px solid #ccc;
  border-radius: 4px;
  font-size: 1rem;
}
</style>
