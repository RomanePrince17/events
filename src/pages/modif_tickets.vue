<template>
  <DefaultLayoutOrganisateur>
    <div class="max-w-2xl mx-auto p-4">
      <h1 class="text-2xl font-bold mb-6 text-center">Modifier le ticket</h1>

      <form @submit.prevent="submitForm">
        <div class="grid gap-6 mb-6 md:grid-cols-2">

          <!-- Type -->
          <div>
            <label class="block mb-2 text-sm font-medium text-gray-700">Type</label>
            <select v-model="form.type" class="w-full px-4 py-2 border rounded-lg">
              <option disabled value="">Sélectionnez un type</option>
              <option value="standard">Standard</option>
              <option value="vip1">VIP 1</option>
              <option value="vip2">VIP 2</option>
            </select>
          </div>

          <!-- Prix -->
          <div>
            <label class="block mb-2 text-sm font-medium text-gray-700">Prix</label>
            <input v-model.number="form.prix" type="number" step="0.01"  class="w-full px-4 py-2 border rounded-lg" />
          </div>

          <!-- Image -->
          <div>
            <label class="block mb-2 text-sm font-medium text-gray-700">Image</label>
            <input type="file" ref="image" class="w-full px-4 py-2 border rounded-lg" />
            <div v-if="form.image_url" class="mt-2">
              <p>Image actuelle :</p>
              <img :src="form.image_url" alt="Ticket" class="w-48 h-auto rounded" />
            </div>
          </div>

          <!-- Quantité -->
          <div>
            <label class="block mb-2 text-sm font-medium text-gray-700">Quantité disponible</label>
            <input v-model.number="form.quantite_disponible" type="number" class="w-full px-4 py-2 border rounded-lg" />
          </div>

          <!-- Date limite -->
          <div>
            <label class="block mb-2 text-sm font-medium text-gray-700">Date limite de vente</label>
            <input v-model="form.date_limite_vente" type="date" class="w-full px-4 py-2 border rounded-lg" />
          </div>

          <!-- Sélection événement avec bouton Rafraîchir -->
          <div>
            <label class="block mb-2 text-sm font-medium text-gray-700">Évènement</label>
            <div class="flex gap-2">
              <select v-model="form.eventId" class="flex-1 px-4 py-2 border rounded-lg">
                <option disabled value="">Sélectionnez un évènement</option>
                <option v-for="event in events" :key="event.id" :value="event.id">
                  {{ event.titre }}
                </option>
              </select>

              <button type="button" @click="fetchEvents" 
                      class="bg-blue-500 text-white px-3 py-2 rounded flex items-center justify-center">
                <svg v-if="loadingEvents" class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4l3-3-3-3v4a8 8 0 100 16v-4l-3 3 3 3v-4a8 8 0 01-8-8z"></path>
                </svg>
                <span v-else>🔄</span>
              </button>
            </div>
          </div>

        </div>

        <button type="submit" class="text-white bg-pink-600 hover:bg-pink-700 font-medium rounded-lg px-5 py-2.5 flex items-center justify-center gap-2">
          <svg v-if="saving" class="animate-spin h-5 w-5 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
            <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
            <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v4l3-3-3-3v4a8 8 0 100 16v-4l-3 3 3 3v-4a8 8 0 01-8-8z"></path>
          </svg>
          <span v-else>Enregistrer</span>
        </button>
      </form>
    </div>
  </DefaultLayoutOrganisateur>
</template>

<script>
import axios from 'axios';
import DefaultLayoutOrganisateur from './DefaultLayoutOrganisateur.vue';

export default {
  name: 'EditTicket',
  components: { DefaultLayoutOrganisateur },
  data() {
    return {
      form: {
        eventId: '',
        type: '',
        prix: '',
        quantite_disponible: '',
        date_limite_vente: '',
        image_url: ''
      },
      events: [],
      loadingEvents: false,
      saving: false
    };
  },
  created() {
    this.fetchTicket();
    this.fetchEvents();
  },
  methods: {
    async fetchEvents() {
      const token = localStorage.getItem('access_token');
      if (!token) return;
      this.loadingEvents = true;
      try {
        const response = await axios.get('https://digitstage.online/api/organisateur/events', {
          headers: { Authorization: `Bearer ${token}` }
        });
        this.events = response.data.data;
      } catch (error) {
        console.error("Erreur fetchEvents :", error);
      } finally {
        this.loadingEvents = false;
      }
    },

    async fetchTicket() {
      const token = localStorage.getItem('access_token');
      const ticketId = this.$route.params.id;
      try {
        const { data } = await axios.get(`https://digitstage.online/api/organisateur/events/ticket/${ticketId}`, {
          headers: { Authorization: `Bearer ${token}` }
        });
        const ticket = data.data;
        if (ticket) {
          this.form = {
            type: ticket.type || '',
            prix: ticket.prix || '',
            quantite_disponible: ticket.quantite_disponible || '',
            date_limite_vente: ticket.date_limite_vente ? ticket.date_limite_vente.split('T')[0] : '',
            eventId: ticket.event_id || '',
            image_url: ticket.image_url || ''
          };
        }
      } catch (error) {
        console.error("Erreur fetchTicket :", error);
      }
    },

    async submitForm() {
      this.saving = true;
      const token = localStorage.getItem('access_token');
      const ticketId = this.$route.params.id;
      const formData = new FormData();

      for (let key in this.form) {
        if (key !== 'image_url') formData.append(key, this.form[key] || '');
      }
      if (this.$refs.image?.files[0]) formData.append('image', this.$refs.image.files[0]);

      try {
        await axios.post(`https://digitstage.online/api/organisateur/events/ticket/${ticketId}`, formData, {
          headers: { 'Content-Type': 'multipart/form-data', Authorization: `Bearer ${token}` }
        });
        alert('Ticket modifié avec succès !');
      } catch (error) {
        console.error("Erreur submitForm :", error);
        alert('Erreur lors de la modification du ticket.');
      } finally {
        this.saving = false;
      }
    }
  }
}
</script>

<style scoped>
.animate-spin {
  animation: spin 1s linear infinite;
}
@keyframes spin {
  to { transform: rotate(360deg); }
}
</style>
