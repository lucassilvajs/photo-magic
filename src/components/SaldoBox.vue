<template>
  <div class="saldo-box">
    <div class="saldo-header">
      <img :src="imagem" alt="Ícone" class="saldo-img" />
      <div class="saldo-info">
        <span class="saldo-nome">{{ nome }}</span>
      </div>
    </div>
    <div class="saldo-footer">
      <span class="saldo-label">Saldo:</span>
      <span class="saldo-valor">{{ saldo | numeroPreco}}</span>
    </div>
  </div>
</template>

<script>
export default {
  name: "SaldoBox",
  props: {
    nome: {
      type: String,
      default: "Usuário"
    },
    saldo: {
      type: [Number, String],
      default: 15.50
    },
    imagem: {
      type: String,
      default: "https://placehold.co/40x40/EEE/F00"
    }
  }
};
</script>

<style scoped>
.saldo-box {
  border: 1px solid #e0e0e0;
  border-radius: 8px;
  padding: 8px;
  width: 100%;
  background: #fff;
  box-shadow: 0 2px 8px rgba(0,0,0,0.04);
}
.saldo-header {
  display: flex;
  align-items: center;
  margin-bottom: 12px;
}
.saldo-img {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  margin-right: 12px;
}
.saldo-info {
  flex: 1;
}
.saldo-nome {
  font-weight: bold;
  font-size: 1.1em;
}
.saldo-footer {
  margin-top: 4px;
}
.saldo-label {
  color: #888;
  font-size: 0.95em;
}
.saldo-valor {
  font-size: 1.2em;
  font-weight: bold;
  margin-left: 8px;
}
</style>
