<template>
  <div>
    <NavbarComp />
    <DefaultLayoutOrganisateur>
      <p v-if="event" class="text-[#282831] mb-10">
          Vous trouverez ici toutes les détails concernant votre évènement: <strong>{{ event.titre }}</strong>
        </p>
<div class="grid  grid-cols-2 gap-20">
      <!-- Détails de l'événement -->
      <div class="mb-6">
        <div class="flex justify-between items-center mb-2">
          <h2 class="text-[#2F32A6] text-2xl mb-3 font-bold">Détails de l'évènement</h2>
          <button 
            @click="fetchEvent" 
            class="bg-pink-500 text-white px-3 py-1 rounded hover:bg-green-600"
          >Rafraîchir détails</button>
        </div>
        
        <div v-if="event" class="items-center grid grid-cols-1 md:gap-6 mb-6">
          <img :src="event.affiche_url" alt="" class="lg:w-346 w-90 rounded-xl lg:h-full h-48 md:w-auto">
        </div>
        <div v-if="event" class="md:w-full bg-white rounded-3xl shadow-lg md:p-6">
          <h2 class="text-3xl text-center mb-4 font-bold text-gray-800">{{ event.titre }}</h2>
          <ul class="text-lg text-gray-700 space-y-2">
            <li class="flex gap-2"><strong>Date:</strong> {{ formatDate(event.date_debut) }} au {{ formatDate(event.date_fin) }}</li>
            <li class="flex gap-2"><strong>Lieu :</strong> {{ event.lieu }}</li>
          </ul>
          <h3 class="mt-4"><strong>Description: </strong><p>{{ event.description }}</p></h3>
          <p class="mt-2"><strong>Statut :</strong> {{ event.statut }}</p>
        </div>
      </div>

      <!-- Tickets -->
      <div class="mb-10 ">
        <div class="flex justify-between items-center mb-2">
          <h3 class="text-2xl font-bold text-gray-800">Tickets disponibles :</h3>
          <button 
            @click="fetchTickets" 
            class="bg-pink-500 text-white px-3 py-1 rounded hover:bg-yellow-600"
          >Rafraîchir les tickets</button>
        </div>
        <div v-if="tickets.length > 0" class="grid grid-cols-1 md:grid-cols-1 gap-6">
          <div v-for="(ticket, index) in tickets" :key="index" class="relative bg-white shadow-lg rounded-2xl overflow-hidden w-full lg:h-42 h-40">
            <div class="absolute px-1 rounded-2xl top-0 left-0 h-full lg:w-51 w-25 bg-[rgba(47,50,166,1)] flex items-center justify-center">
              <span class="text-white text-sm font-semibold">{{ ticket.date_limite_vente }}</span>
            </div>
            <div class="lg:ml-51 ml-25 p-4 flex flex-col w-full h-full">
              <div class="flex gap-2 mb-1"><img src="../assets/icones/ticket.png" alt=""><p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.type }}</p></div>
              <div class="flex gap-2 mb-1"><img src="../assets/icones/dollar.png" alt=""><p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.prix }} XOF</p></div>
              <div class="flex gap-2 mb-1"><img src="../assets/icones/calendar.png" alt=""><p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.quantité_disponible }}</p></div>
            </div>
            <img :src="ticket.image" alt="Ticket Image" class="w-full h-40 object-cover">
          </div>
        </div>
        <p v-else class="text-center text-gray-500">Aucun ticket disponible pour cet événement.</p>
      </div>
</div>
      <!-- Scanneurs -->
      <div class="mb-10">
        <div class="flex justify-between items-center mb-2">
          <h2 class="text-2xl font-bold text-[#2F32A6]">Liste des scanneurs</h2>
          <button 
            @click="fetchScanneurs" 
            class="bg-pink-500 text-white px-3 py-1 rounded hover:bg-purple-600"
          >Rafraîchir les scanneurs</button>
        </div>
        <table class="min-w-full bg-white rounded-xl overflow-hidden shadow-md">
          <thead class="bg-gray-200 text-gray-700">
            <tr>
              <th class="text-left py-3 px-4">Nom</th>
              <th class="text-left py-3 px-4">Email</th>
              <th class="text-left py-3 px-4">Téléphone</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(scanneur, index) in scanneurs" :key="index" class="border-t hover:bg-gray-50">
              <td class="py-3 px-4">{{ scanneur.nom }}</td>
              <td class="py-3 px-4">{{ scanneur.email }}</td>
              <td class="py-3 px-4">{{ scanneur.telephone }}</td>
            </tr>
            <tr v-if="scanneurs.length === 0">
              <td colspan="3" class="text-center py-6 text-gray-500">Aucun scanneur affecté à cet événement.</td>
            </tr>
          </tbody>
        </table>
      </div>

    </DefaultLayoutOrganisateur>
  </div>
</template>

<script>
import axios from 'axios';
import DefaultLayoutOrganisateur from './DefaultLayoutOrganisateur.vue';

export default {
  name: 'EventShow',
  components: { DefaultLayoutOrganisateur },
  data() {
    return {
      event: null,
      tickets: [],
      scanneurs: [],
    };
  },
  methods: {
    formatDate(dateStr) {
      return new Date(dateStr).toLocaleDateString('fr-FR', { year: 'numeric', month: 'long', day: 'numeric' });
    },

    async fetchEvent() {
      try {
        const token = localStorage.getItem('access_token');
        const eventId = parseInt(this.$route.params.id, 10);
        if (isNaN(eventId)) return;
        const response = await axios.get(`/events/${eventId}`, { headers: { Authorization: `Bearer ${token}` } });
        this.event = response.data.data;
        console.log("Event:", this.event);
      } catch (error) {
        console.error("Erreur fetchEvent:", error);
      }
    },

    async fetchTickets() {
      try {
        const token = localStorage.getItem('access_token');
        const eventId = parseInt(this.$route.params.id, 10);
        if (isNaN(eventId)) return;
        const response = await axios.get(`/events/${eventId}/ticket`, { headers: { Authorization: `Bearer ${token}` } });
        this.tickets = response.data.tickets || [];
        console.log("Tickets:", this.tickets);
      } catch (error) {
        console.error("Erreur fetchTickets:", error);
      }
    },

    async fetchScanneurs() {
      try {
        const token = localStorage.getItem('access_token');
        const eventId = parseInt(this.$route.params.id, 10);
        if (isNaN(eventId)) return;
        const response = await axios.get(`/organisateur/scanneurs/${eventId}`, { headers: { Authorization: `Bearer ${token}` } });
        this.scanneurs = Array.isArray(response.data.scanneurs) ? response.data.scanneurs : [];
        console.log("Scanneurs:", this.scanneurs);
      } catch (error) {
        console.error("Erreur fetchScanneurs:", error);
      }
    }
  },

  async mounted() {
    // Chargement initial
    await Promise.all([this.fetchEvent(), this.fetchTickets(), this.fetchScanneurs()]);
  }
};
</script>
