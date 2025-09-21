<template>
  <!-- Criar validação para verificar se a imagem foi adquirida ou não -->
  <section>
    <div v-if="produto" class="produto">
      <ul class="fotos" v-if="produto.fotos">
        {{ photoAddInCart | debug}}
        <li v-for="(foto, index) in produto.fotos" :key="index" class="d-flex flex-row align-center">
          <div class="d-flex flex-column justify-content-center px-3" style="margin-bottom: 20px;">
            <button
              v-if="false"
              class="btn btn-info p-1 my-1"
              @click="openModal = foto.id"
              ><i class="fas fa-pencil"></i></button>
            <button
              v-if="foto.srcCompleted"
              class="btn btn-success p-1 my-1"
            >
              <i class="fas fa-download"></i>
            </button>
            <button
              v-else-if="!photoAddInCart.includes(foto)"
              class="btn btn-success p-1 my-1"
              @click="photoAddInCart.push(foto);"  
            ><i class="fas fa-plus"></i></button>
            <button
              v-else
              class="btn btn-outline-warning p-1 my-1"
              @click="photoAddInCart = photoAddInCart.filter(f => f !== foto);"
            >
              <i class="fas fa-minus"></i>
            </button>
          </div>
          <img-comparison-slider>
            <figure slot="first" class="before">
              <img width="100%" :title="foto.title" :src="foto.src">
              <figcaption>Antes</figcaption>
            </figure>
            <figure slot="second" class="after">
              <img width="100%" :title="foto.title" :src="produto.fotos[index].srcCompleted ? produto.fotos[index].srcCompleted : 'https://placehold.co/600x400/EEE/F00?text=Processando...'">
              <figcaption>Depois</figcaption>
            </figure>
          </img-comparison-slider>
        </li>
      </ul>
      <div class="info">
        <h1>{{ produto.nome }}</h1>
        <p class="preco">{{ totalCarrinho | numeroPreco}}</p>
        <p class="descricao">{{ produto.descricao }}</p>
        <transition mode="out-in" v-if="produto.vendido">
          <FinalizarCompra  />
        </transition>
        <button v-else class="btn btn-disabled" disabled>Produto adquirido</button>
      </div>
    </div>
    <PaginaCarregando v-else />
    <ModalTexto
      :show="openModal"
      @save="addEdit(novoTexto)"
      @close="openModal = 0"
    />
  </section>
</template>

<script>
import { api } from "@/services.js";
import FinalizarCompra from "@/components/FinalizarCompra.vue";
import ModalTexto from "@/components/ModalTexto.vue";
import '@fortawesome/fontawesome-free/css/all.min.css';

export default {
  name: "Produtos",
  props: ["id"],
  components: {
    FinalizarCompra,
    ModalTexto
  },
  data() {
    return {
      produto: null,
      finalizar: false,
      photoAddInCart: [],
      photoAddEdit: [],
      openModal: 0,

    };
  },
  computed: {
    // Soma dos preços das fotos no carrinho
    totalCarrinho() {
      return this.photoAddInCart.reduce((total, foto) => {
        return total + (Number(foto.price) || 0);
      }, 0);
    }
  },
  methods: {
    getProduto() {
      api.get(`/produto/${this.id}`).then(response => {
        this.produto = response.data;
        document.title = this.produto.nome;
      });
    },
    addEdit(novoTexto) {
      const foto = this.produto.fotos.find(f => f.id === this.openModal);
      if (foto) {
        this.photoAddEdit = this.photoAddEdit.filter(f => f !== foto);
        foto.ajust = novoTexto;
        this.photoAddEdit.push(foto);
      }
      this.openModal = 0;
      this.$swal('Enviado!', 'Sua solicitação de ajuste foi enviada com sucesso.', 'success');
    }
  },
  created() {
    this.getProduto();
  }
};
</script>

<style scoped>
.produto {
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-gap: 30px;
  max-width: 900px;
  padding: 60px 20px;
  margin: 0 auto;
}

.preco {
  color: #e80;
  font-weight: bold;
  font-size: 1.5rem;
  margin-bottom: 40px;
}

.fotos {
  grid-row: 1 / 3;
}

.info {
  position: sticky;
  top: 20px;
}

.descricao {
  font-size: 1.2rem;
}

img {
  margin-bottom: 30px;
  box-shadow: 0 4px 8px rgba(30, 60, 90, 0.2);
  border-radius: 4px;
}

.btn-ranek {
  margin-top: 60px;
  width: 200px;
}

.before,
  .after {
    margin: 0;
  }

  .before figcaption,
  .after figcaption {
    background: #fff;
    border: 1px solid #c0c0c0;
    border-radius: 12px;
    color: #2e3452;
    opacity: 0.8;
    padding: 12px;
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    line-height: 100%;
  }

  .before figcaption {
    left: 12px;
  }

  .after figcaption {
    right: 12px;
  }

@media screen and (max-width: 500px) {
  .produto {
    grid-template-columns: 1fr;
  }

  .fotos {
    grid-row: 2;
  }

  .info {
    position: initial;
  }
}
</style>
