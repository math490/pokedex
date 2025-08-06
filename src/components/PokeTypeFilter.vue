<template>
  <v-container style="max-width: 300px;" class="mt-4">
    <v-select
      v-model="selectedType"
      :items="types"
      label="Filtrar por tipo"
      clearable
      @update:modelValue="emitFilter"
    />
  </v-container>
</template>

<script lang="ts">
import { defineComponent } from "vue";
import axios from "axios";
import { getPokemonByName } from "@/services/pokemonService";

export default defineComponent({
  data() {
    return {
      types: [] as string[],
      selectedType: null as string | null,
    };
  },

  async mounted() {
    await this.loadTypesFromPokemons();
  },

  methods: {
    async loadTypesFromPokemons() {
      const url = "https://pokeapi.co/api/v2/pokemon?offset=0&limit=2000";
      const response = await axios.get(url);

      const typeSet = new Set<string>();

      await Promise.all(
        response.data.results.map(async (pokemon: { name: string }) => {
          const details = await getPokemonByName(pokemon.name);
          details.types.forEach((t: { type: { name: string } }) =>
            typeSet.add(t.type.name)
          );
        })
      );

      this.types = Array.from(typeSet).sort();
    },

    emitFilter(value: string | null) {
      this.$emit("typeSelected", value);
    },
  },
});
</script>
