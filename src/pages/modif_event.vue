<template>
  <DefaultLayoutOrganisateur>
    <div class="max-w-3xl mx-auto p-4 relative">

      <h1 class="text-2xl font-bold mb-6 text-center">Modifier l'Evènement</h1>

      <!-- Bouton de rafraîchissement -->
      <div class="flex justify-end mb-4">
        <button @click.prevent="refreshAll"
                class="bg-gray-200 hover:bg-gray-300 text-gray-800 font-medium px-4 py-2 rounded">
          Rafraîchir les informations
        </button>
      </div>

      <!-- FORMULAIRE ÉVÉNEMENT -->
      <form @submit.prevent="submitForm">
        <div class="grid gap-6 mb-6 md:grid-cols-2">
          <div>
            <label for="titre" class="block mb-2 text-sm font-medium text-gray-700">Titre</label>
            <input v-model="form.titre" type="text" id="titre"
                   class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring focus:ring-indigo-200" />
          </div>

          <div>
            <label for="description" class="block mb-2 text-sm font-medium text-gray-700">Description</label>
            <textarea v-model="form.description" id="description"
                      class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring focus:ring-indigo-200"></textarea>
          </div>

          <div>
            <label for="date_debut" class="block mb-2 text-sm font-medium text-gray-700">Date de Début</label>
            <input v-model="form.date_debut" type="date" id="date_debut"
                   class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring focus:ring-indigo-200" />
          </div>
          <div>
            <label for="date_fin" class="block mb-2 text-sm font-medium text-gray-700">Date de Fin</label>
            <input v-model="form.date_fin" type="date" id="date_fin"
                   class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring focus:ring-indigo-200" />
          </div>

          <div>
            <label for="lieu" class="block mb-2 text-sm font-medium text-gray-700">Lieu</label>
            <input v-model="form.lieu" type="text" id="lieu"
                   class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring focus:ring-indigo-200" />
          </div>

          <div>
            <label for="statut" class="block mb-2 text-sm font-medium text-gray-700">Statut</label>
            <select v-model="form.statut"
                    class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring focus:ring-indigo-200">
              <option disabled value="">Sélectionnez un statut</option>
              <option value="brouillon">Brouillon</option>
              <option value="publié">Publié</option>
              <option value="annulé">Annulé</option>
            </select>
          </div>

          <div>
            <label class="block mb-2 text-sm font-medium text-gray-700">Image Principale</label>
            <input type="file" ref="affiche"
                   class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring focus:ring-indigo-200" />
            <div v-if="form.affiche_url" class="mt-2">
              <p>Image actuelle :</p>
              <img :src="form.affiche_url" alt="Affiche" class="w-48 h-auto rounded" />
            </div>
          </div>
        </div>

        <div class="mb-6">
          <label class="block mb-2 text-sm font-medium text-gray-700">Images Additionnelles</label>
          <input type="file" ref="photos" multiple
                 class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring focus:ring-indigo-200" />
        </div>

        <button type="submit" 
        class="bg-pink-600 hover:bg-pink-700 text-white font-medium rounded-lg px-5 py-2.5 flex items-center gap-2"
        :disabled="loading">
          <span v-if="loading" class="loader w-4 h-4 border-2 border-white rounded-full border-t-transparent"></span>
          Enregistrer
        </button>
      </form>

      <!-- SECTION TICKETS EXISTANTS -->
      <div class="mt-12 w-full grid grid-cols-1 gap-6">
        <h3 class="text-2xl text-center font-bold mb-4 text-gray-800">Tickets disponibles :</h3>

        <div v-if="tickets.length > 0" class="grid grid-cols-1 gap-6">
          <div 
            v-for="(ticket, index) in tickets" 
            :key="ticket.id" 
            class="relative bg-white shadow-lg rounded-2xl overflow-hidden w-full lg:h-42 h-40"
          >
            <div class="absolute rounded-2xl top-0 left-0 h-full lg:w-51 w-25 bg-[rgba(47,50,166,1)] flex items-center justify-center">
              <img v-if="ticket.image" :src="ticket.image" alt="Image du ticket" class="w-full h-auto rounded-lg"/>
            </div>
            <div class="lg:ml-51 ml-25 p-4 flex flex-col justify-between h-full">
              <div>
                <div class="flex gap-2 mb-1">
                  <img src="../assets/icones/ticket.png" alt="">
                  <p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.type }}</p>
                </div>
                <div class="flex gap-2 mb-1">
                  <img src="../assets/icones/dollar.png" alt="">
                  <p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.prix }} XOF</p>
                </div>
                <div class="flex gap-2 mb-1">
                  <img src="../assets/icones/calendar.png" alt="">
                  <p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.quantité_disponible }}</p>
                </div>
              </div>

              <div class="text-right flex justify-end gap-2">
                <button @click="startEditTicket(ticket)" 
                        class="bg-pink-500 text-white text-sm px-4 py-1 rounded-2xl hover:bg-pink-600 transition">
                  Modifier
                </button>
                <button @click="confirmDeleteTicket(ticket.id)" 
                        class="bg-pink-500 text-white text-sm px-2 py-1 rounded-2xl hover:bg-pink-600 transition">
                  Supprimer
                </button>
              </div>
            </div>
          </div>
        </div>
        <div v-else class="text-gray-500">Aucun ticket trouvé pour cet évènement.</div>
      </div>

      <!-- MODAL MODIFICATION TICKET -->
      <div v-if="editingTicket" class="fixed inset-0 flex items-center justify-center bg-black/30 backdrop-blur-sm z-50">
        <div class="bg-white rounded-xl p-6 w-11/12 md:w-2/3 lg:w-1/2 relative">
          <h2 class="text-xl font-bold mb-4 text-gray-800">Modifier le ticket</h2>
          <form @submit.prevent="submitEditTicket(editingTicket.id)" class="grid gap-4 md:grid-cols-2">
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Type</label>
              <input v-model="editingTicket.type" type="text" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Prix</label>
              <input v-model.number="editingTicket.prix" type="number" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Quantité</label>
              <input v-model.number="editingTicket.quantité_disponible" type="number" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Image actuelle</label>
              <img v-if="editingTicket.image_url" :src="editingTicket.image" alt="Image ticket" class="w-32 h-auto rounded mb-2" />
              <input type="file" ref="editTicketImage" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div class="md:col-span-2 flex gap-2 mt-2">
              <button type="submit" 
                      class="bg-pink-500 text-white px-5 py-2.5 rounded flex items-center justify-center gap-2"
                      :disabled="loading">
                <span v-if="loading" class="loader w-4 h-4 border-2 border-white rounded-full border-t-transparent"></span>
                Enregistrer
              </button>
              <button type="button" @click="editingTicket=null" class="border px-5 py-2.5 rounded">Annuler</button>
            </div>             
          </form>
        </div>
      </div>

      <!-- BOUTON AJOUTER TICKET -->
      <div class="mt-6">
        <button @click="addingTicket = true"
                class="bg-pink-500  text-white px-5 py-2.5 rounded">
          Ajouter un ticket
        </button>
      </div>

      <!-- MODAL AJOUT TICKET -->
      <div v-if="addingTicket" class="fixed inset-0 flex items-center justify-center bg-black/30 backdrop-blur-sm z-50">
        <div class="bg-white rounded-xl p-6 w-11/12 md:w-2/3 lg:w-1/2 relative">
          <h2 class="text-xl font-bold mb-4 text-gray-800">Ajouter un ticket</h2>
          <form @submit.prevent="addTicket" class="grid gap-4 md:grid-cols-2">
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Type</label>
              <input v-model="newTicket.type" type="text" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Prix</label>
              <input v-model.number="newTicket.prix" type="number" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Quantité</label>
              <input v-model.number="newTicket.quantite" type="number" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Date limite de vente</label>
              <input v-model="newTicket.date_limite_vente" type="date" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div>
              <label class="block mb-2 text-sm font-medium text-gray-700">Image (optionnel)</label>
              <input type="file" ref="newTicketImage" class="w-full px-4 py-2 border rounded-lg" />
            </div>
            <div class="md:col-span-2 flex gap-2 mt-2">
              <button type="submit" 
                      class="bg-pink-500 text-white px-5 py-2.5 rounded flex items-center justify-center gap-2"
                      :disabled="loading">
                <span v-if="loading" class="loader w-4 h-4 border-2 border-white rounded-full border-t-transparent"></span>
                Ajouter
              </button>
              <button type="button" @click="addingTicket=false" class="border px-5 py-2.5 rounded">Annuler</button>
            </div>            
          </form>
        </div>
      </div>

      <!-- MODAL DE CONFIRMATION SUPPRESSION -->
      <div v-if="confirmDialog.show" class="fixed inset-0 flex items-center justify-center bg-black/30 backdrop-blur-sm z-50">
        <div class="bg-white rounded-xl p-6 w-11/12 md:w-1/3 lg:w-1/4 text-center">
          <p class="mb-6 text-gray-800">{{ confirmDialog.message }}</p>
          <div class="flex justify-center gap-4">
            <button @click="confirmDialog.onConfirm"
                    class="bg-red-500 hover:bg-red-600 text-white px-4 py-2 rounded-lg">
              Supprimer
            </button>
            <button @click="confirmDialog.show = false"
                    class="border px-4 py-2 rounded-lg">
              Annuler
            </button>
          </div>
        </div>
      </div>

    </div>
  </DefaultLayoutOrganisateur>
