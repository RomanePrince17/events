<template>
  <DefaultLayoutOrganisateur>
    <p class="text-[#282831] mb-6 text-base sm:text-lg">
      Ici vous pouvez ajouter tous vos événements
    </p>

    <!-- Header avec titre + boutons -->
    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-4 gap-2">
      <h2 class="text-[#2F32A6] text-lg sm:text-2xl">Liste des événements</h2>

      <div class="flex gap-2">
        <button
          @click="fetchEvents"
          class="bg-blue-500 text-white font-bold py-2 px-4 rounded flex items-center gap-2 w-fit"
        >
          <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5"
            stroke="currentColor" class="w-5 h-5">
            <path stroke-linecap="round" stroke-linejoin="round"
              d="M4.5 12a7.5 7.5 0 0112.982-4.682M19.5 12a7.5 7.5 0 01-12.982 4.682M4.5 12H3m16.5 0h1.5" />
          </svg>
          <span>Rafraîchir</span>
        </button>

        <router-link to="/add_events">
          <button
            class="bg-pink-500 text-white font-bold py-2 px-4 rounded flex items-center gap-2 w-fit"
          >
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"
              stroke-width="1.5" stroke="currentColor" class="w-5 h-5">
              <path stroke-linecap="round" stroke-linejoin="round"
                d="M12 4.5v15m7.5-7.5h-15" />
            </svg>
            <span>Ajouter</span>
          </button>
        </router-link>
      </div>
    </div>

    <!-- Loader -->
    <div v-if="loading" class="text-center py-10 text-[#2F32A6]">
      Chargement des événements...
    </div>

    <!-- Si aucun événement -->
    <div v-else-if="data.length === 0" class="text-center py-10">
      <p class="text-[#2F32A6]">Aucun événement pour le moment. Patientez...</p>
    </div>

    <!-- Liste des événements -->
    <div v-else class="grid gap-6 px-4 md:px-20 md:grid-cols-2 lg:grid-cols-3">
      <div
        v-for="event in paginatedEvents"  :key="event.id"
        class="bg-white rounded-xl shadow-md overflow-hidden flex flex-col"
      >
        <img
          :src="event.affiche_url || 'https://via.placeholder.com/400x200?text=Pas+d%27affiche'"
          :alt="event.titre"
          class="w-full h-48 object-cover"
        />
        <div class="p-4 flex-1 flex flex-col justify-between">
          <div>
            <h2 class="text-lg font-semibold mb-2 text-[#2F32A6]">{{ event.titre }}</h2>
            <p class="text-sm text-gray-600 mb-2 line-clamp-3">{{ event.description }}</p>
            <p class="text-sm text-gray-700">📍 {{ event.lieu }}</p>
            <p class="text-sm text-gray-700">📅 Du {{ event.date_debut }} au {{ event.date_fin }}</p>
            <p class="text-sm text-gray-700 mt-1">📌 <strong>Statut :</strong> {{ event.statut }}</p>
          </div>

          <!-- Boutons 2 par ligne -->
          <div class="grid grid-cols-2 gap-2 mt-4">
            <router-link
              :to="`/event_show/${event.id}${event.ticket_id ? `?ticket_id=${event.ticket_id}` : ''}`"
            >
              <button class="w-full bg-blue-500 hover:bg-blue-600 text-white font-semibold py-2 rounded shadow flex items-center justify-center gap-1">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15 12H9m12 0a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
                Voir
              </button>
            </router-link>

            <router-link
              :to="`/event_modif/${event.id}${event.ticket_id ? `?ticket_id=${event.ticket_id}` : ''}`"
            >
              <button class="w-full bg-yellow-500 hover:bg-yellow-600 text-white font-semibold py-2 rounded shadow flex items-center justify-center gap-1">
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M16.862 3.487a2.25 2.25 0 013.182 3.182L7.5 19.213H4.5v-3L16.862 3.487z" />
                </svg>
                Modifier
              </button>
            </router-link>

            <button @click="confirmDelete(event.id)" class="w-full bg-red-500 hover:bg-red-600 text-white font-semibold py-2 rounded shadow flex items-center justify-center gap-1">
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
                <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
              </svg>
              Supprimer
            </button>

            <button @click="ouvrirModal(event.id)" class="w-full bg-pink-500 hover:bg-pink-600 text-white font-semibold py-2 rounded shadow flex items-center justify-center gap-1">
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-4 h-4">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15" />
              </svg>
              Générer
            </button>
          </div>
        </div>
      </div>
    </div>
