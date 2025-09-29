<template>
  <DefaultLayoutOrganisateur>
    <p class="text-[#282831] mb-6 text-base sm:text-lg">
      Voici la liste de vos scanneurs
    </p>
    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-4">
      <h2 class="text-[#2F32A6] text-lg sm:text-2xl mb-2 sm:mb-0 font-semibold">Liste des scanneurs</h2>
      <button
        @click="fetchScanneurs"
        :disabled="loading"
        class="mt-2 sm:mt-0 bg-blue-500 text-white px-3 py-1 rounded hover:bg-blue-600 flex items-center justify-center disabled:opacity-50"
      >
        <svg v-if="loading" class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
          <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
          <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4l3-3-3-3v4a8 8 0 100 16v-4l-3 3 3 3v-4a8 8 0 01-8-8z"></path>
        </svg>
        <span v-else>🔄 Rafraîchir</span>
      </button>
    </div>
    <!-- Skeleton Loader -->
    <div v-if="loading" class="space-y-2">
      <div v-for="n in 5" :key="n" class="animate-pulse flex space-x-4 p-4 border rounded-lg bg-gray-100">
        <div class="h-6 bg-gray-300 rounded w-1/3"></div>
        <div class="h-6 bg-gray-300 rounded w-1/3"></div>
        <div class="h-6 bg-gray-300 rounded w-1/3"></div>
      </div>
    </div>
    <div v-else-if="scanneurs.length === 0" class="text-center py-10 text-gray-500">
      Rafraichissez la page à nouveau!
    </div>

    <!-- Tableau amélioré -->
    <div v-else class="overflow-x-auto rounded-lg border border-gray-200 shadow-sm">
      <table class="min-w-full text-sm text-left border-collapse">
        <thead class="bg-gray-50 text-gray-700 uppercase text-xs">
          <tr>
            <th class="px-4 py-3 border-b">Titre de l'évènement</th>
            <th class="px-4 py-3 border-b">Nom scanneurs</th>
            <th class="px-4 py-3 border-b">Email</th>
          </tr>
        </thead>
        <tbody>
          <template v-for="(event, index) in scanneurs" :key="index">
            <tr
              v-for="scan in event.scanneurs"
              :key="scan.id"
              class="border-b hover:bg-gray-50 transition-colors duration-200"
            >
              <td class="px-4 py-2">{{ event.titre }}</td>
              <td class="px-4 py-2">{{ scan.name }}</td>
              <td class="px-4 py-2">{{ scan.email }}</td>
            </tr>
          </template>
        </tbody>
      </table>
    </div>
  </DefaultLayoutOrganisateur>
</template>

<script>
import axios from 'axios';
import DefaultLayoutOrganisateur from './DefaultLayoutOrganisateur.vue';

export default {
  name: 'ListeScanneurs',
  components: { DefaultLayoutOrganisateur },
  data() {
    return {
      scanneurs: [],
      loading: false
    };
  },
  methods: {
    async fetchScanneurs() {
      const token = localStorage.getItem('access_token');
      if (!token) return;

      this.loading = true;
      try {
        const { data } = await axios.get('/organisateur/scanneurs/index', {
          headers: {
            Accept: 'application/json',
            Authorization: `Bearer ${token}`
          }
        });
        this.scanneurs = data;
      } catch (error) {
        console.error(error);
      } finally {
        this.loading = false;
      }
    }
  },
  mounted() {
    this.fetchScanneurs();
  }
};
</script>

<style scoped>
.animate-spin {
  animation: spin 1s linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Skeleton animation */
.animate-pulse {
  animation: pulse 1.5s ease-in-out infinite;
}
@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}
</style>
