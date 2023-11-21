<script setup>
import { ref, onMounted, computed } from 'vue';
import PokemonCard from './components/PokemonCard.vue';

// --- Estado Reativo (Composition API) ---
const pokemons = ref([]); // Lista de todos os pokémons
const isLoading = ref(true);
const searchTerm = ref(''); // Termo da busca

// --- Lógica de API ---
// Hook 'onMounted' é executado quando o componente é montado na tela
onMounted(async () => {
  try {
    const response = await fetch('https://pokeapi.co/api/v2/pokemon?limit=151'); // Pega os 151 originais
    const data = await response.json();

    // Para cada pokémon, busca seus detalhes (incluindo imagem e tipos)
    const detailedPokemons = await Promise.all(
      data.results.map(async (pokemon) => {
        const res = await fetch(pokemon.url);
        const details = await res.json();
        return {
          id: details.id,
          name: details.name,
          image: details.sprites.front_default,
          types: details.types.map(t => t.type.name),
        };
      })
    );
    pokemons.value = detailedPokemons;
  } catch (error) {
    console.error("Erro ao buscar Pokémon:", error);
  } finally {
    isLoading.value = false;
  }
});

// --- Propriedade Computada para a Busca ---
// 'computed' cria um valor reativo que se recalcula automaticamente
// quando suas dependências (searchTerm ou pokemons) mudam.
const filteredPokemons = computed(() => {
  if (!searchTerm.value) {
    return pokemons.value;
  }
  return pokemons.value.filter(pokemon => 
    pokemon.name.toLowerCase().includes(searchTerm.value.toLowerCase())
  );
});
</script>

<template>
  <h1 class="title">Pokédex com Vue.js</h1>
  <input type="text" v-model="searchTerm" placeholder="Buscar Pokémon..." class="search-bar">

  <div v-if="isLoading" class="loading">
    Carregando...
  </div>
  <div v-else class="pokemon-grid">
    <PokemonCard v-for="pokemon in filteredPokemons" :key="pokemon.id" :pokemon="pokemon" />
  </div>
</template>

<style scoped>
.search-bar {
  display: block;
  width: 100%;
  max-width: 400px;
  margin: 2rem auto;
  padding: 0.8rem;
  font-size: 1rem;
  border-radius: 5px;
  border: 1px solid #ddd;
}

.loading {
  text-align: center;
  font-size: 1.5rem;
  margin-top: 5rem;
}

.pokemon-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 1.5rem;
}
</style>