<!-- Pagination : seulement si data est chargé et non vide -->
<div v-if="!loading && data.length > 0" class="flex justify-center items-center gap-4 mt-6">
  <!-- Flèche gauche -->
  <button
    @click="changePage(currentPage - 1)"
    :disabled="currentPage === 1"
    class="p-2 rounded-full bg-gray-200 hover:bg-gray-300 disabled:opacity-40 transition"
  >
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" class="w-6 h-6 text-gray-700">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
    </svg>
  </button>

  <!-- Numéro de page -->
  <span class="px-3 py-1 font-semibold text-[#2F32A6]">
    {{ currentPage }} / {{ totalPages }}
  </span>

  <!-- Flèche droite -->
  <button
    @click="changePage(currentPage + 1)"
    :disabled="currentPage === totalPages"
    class="p-2 rounded-full bg-gray-200 hover:bg-gray-300 disabled:opacity-40 transition"
  >
    <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor" class="w-6 h-6 text-gray-700">
      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
    </svg>
  </button>
</div>
    <!-- Modal suppression -->
    <div v-if="showDeleteConfirmModal" class="fixed inset-0 px-5 flex items-center justify-center bg-black/30 backdrop-blur-sm bg-opacity-60 z-50">
      <div class="bg-white p-6 rounded-xl w-96 text-center">
        <p class="mb-4">Voulez-vous vraiment supprimer cet événement ?</p>
        <div class="flex justify-around">
          <button 
            @click="deleteEvent" 
            class="bg-pink-500 text-white px-4 py-2 rounded flex items-center justify-center gap-2"
            :disabled="loadingDeleteConfirm"
          >
            <span>Oui</span>
            <svg v-if="loadingDeleteConfirm" class="animate-spin h-4 w-4 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"></path>
            </svg>
          </button>
          <button @click="showDeleteConfirmModal=false" class="bg-gray-300 px-4 py-2 rounded">Non</button>
        </div>
      </div>
    </div>

    <!-- Modal générer scanneur -->
    <div v-if="showModal" class="fixed inset-0 px-5 flex items-center justify-center bg-black/30 backdrop-blur-sm bg-opacity-60 z-50">
      <div class="bg-white p-6 rounded-xl w-96 text-center">
        <p class="mb-4">Nombre de scanneurs à générer :</p>
        <input type="number" v-model.number="nombre" min="1" class="border p-2 w-20 text-center rounded mb-4" />
        <div class="flex justify-around">
          <button 
            @click="generateScanneur" 
            class="bg-pink-500 text-white px-4 py-2 rounded flex items-center justify-center gap-2"
            :disabled="loadingGenerateConfirm"
          >
            <span>Générer</span>
            <svg v-if="loadingGenerateConfirm" class="animate-spin h-4 w-4 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4a4 4 0 00-4 4H4z"></path>
            </svg>
          </button>
          <button @click="fermerModal" class="bg-gray-300 px-4 py-2 rounded">Annuler</button>
        </div>
      </div>
    </div>

    <!-- Popups succès/erreur -->
    <div v-if="successModal" class="fixed bottom-4 right-4 bg-green-500 text-white p-3 rounded shadow z-50">
      Opération réussie !
    </div>

    <div v-if="errorModal" class="fixed bottom-4 right-4 bg-red-500 text-white p-3 rounded shadow z-50">
      Une erreur est survenue.
    </div>

    <div v-if="deleteSuccessModal" class="fixed bottom-4 right-4 bg-green-500 text-white p-3 rounded shadow z-50">
      Événement supprimé avec succès !
    </div>

    <div v-if="deleteErrorModal" class="fixed bottom-4 right-4 bg-red-500 text-white p-3 rounded shadow z-50">
      Échec de la suppression.
    </div>

  </DefaultLayoutOrganisateur>
