<script setup lang="ts">
import { ref } from 'vue';
import { searchMovies } from './services/api';
import { type Movie } from './type';

const query = ref('');
const movies = ref<Movie[]>([]);
const loading = ref(false);
const error = ref<string | null>(null);

const handleSearch = async () => {
  if (!query.value) return;

  loading.value = true;
  error.value = null;
  movies.value = [];

  try {
    const results = await searchMovies(query.value);
    if (results.length === 0) {
      error.value = 'Nenhum filme encontrado com este título.';
    }
    movies.value = results;
  } catch (err) {
    error.value = 'Falha ao buscar filmes. Tente novamente mais tarde.';
  } finally {
    loading.value = false;
  }
};
</script>

<template>
  <div>
    <h1 class="titulo">React Flix</h1>
    <form @submit.prevent="handleSearch">
      <input
        type="text"
        v-model="query"
        placeholder="Digite o nome do filme..."/>
      <button type="submit">Buscar</button>
    </form>

    <div>
      <p v-if="loading">Buscando...</p>
      <p v-if="error" style="color: red">{{ error }}</p>
      <div v-for="movie in movies" :key="movie.imdbID">
        <h3>{{ movie.Title }}</h3>
        <img :src="movie.Poster" :alt="movie.Title" width="100" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.logo {
  height: 6em;
  padding: 1.5em;
  will-change: filter;
  transition: filter 300ms;
}
.logo:hover {
  filter: drop-shadow(0 0 2em #646cffaa);
}
.logo.vue:hover {
  filter: drop-shadow(0 0 2em #42b883aa);
}
</style>