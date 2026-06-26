<template>
  <div>
    <h2>Lista de Usuarios</h2>

    <div v-if="usuarios.length">
      <div
        v-for="usuario in usuarios"
        :key="usuario.id"
        class="usuario"
      >
        <img :src="usuario.avatar" :alt="usuario.first_name" width="80">
        <p>
          <strong>{{ usuario.first_name }} {{ usuario.last_name }}</strong>
        </p>
        <p>{{ usuario.email }}</p>
      </div>
    </div>

    <div v-else>
      Cargando usuarios...
    </div>
  </div>
</template>

<script>
import axios from 'axios'

export default {
  name: 'ApiExample',

  data() {
    return {
      usuarios: []
    }
  },

  methods: {
    async obtenerUsuarios() {
      try {
        const response = await axios.get(
          'https://reqres.in/api/users',
          {
            headers: {
              'x-api-key': 'reqres_9b25783547074993864374693a6e67d6'
            }
          }
        )

        this.usuarios = response.data.data

      } catch (error) {
        console.error('Error al obtener usuarios:', error)
      }
    }
  },

  mounted() {
    this.obtenerUsuarios()
  }
}
</script>

<style scoped>
.usuario {
  border: 1px solid #ccc;
  padding: 10px;
  margin: 10px;
}

img {
  border-radius: 50%;
}
</style>