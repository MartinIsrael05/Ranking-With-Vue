<template>
  <div class="p-6">
    <h1 class="text-2xl font-bold mb-4">🏆 Player Rankings</h1>

    <table class="table-auto border-collapse border border-gray-400 w-full text-left">
      <thead>
        <tr class="bg-gray-200">
          <th class="border border-gray-400 px-4 py-2">Rank</th>
          <th class="border border-gray-400 px-4 py-2">Player</th>
          <th class="border border-gray-400 px-4 py-2">Points</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(player, index) in sortedPlayers" :key="player.id">
          <td class="border border-gray-400 px-4 py-2">{{ index + 1 }}</td>
          <td class="border border-gray-400 px-4 py-2">{{ player.name }}</td>
          <td class="border border-gray-400 px-4 py-2">{{ player.points }}</td>
        </tr>
      </tbody>
    </table>

    <!-- Add points to simulate updates -->
    <div class="mt-6">
      <button
        v-for="player in players"
        :key="player.id"
        class="px-4 py-2 bg-blue-500 text-white rounded m-1"
        @click="addPoints(player.id)"
      >
        + Add points to {{ player.name }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from "vue";

// Initial players
const players = ref([
  { id: 1, name: "Alice", points: 50 },
  { id: 2, name: "Bob", points: 75 },
  { id: 3, name: "Charlie", points: 20 },
]);

// Sort players by points (highest first)
const sortedPlayers = computed(() =>
  [...players.value].sort((a, b) => b.points - a.points)
);

// Function to add random points
function addPoints(id) {
  const player = players.value.find((p) => p.id === id);
  if (player) {
    player.points += Math.floor(Math.random() * 20) + 5;
  }
}
</script>

<style>
body {
  font-family: sans-serif;
}
</style>
