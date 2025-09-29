<template>
  <DefaultLayout>
    <h2 v-if="utilisateur" class="text-[#282831] mb-2 text-xl sm:text-2xl">
      Salut ! {{ utilisateur }},
    </h2>
    <p class="text-[#282831] mb-6 text-base sm:text-lg">
      Ici vous pouvez voir tous vos billets
    </p>

    <div class="w-full max-w-5xl mx-auto px-4">
      <h3 class="text-2xl text-center font-bold mb-8 text-gray-800">🎟 Tickets achetés</h3>

      <!-- Bouton de rafraîchissement -->
      <div class="text-right mb-4">
        <button
          @click="fetchTicketsAchetes"
          class="bg-blue-600 text-white px-4 py-1 rounded hover:bg-blue-700 transition"
        >
          🔄 Rafraîchir
        </button>
      </div>

      <!-- Affichage des tickets -->
      <div v-if="ticketsAchetes.length > 0" class="space-y-6">
        <div
          v-for="ticketData in ticketsAchetes"
          :key="ticketData.id"
          class="flex flex-col md:flex-row items-center bg-white rounded-xl shadow-md overflow-hidden p-4"
        >
          <!-- 📸 Image -->
          <div class="w-full md:w-1/4 h-40 flex items-center justify-center">
            <img
              :src="ticketData.event.affiche"
              :alt="ticketData.event.titre"
              class="w-full h-full object-cover rounded-lg"
            />
          </div>

          <!-- 📄 Détails -->
          <div class="w-full md:w-2/4 px-4 mt-4 md:mt-0">
            <h2 class="text-lg font-semibold mb-2">{{ ticketData.event.titre }}</h2>
            <p class="text-sm text-gray-600 mb-1">🎫 Type : {{ ticketData.type_ticket }}</p>
            <p class="text-sm text-gray-600 mb-1">💰 Montant : {{ ticketData.montant }} XOF</p>
            <p class="text-sm text-gray-600 mb-1">📍 Lieu : {{ ticketData.event.lieu }}</p>
            <p class="text-sm text-gray-600 mb-1">
              📅 Du {{ formatDate(ticketData.event.date_debut) }} au {{ formatDate(ticketData.event.date_fin) }}
            </p>
            <p class="text-sm text-gray-600 mb-1">📄 Référence : {{ ticketData.reference }}</p>
            <p
              class="text-sm font-semibold"
              :class="ticketData.status === 'paye' ? 'text-green-600' : 'text-red-600'"
            >
              ✅ Statut : {{ ticketData.status }}
            </p>
          </div>

          <!-- 🔳 QR code -->
          <div class="w-full md:w-1/4 mt-4 md:mt-0 flex justify-center items-center">
            <img
              :src="`https://api.qrserver.com/v1/create-qr-code/?data=${ticketData.qr_code}&size=100x100`"
              alt="QR Code"
              class="w-24 h-24"
            />
          </div>
        </div>
      </div>

      <!-- Aucun ticket -->
      <div v-else class="text-center text-gray-500">
        Aucun ticket acheté pour le moment.
      </div>
    </div>
  </DefaultLayout>
</template>

<script>
import axios from 'axios'
import DefaultLayout from '../pages/DefaultLayout.vue'

export default {
  name: 'MyTickets',
  components: {
    DefaultLayout
  },
  data() {
    return {
      ticketsAchetes: [],
      billets: null,
      loading: true,
      utilisateur: null
    }
  },
  methods: {
    async fetchTicketsAchetes() {
      try {
        const response = await axios.get('https://digitstage.online/api/billet/userIndex', {
          params: { page: 1 },
          headers: {
            Accept: 'application/json',
            Authorization: `Bearer ${localStorage.getItem('access_token')}`
          }
        })
        this.ticketsAchetes = response.data?.passee?.data || []
      } catch (error) {
        if (error.response) {
          console.error('Erreur API :', error.response.data)
        } else if (error.request) {
          console.error('Pas de réponse du serveur :', error.request)
        } else {
          console.error('Erreur inconnue :', error.message)
        }
      }
    },

    async fetchBillets() {
      try {
        const { data } = await axios.get('/billet/userIndex', {
          headers: {
            Accept: 'application/json',
            Authorization: `Bearer ${localStorage.getItem('access_token')}`
          }
        })
        this.billets = data?.a_venir?.data || []
        console.log(this.billets)
      } catch (error) {
        console.error('Erreur fetchBillets:', error)
      }
    },

    async fetchUserConnecte() {
      try {
        const { data } = await axios.get('/auth/me', {
          headers: {
            Accept: 'application/json',
            Authorization: `Bearer ${localStorage.getItem('access_token')}`
          }
        })
        this.utilisateur = data?.user?.nom || 'Utilisateur'
      } catch (error) {
        console.error('Erreur fetchUserConnecte:', error)
      }
    },

    formatDate(dateStr) {
      const options = { year: 'numeric', month: 'long', day: 'numeric' }
      return new Date(dateStr).toLocaleDateString('fr-FR', options)
    }
  },
  mounted() {
    this.fetchBillets()
    this.fetchUserConnecte()
    this.fetchTicketsAchetes()
  }
}
</script>
