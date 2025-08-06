<template>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Pixelify+Sans:wght@400..700&display=swap"
    rel="stylesheet"
  />
  <link
    href="https://fonts.googleapis.com/css2?family=Jersey+10&display=swap"
    rel="stylesheet"
  />
  <div class="container">
    <div class="container-item" v-for="pokemon in pokemons" :key="pokemon.name">
      <v-card color="purple" height="300" width="220" class="cartoes">
        <div class="blur"></div>
        <v-card-title class="text-no-wrap" style="width: 15rem; -webkit-text-stroke-width: 0.3px; -webkit-text-stroke-color: black;">{{ pokemon.name.toUpperCase() }}</v-card-title>
        <div class="pokemon-description">
          <span>Types:</span>
          <v-chip
            v-for="(item, index) in pokemon.type"
            :key="index"
            density="compact"
            :style="{ background: getTypeColor(item), letterSpacing: 2 + 'px', fontSize: 18 + 'px' }"
            color="white"
          >
            {{ item.toUpperCase() }}
          </v-chip>
        </div>
        <div class="pokemon-description">
          <span>Height: </span>
          <v-chip density="compact" :style="{ fontSize: 18 + 'px' }">
            {{ pokemon.height / 10 }} m
          </v-chip>
        </div>
        <div class="pokemon-description">
          <span>Weight:</span>
          <v-chip :style="{ fontSize: 18 + 'px' }" density="compact"> {{ pokemon.weight / 10 }} kg </v-chip>
        </div>
        <v-img class="pokemon-image" :src="pokemon.image" :width="150"></v-img>
      </v-card>
    </div>
  </div>
</template>

<script lang="ts">
import { defineComponent } from "vue";

export default defineComponent({
  props: ["pokemons"],
  data(){
    return {

    }
  },
  methods: {
    getTypeColor(type) {
      const colors = {
        psychic: '#e913e9',
        dark: '#383383',
        ghost: '#3226da',
        dragon: '#3a8fff',
        fairy: '#ff92c0',
        electric: '#ecf840',
        fire: '#ff0000',
        water: '#17b2f0',
        ice: '#00eeff',
        grass: '#78c850',
        poison: '#c454f8',
        bug: '#91ff00',
        fighting: '#ff8800',
        normal: '#c5c5c5',
        flying: '#a8f2ff',
        ground: '#c7ad3a',
        steel: '#4b96ad',
        rock: '#63798d'
      };
      return colors[type] || '#e913e9';
    }
  }
});
</script>

<style scoped>
/* Container da lista */

.container {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
}

.container-item {
  margin: 15px;
}

/* Cartões dos pokemons*/

.pokemon-description {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  font-family: "Jersey 10", sans-serif;
  -webkit-text-stroke-width: 0.8px;
  -webkit-text-stroke-color: black;
  font-size: 20px;
}

.cartoes {
  font-family: "Pixelify Sans", sans-serif;
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  border-radius: 20px;
  box-shadow: 0 10px 30px var(--shadow);
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  cursor: pointer;
}

.blur {
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: linear-gradient(rgba(77, 10, 97, 0.651));
  opacity: 1;
  transform: rotate(30deg);
  transition: opacity 0.3s ease;
  z-index: 4;
}

.cartoes:hover .blur {
  opacity: 0;
}

.pokemon-image {
  z-index: 3;
}

/* Animações */

.cartoes:hover {
  transform: translateY(-10px) scale(1.03) rotate(1deg);
  z-index: 2;
  transform: translateY(-10px) scale(1.03) rotate(1deg);
  box-shadow: 0 15px 35px var(--highlight);
  z-index: 2;
}

.cartoes:hover .pokemon-image {
  animation: float 2s ease-in-out infinite;
}

.cartoes::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 5px;
  background: linear-gradient(to right, var(--primary-light), var(--highlight));
}

@keyframes float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}
</style>
