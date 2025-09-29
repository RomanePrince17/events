<template>
  <DefaultLayoutOrganisateur>
    <p class="text-[#282831] mb-6 text-base sm:text-lg">Voici la liste de vos tickets</p>

    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between mb-4 gap-2">
      <h2 class="text-[#2F32A6] text-lg sm:text-2xl mb-2 sm:mb-0">Liste des tickets</h2>

      <div class="flex items-center gap-2">
        <router-link to='/add_tickets'>
          <button class="bg-pink-500 text-white font-bold py-2 px-4 rounded flex items-center gap-2">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 4.5v15m7.5-7.5h-15" />
            </svg>
            <span>Ajouter</span>
          </button>
        </router-link>

        <!-- Bouton Rafraîchir -->
        <button
          @click="refreshTickets"
          class="bg-blue-500 text-white font-bold py-2 px-4 rounded flex items-center gap-2"
        >
          <svg v-if="loading" class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4l3-3-3-3v4a8 8 0 100 16v-4l-3 3 3 3v-4a8 8 0 01-8-8z"></path>
          </svg>
          <span v-else>🔄 Rafraîchir</span>
        </button>
      </div>
    </div>

    <div v-if="loading" class="text-center py-10 text-[#2F32A6]">Chargement des tickets...</div>
    <div v-else-if="tickets.length === 0" class="text-center py-10 text-gray-600">Aucun ticket trouvé.</div>

    <div v-else class="overflow-x-auto rounded-lg border border-gray-200 shadow-md">
      <table class="min-w-full text-sm text-left">
        <thead class="bg-gray-100 text-gray-700 whitespace-nowrap">
          <tr>
            <th class="px-4 py-2">Image</th>
            <th class="px-4 py-2">Type</th>
            <th class="px-4 py-2">Prix</th>
            <th class="px-4 py-2">Quantité dispo</th>
            <th class="px-4 py-2">Quantité restante</th>
            <th class="px-4 py-2">Date limite</th>
            <th class="px-4 py-2">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="ticket in tickets" :key="ticket.id" class="border-t hover:bg-gray-50 transition">
            <td class="px-4 py-2">
              <img :src="ticket.image_url" alt="Ticket" class="w-16 h-12 object-cover rounded" />
            </td>
            <td class="px-4 py-2">{{ ticket.type }}</td>
            <td class="px-4 py-2">{{ ticket.prix }} €</td>
            <td class="px-4 py-2">{{ ticket.quantité_disponible }}</td>
            <td class="px-4 py-2">{{ ticket.quantite_restante }}</td>
            <td class="px-4 py-2">{{ ticket.date_limite_vente ? formatDate(ticket.date_limite_vente) : 'Aucune' }}</td>
            <td class="px-4 py-2 flex items-center space-x-2">
              <router-link :to="`/ticket_show/${ticket.id}`" title="Voir">
                <svg class="w-5 h-5 text-blue-500 hover:text-blue-700" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M2.25 12s3.75-6.75 9.75-6.75S21.75 12 21.75 12s-3.75 6.75-9.75 6.75S2.25 12 2.25 12z" />
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
                </svg>
              </router-link>
              <router-link :to="`/ticket_modif/${ticket.id}`" title="Modifier">
                <svg class="w-5 h-5 text-green-600 hover:text-green-800" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M16.862 4.487a2.1 2.1 0 113.001 2.94L7.5 19.793l-4.5 1.5 1.5-4.5 12.362-12.306z" />
                </svg>
              </router-link>
              <button @click="confirmDelete(ticket.id)" title="Supprimer" class="relative">
                <svg v-if="deletingId === ticket.id" class="animate-spin w-5 h-5 text-red-500" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4l3-3-3-3v4a8 8 0 100 16v-4l-3 3 3 3v-4a8 8 0 01-8-8z"></path>
                </svg>
                <svg v-else class="w-5 h-5 text-red-500 hover:text-red-700" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                </svg>
              </button>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </DefaultLayoutOrganisateur>
</template>

<script>
import axios from 'axios';
import DefaultLayoutOrganisateur from './DefaultLayoutOrganisateur.vue';

export default {
  name: 'TicketsList',
  components: { DefaultLayoutOrganisateur },
  data() {
    return {
      tickets: [],
      loading: false,
      deletingId: null, // ID du ticket en cours de suppression
    };
  },
  methods: {
    async fetchTickets() {
      const token = localStorage.getItem('access_token');
      if (!token) return;

      this.loading = true;
      try {
        const response = await axios.get('/organisateur/ticket', {
          headers: { Accept: 'application/json', Authorization: `Bearer ${token}` },
        });
        this.tickets = response.data.tickets;
      } catch (error) {
        console.error('Erreur lors de la récupération des tickets :', error);
      } finally {
        this.loading = false;
      }
    },

    refreshTickets() {
      this.fetchTickets();
    },

    formatDate(dateStr) {
      return new Date(dateStr).toLocaleDateString('fr-FR', {
        year: 'numeric', month: 'long', day: 'numeric'
      });
    },

    async confirmDelete(ticketId) {
      const confirmed = confirm("Êtes-vous sûr de vouloir supprimer ce ticket ?");
      if (!confirmed) return;

      const token = localStorage.getItem('access_token');
      this.deletingId = ticketId;
      try {
        await axios.delete(`/organisateur/ticket/${ticketId}`, {
          headers: { Authorization: `Bearer ${token}` }
        });
        // Retirer le ticket de la liste
        this.tickets = this.tickets.filter(ticket => ticket.id !== ticketId);
        alert("Ticket supprimé avec succès !");
      } catch (error) {
        console.error("Erreur lors de la suppression :", error);
        alert("Impossible de supprimer ce ticket.");
      } finally {
        this.deletingId = null;
      }
    }
  },
  mounted() {
    this.fetchTickets();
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
</style>
