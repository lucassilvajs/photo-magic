<template>
  <section class="usuario">
    <div>
      <nav class="sidenav">
        <ul>
          <li>
            <router-link :to="{name: 'usuario'}">Melhorar imagem</router-link>
          </li>
          <li>
            <router-link :to="{name: 'compras'}">Minhas imagens</router-link>
          </li>
          <li>
            <router-link :to="{name: 'usuario-editar'}">Editar Usuário</router-link>
          </li>
          <li>
            <button @click="deslogar">Sair</button>
          </li>
        </ul>
      </nav>
      <SaldoBox />
    </div>
    <transition mode="out-in">
      <router-view></router-view>
    </transition>
  </section>
</template>

<script>
import SaldoBox from "@/components/SaldoBox.vue";
export default {
  name: "Usuario",
  components: {
    SaldoBox
  },
  methods: {
    deslogar() {
      this.$store.dispatch("deslogarUsuario");
      this.$router.push("/login");
    }
  },
  created() {
    document.title = "Usuário";
  }
};
</script>

<style scoped>
.usuario {
  display: grid;
  grid-template-columns: minmax(140px, 200px) 1fr;
  max-width: 900px;
  margin: 40px auto;
  grid-gap: 30px;
  padding: 20px;
}

@media screen and (max-width: 500px) {
  .usuario {
    grid-template-columns: 1fr;
    margin: 0px auto;
  }
}

.sidenav a,
.sidenav button {
  padding: 10px;
  display: block;
  background: #f4f7fc;
  margin-bottom: 10px;
  border-radius: 4px;
}

.sidenav a.router-link-exact-active,
.sidenav a:hover,
.sidenav button:hover {
  background: #87f;
  color: #fff;
}

.sidenav button {
  border: none;
  width: 100%;
  font-size: 1rem;
  text-align: left;
  font-family: "Avenir", Helvetica, Arial, sans-serif;
  cursor: pointer;
}
</style>
