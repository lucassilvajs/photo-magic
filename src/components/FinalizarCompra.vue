<template>
  <section>
    <h2>Forma de pagamento</h2>
    <ErroNotificacao :erros="erros"/>
    <div class="d-flex flex-direction-row mb-4">
      <button @click="sendToPayment('pix')" class="btn btn-outline-success mr-2">PIX</button>
      <button @click="sendToPayment('credit_card')" class="btn btn-outline-success mr-2">Cartão de crédito</button>
      <button @click="sendToPayment('voucher')" class="btn btn-outline-success mr-2">Saldo</button>
    </div>
    <div v-if="paymentMethod">
      {{ paymentMethod | debug }}
      <Revisar />
    </div>



  </section>
</template>

<script>
import UsuarioForm from "@/components/UsuarioForm.vue";
import Revisar from "@/components/Payment/Revisar.vue";
import { api } from "@/services.js";
import { mapState } from "vuex";

export default {
  name: "FinalizarCompra",
  components: {
    UsuarioForm,
    Revisar
  },
  props: ["produto"],
  data() {
    return {
      paymentMethod: null,
      erros: []
    };
  },
  computed: {
    ...mapState(["usuario"]),
    compra() {
      return {
        comprador_id: this.usuario.email,
        vendedor_id: this.produto.usuario_id,
        produto: this.produto,
        endereco: {
          cep: this.usuario.cep,
          rua: this.usuario.rua,
          numero: this.usuario.numero,
          bairro: this.usuario.bairro,
          cidade: this.usuario.cidade,
          estado: this.usuario.estado
        }
      };
    }
  },
  methods: {
    criarTransacao() {
      return api.post("/transacao", this.compra).then(() => {
        this.$router.push({ name: "compras" });
      });
    },
    sendToPayment(method) {
      this.paymentMethod = method;
    },
    finalizarCompra() {
      this.erros = [];
      if (this.$store.state.login) {
        this.criarTransacao();
      } else {
        this.criarUsuario();
      }
    }
  }
};
</script>

<style scoped>
h2 {
  margin-top: 40px;
  margin-bottom: 20px;
}
</style>
