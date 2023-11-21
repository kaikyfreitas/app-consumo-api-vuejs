<script setup>
// Define as 'props' que este componente espera receber do componente pai
defineProps({
  pokemon: Object
});
</script>

<template>
  <div class="card">
    <img :src="pokemon.image" :alt="pokemon.name" class="card-image" />
    <div class="card-content">
      <h2 class="card-name">{{ pokemon.name }}</h2>
      <p class="card-id">#{{ pokemon.id.toString().padStart(3, '0') }}</p>
      <div class="card-types">
        <span v-for="type in pokemon.types" :key="type" :class="['type-badge', `type-${type}`]">
          {{ type }}
        </span>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* 'scoped' significa que este CSS só se aplica a este componente */
.card {
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
  text-align: center;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  overflow: hidden;
}
.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0,0,0,0.2);
}
.card-image {
  background-color: #f2f2f2;
  width: 150px;
  height: 150px;
  margin: 1rem auto 0;
}
.card-content {
  padding: 1.5rem;
}
.card-name {
  text-transform: capitalize;
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
  color: #333;
}
.card-id {
  color: #999;
  font-weight: 600;
}
.card-types {
  margin-top: 1rem;
}
.type-badge {
  display: inline-block;
  padding: 0.3rem 0.8rem;
  border-radius: 15px;
  color: white;
  font-size: 0.8rem;
  margin: 0 0.2rem;
}
/* Cores para alguns tipos de Pokémon */
.type-grass { background-color: #78C850; }
.type-fire { background-color: #F08030; }
.type-water { background-color: #6890F0; }
.type-bug { background-color: #A8B820; }
.type-normal { background-color: #A8A878; }
.type-poison { background-color: #A040A0; }
.type-electric { background-color: #F8D030; }
.type-ground { background-color: #E0C068; }
.type-fairy { background-color: #EE99AC; }
.type-fighting { background-color: #C03028; }
.type-psychic { background-color: #F85888; }
.type-rock { background-color: #B8A038; }
.type-ghost { background-color: #705898; }
.type-ice { background-color: #98D8D8; }
.type-dragon { background-color: #7038F8; }
.type-flying { background-color: #A890F0; }
</style>