</template>

<script>
import axios from 'axios';
import DefaultLayoutOrganisateur from './DefaultLayoutOrganisateur.vue';

export default {
  name: 'EditEvent',
  components: { DefaultLayoutOrganisateur },
  data() {
    return {
      loading: false,
      form: { titre:'', description:'', date_debut:'', date_fin:'', lieu:'', statut:'', affiche_url:'' },
      tickets: [],
      editingTicket: null,
      addingTicket: false,
      newTicket: { type:'', prix:null, quantite:null, date_limite_vente:'' },
      confirmDialog: { show: false, message: '', onConfirm: null }
    };
  },
  created() { this.refreshAll(); },
  methods: {
    async refreshAll() {
      this.loading = true;
      await this.fetchEvent();
      await this.fetchTickets();
      this.loading = false;
    },
    async fetchEvent() {
      const token = localStorage.getItem('access_token');
      const eventId = this.$route.params.id;
      try {
        const { data } = await axios.get(`https://digitstage.online/api/organisateur/events/${eventId}`, {
          headers: { Accept:'application/json', Authorization:`Bearer ${token}` }
        });
        const e = data.data;
        if(e) this.form = {...this.form, titre:e.titre||'', description:e.description||'', date_debut:e.date_debut?.split('T')[0]||'', date_fin:e.date_fin?.split('T')[0]||'', lieu:e.lieu||'', statut:e.statut||'', affiche_url:e.affiche_url||''};
      } catch(e){console.error(e);}
    },
    async fetchTickets() {
      const token = localStorage.getItem('access_token');
      const eventId = this.$route.params.id;
      try {
        const { data } = await axios.get(`https://digitstage.online/api/events/${eventId}/ticket`, {
          headers: { Accept:'application/json', Authorization:`Bearer ${token}` }
        });
        this.tickets = data.tickets || [];
      } catch(e){console.error(e);}
    },
    async submitForm() {
      this.loading = true;
      const token = localStorage.getItem('access_token');
      const eventId = this.$route.params.id;
      const formData = new FormData();
      for(let key in this.form) if(key!=='affiche_url') formData.append(key,this.form[key]);
      if(this.$refs.affiche?.files[0]) formData.append('affiche', this.$refs.affiche.files[0]);
      if(this.$refs.photos?.files) for(const f of this.$refs.photos.files) formData.append('photos[]', f);
      try {
        await axios.post(`https://digitstage.online/api/organisateur/events/${eventId}`, formData,
          { headers:{ 'Content-Type':'multipart/form-data', Authorization:`Bearer ${token}` } });
        alert("Évènement modifié avec succès !");
        await this.refreshAll();
      } catch(e){console.error(e); alert("Erreur lors de la modification.");}
      this.loading = false;
    },
    async addTicket() {
      if(!this.newTicket.type || !this.newTicket.prix || !this.newTicket.quantite || !this.newTicket.date_limite_vente){
        alert("Veuillez remplir tous les champs obligatoires !");
        return;
      }

      this.loading = true;
      const token = localStorage.getItem('access_token');
      const eventId = this.$route.params.id;
      const fd = new FormData();
      fd.append('type',this.newTicket.type);
      fd.append('prix',this.newTicket.prix);
      fd.append('quantite',this.newTicket.quantite);
      fd.append('date_limite_vente',this.newTicket.date_limite_vente);
      if(this.$refs.newTicketImage?.files[0]) fd.append('image',this.$refs.newTicketImage.files[0]);

      try{
        const resp = await axios.post(`https://digitstage.online/api/organisateur/events/${eventId}/ticket`, fd,
          { headers:{ 'Content-Type':'multipart/form-data', Authorization:`Bearer ${token}` } });
        const t = resp.data.ticket||resp.data;
        this.tickets.push({id:t.id,type:t.type,prix:t.prix,quantité_disponible:t.quantité_disponible,image:t.image||URL.createObjectURL(this.$refs.newTicketImage?.files[0])});
        this.newTicket={type:'',prix:null,quantite:null,date_limite_vente:''};
        if(this.$refs.newTicketImage) this.$refs.newTicketImage.value=null;
        this.addingTicket=false;
      } catch(e){console.error(e); alert("Impossible d'ajouter le ticket.");}
      this.loading = false;
    },
    startEditTicket(ticket){ this.editingTicket={...ticket}; },
    async submitEditTicket(ticketId){
      this.loading = true;
      const token = localStorage.getItem('access_token');
      const fd = new FormData();
      fd.append('type',this.editingTicket.type);
      fd.append('prix',this.editingTicket.prix);
      fd.append('quantite',this.editingTicket.quantité_disponible);
      if(this.$refs.editTicketImage?.files[0]) fd.append('image',this.$refs.editTicketImage.files[0]);
      try{
        await axios.post(`https://digitstage.online/api/organisateur/events/ticket/${ticketId}`, fd, {
          headers:{ 'Content-Type':'multipart/form-data', Authorization:`Bearer ${token}` }
        });
        await this.fetchTickets();
        this.editingTicket=null;
      } catch(e){console.error(e); alert("Impossible de modifier le ticket.");}
      this.loading=false;
    },
    confirmDeleteTicket(ticketId){
      this.confirmDialog.show = true;
      this.confirmDialog.message = "Voulez-vous vraiment supprimer ce ticket ?";
      this.confirmDialog.onConfirm = async () => {
        this.confirmDialog.show = false;
        this.loading = true;
        const token = localStorage.getItem('access_token');
        try{
          await axios.delete(`https://digitstage.online/api/organisateur/events/ticket/${ticketId}`, {
            headers:{ Authorization:`Bearer ${token}` }
          });
          this.tickets = this.tickets.filter(t=>t.id!==ticketId);
        } catch(e){console.error(e); alert("Impossible de supprimer ce ticket.");}
        this.loading = false;
      };
    }
  }
}
</script>

<style scoped>
.loader {
  border-top-color: transparent;
  animation: spin 1s linear infinite;
}
@keyframes spin { 100% { transform: rotate(360deg); } }
</style>