</template>

<script>
import axios from 'axios';
import DefaultLayoutOrganisateur from './DefaultLayoutOrganisateur.vue';

export default {
  name: 'EventShow',
  components: { DefaultLayoutOrganisateur },
  data() {
    return {
      data: [],
      loading: true,
      eventId: '',
      nombre: 1,
      showModal: false,
      successModal: false,
      errorModal: false,
      deleteSuccessModal: false,
      deleteErrorModal: false,
      showDeleteConfirmModal: false,
      deleting: false,
      eventIdToDelete: null,
      loadingDeleteConfirm: false,
      loadingGenerateConfirm: false,
     // ✅ Pagination
    currentPage: 1,
    perPage: 6,
  };
},
computed: {
  paginatedEvents() {
    const start = (this.currentPage - 1) * this.perPage;
    const end = start + this.perPage;
    return this.data.slice(start, end);
  },
  totalPages() {
    return Math.ceil(this.data.length / this.perPage);
  }

  },
  methods: {
     changePage(page) {
    if (page >= 1 && page <= this.totalPages) {
      this.currentPage = page;
    }
  },
    confirmDelete(eventId) {
      this.eventIdToDelete = eventId;
      this.showDeleteConfirmModal = true;
    },
    async fetchEvents() {
      this.loading = true;
      const token = localStorage.getItem('access_token');
      if (!token) {
        this.loading = false;
        console.error("Token manquant");
        return;
      }
      try {
        const response = await axios.get('/organisateur/events', {
          headers: { Accept: 'application/json', Authorization: `Bearer ${token}` }
        });
        this.data = Array.isArray(response.data.data) ? response.data.data : [];
      } catch (error) {
        console.error('Erreur de récupération des événements :', error);
      } finally {
        this.loading = false;
      }
    },
    async deleteEvent() {
      const token = localStorage.getItem('access_token');
      if (!token) return;
      this.loadingDeleteConfirm = true;
      try {
        await axios.delete(`/organisateur/events/${this.eventIdToDelete}`, {
          headers: { Accept: 'application/json', Authorization: `Bearer ${token}` },
        });
        await this.fetchEvents();
        this.showDeleteConfirmModal = false;
        this.deleteSuccessModal = true;
        setTimeout(() => this.deleteSuccessModal = false, 3000);
      } catch (error) {
        console.error(error);
        this.showDeleteConfirmModal = false;
        this.deleteErrorModal = true;
        setTimeout(() => this.deleteErrorModal = false, 3000);
      } finally {
        this.loadingDeleteConfirm = false;
      }
    },
    ouvrirModal(eventId) {
      this.eventId = eventId;
      this.nombre = 1;
      this.showModal = true;
    },
    fermerModal() {
      this.showModal = false;
    },
    async generateScanneur() {
      const token = localStorage.getItem('access_token');
      if (!token) return;
      this.loadingGenerateConfirm = true;
      try {
        await axios.post(`/organisateur/scanneurs/${this.eventId}`, { nombre: this.nombre }, {
          headers: { 'Content-Type': 'application/json', Accept: 'application/json', Authorization: `Bearer ${token}` },
        });
        this.fermerModal();
        this.successModal = true;
        setTimeout(() => this.successModal = false, 3000);
      } catch (error) {
        console.error('Erreur :', error);
        this.fermerModal();
        this.errorModal = true;
        setTimeout(() => this.errorModal = false, 3000);
      } finally {
        this.loadingGenerateConfirm = false;
      }
    },
  },
  async mounted() {
    await this.fetchEvents();
  }
};
</script>

<style scoped>
.line-clamp-3 {
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
}
</style>
