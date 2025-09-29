<template>
  <div>
   <NavbarComp />
        <div class="content mt-8 mb-4">
      <!-- Skeleton + image de l'événement -->
      <div v-if="event" class="flex justify-center px-5 lg:mb-12 mt-25 mb-10">
        <div class="relative w-90 lg:w-346 h-40 lg:h-90">
          <div v-if="!imageLoaded" class="animate-pulse bg-gray-300 w-full h-full rounded-xl"></div>
          <img 
            :src="event.affiche_url || '/default-image.png'" 
            @load="imageLoaded = true"
            v-show="imageLoaded"
            class="w-full h-full object-cover rounded-xl"
          />
        </div>
      </div>

      <div class="flex mt-30 gap-10 flex-col md:flex-row w-full group relative overflow-hidden px-4 md:pt-8 md:px-20 md:mb-20">
        
        <!-- Colonne des détails -->
        <div class="md:w-1/2 w-full bg-white rounded-3xl shadow-lg p-6">
          <div v-if="event">
            <h2 class="text-3xl md:mb-28 text-center mb-8 font-bold text-gray-800">{{ event.titre }}</h2>
            <ul class="text-lg text-gray-700 space-y-2">
              <li class="mb-4 md:mb-20 flex gap-2"><strong>Date :</strong> {{ formatDate(event.date_debut) }} au {{ formatDate(event.date_fin) }}</li>
              <li class="mb-4 md:mb-20 flex gap-2"><strong>Lieu :</strong> {{ event.lieu }}</li>
            </ul>
            <p class="mb-6 text-gray-600"><strong>Description :</strong> {{ event.description }}</p>
          </div>
        </div>

        <!-- Colonne des tickets -->
        <div class="md:w-1/2 w-full grid grid-cols-1 gap-6">
          <h3 class="text-2xl text-center font-bold mb-4 text-gray-800">Tickets disponibles :</h3>

          <div v-if="tickets.length > 0" class="grid grid-cols-1 gap-6">
            <div 
              v-for="(ticket, index) in tickets.slice(0, 3)" 
              :key="index" 
              class="relative bg-white shadow-lg rounded-2xl overflow-hidden w-full lg:h-42 h-40"
            >
              <div class="absolute rounded-2xl top-0 left-0 h-full lg:w-51 w-25 bg-[rgba(47,50,166,1)] flex items-center justify-center">
                <img v-if="ticket && ticket.image_url" :src="ticket.image_url" alt="Image du ticket" class="w-full h-auto rounded-lg" />
              </div>
              <div class="lg:ml-51 ml-25 p-4 flex flex-col justify-between h-full">
                <div>
                  <div v-if="ticket" class="flex gap-2 mb-1">
                    <img src="../assets/icones/ticket.png" alt="">
                    <p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.type }}</p>
                  </div>
                  <div v-if="ticket" class="flex gap-2 mb-1">
                    <img src="../assets/icones/dollar.png" alt="">
                    <p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.prix }} XOF</p>
                  </div>
                  <div v-if="ticket" class="flex gap-2 mb-1">
                    <img src="../assets/icones/calendar.png" alt="">
                    <p class="lg:text-lg text-[12px] text-gray-600">{{ ticket.quantite_disponible }}</p>
                  </div>
                  <div class="text-right">
                    <button 
                      @click="payerTicket(ticket)" 
                      class="bg-pink-500 text-white text-sm px-4 py-1 rounded-2xl hover:bg-pink-600 transition"
                    >
                      Payer
                    </button>
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div v-else>
            <p class="text-center text-gray-500">Aucun ticket disponible pour cet événement.</p>
          </div>
        </div>
      </div>

      <!-- Carte Google Maps dynamique -->
      <div v-if="event" class="mt-6 w-full h-72 lg:h-96 rounded-2xl overflow-hidden">
        <iframe
          :src="`https://maps.google.com/maps?q=${event.latitude},${event.longitude}&hl=fr&z=15&output=embed`"
          class="w-full px-15 h-full"
          style="border:0;"
          allowfullscreen
          loading="lazy"
        ></iframe>
      </div>

      <!-- Commentaires -->
      <div class="space-y-6 ml-4 lg:w-342 w-85 lg:ml-16 mt-10">
        <h2 class="text-xl font-bold">Commentaires</h2>
        <div v-for="(comment, i) in comments" :key="i" class="bg-white rounded-2xl shadow p-4 flex flex-col gap-2">
          <div class="flex gap-3 items-center">
            <img v-if="comment.utilisateur" :src="comment.utilisateur.avatar" alt="avatar" class="w-10 h-10 rounded-full object-cover" />
            <div v-if="comment.utilisateur">{{ comment.utilisateur.nom }}</div>
            <div v-if="comment.utilisateur">{{ comment.utilisateur.note }}</div>
          </div>
          <p class="text-gray-700 text-sm">{{ comment.contenu }}</p>
        </div>
        <div v-if="comments.length===0">Aucun commentaire pour le moment! Soyez la première personne à commenter!</div>

        <!-- Formulaire ajout commentaire -->
        <h2 class="text-xl mb-4">Ajouter un commentaire</h2>
        <form @submit.prevent="submitComment" :aria-busy="loading" class="space-y-4">
          <div>
            <label for="contenu" class="block text-sm text-gray-700 mb-1">Commentaire</label>
            <textarea
              id="contenu"
              v-model="contenu"
              required
              class="md:w-100 w-70 rounded-lg border border-gray-300 p-3 focus:outline-none focus:ring-2 focus:ring-pink-500"
              rows="4"
            ></textarea>
            <div>
              <button @click="noteModalOpen = true" class="bg-yellow-400 text-white px-4 py-2 rounded-xl hover:bg-yellow-500 transition">
                Noter l'événement
              </button>
            </div>
          </div>
          <div>
            <button
              type="submit"
              :disabled="loading"
              class="bg-pink-500 text-white px-4 py-2 rounded-lg hover:bg-pink-600 disabled:opacity-50 flex items-center justify-center gap-2"
            >
              <span v-if="loading">
                <svg class="animate-spin h-5 w-5 text-white" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8z"></path>
                </svg>
              </span>
              {{ loading ? 'Envoi en cours...' : 'Envoyer' }}
            </button>
            <p v-if="succes" class="text-green-500 mt-5 text-sm">{{ success }}</p>
            <p v-if="error" class="text-red-500 text-sm">{{ error }}</p>
          </div>
        </form>
      </div>
    </div>
    <!-- Suggestions d'événements -->
    <!-- Concert Cards - suggestions-->
<section class="px-15 py-10">
  <div class="flex justify-between items-center mb-6">
    <h2 class="lg:text-2xl text-xl font-semibold">Suggestions pour vous</h2>
  </div>
  <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
    <div v-for="(concert, index) in popularConcerts" :key="index" class="shadow-lg rounded-2xl overflow-hidden">
      <router-link to="/ticket">
        <img :src="concert.image" alt="" class="w-full aspect-square object-cover rounded-t-2xl"/>
        <div class="text-center m-5">
          <strong>{{ concert.artist }}</strong>
          <p>{{ concert.city }}</p>
          <p>{{ concert.date }}</p>
        </div>
      </router-link>
    </div>
  </div>
</section>
    <!-- Modal de paiement -->
    <div v-if="ouvrirModal" class="fixed inset-0 flex items-center justify-center bg-black/30 backdrop-blur-sm z-50">
      <div class="bg-white rounded-2xl p-6 w-full max-w-md relative">
        <button @click="ouvrirModal = false" class="absolute top-2 right-2 text-gray-500 hover:text-black">✕</button>
        <h2 class="text-lg font-bold mb-4 text-center">Formulaire de paiement</h2>
        <form @submit.prevent="envoyerPaiement" class="space-y-4">
          <div>
            <label class="block text-sm text-gray-700 mb-1">Nom</label>
            <input v-model="form.nom" type="text" required class="w-full border rounded-lg p-2" />
          </div>
          <div>
            <label class="block text-sm text-gray-700 mb-1">Email</label>
            <input v-model="form.email" type="email" required class="w-full border rounded-lg p-2" />
          </div>
          <div>
            <label class="block text-sm text-gray-700 mb-1">Téléphone</label>
            <input v-model="form.telephone" type="tel" required class="w-full border rounded-lg p-2" />
          </div>
          <div class="text-right">
            <button type="submit" class="bg-pink-500 text-white px-4 py-2 rounded-lg hover:bg-pink-600 flex items-center justify-center gap-2">
              <span v-if="loading">
                <svg class="animate-spin h-5 w-5 text-white" viewBox="0 0 24 24">
                  <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
                  <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8z"></path>
                </svg>
              </span>
              {{ loading ? 'Paiement en cours...' : `Payer ${form.montant} XOF` }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- Popups succès / échec -->
    <div v-if="paiementReussi" class="fixed inset-0 flex items-center justify-center bg-black/30 backdrop-blur-sm z-50">
      <div class="bg-white p-8 rounded-lg shadow-lg max-w-sm w-full text-center">
        <h2 class="text-2xl font-bold mb-4 text-green-600">🎉 Paiement réussi !</h2>
        <p class="text-gray-700 mb-6">Merci pour votre souscription.</p>
        <button class="px-4 py-2 bg-green-600 text-white rounded hover:bg-green-700" @click="fermerPopupSucces">Fermer</button>
      </div>
    </div>

    <div v-if="paiementEchoue" class="fixed inset-0 flex items-center justify-center bg-black/30 backdrop-blur-sm z-50">
      <div class="bg-white p-8 rounded-lg shadow-lg max-w-sm w-full text-center">
        <h2 class="text-2xl font-bold mb-4 text-red-600">❌ Paiement échoué</h2>
        <p class="text-gray-700 mb-6">La transaction n’a pas été complétée ou a été refusée.</p>
        <button class="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700" @click="fermerPopupEchec">Fermer</button>
      </div>
    </div>

    <!-- Spinner global -->
    <div v-if="loading" class="fixed inset-0 bg-black/30 z-40 flex items-center justify-center backdrop-blur-sm">
      <svg class="animate-spin h-10 w-10 text-white" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24">
        <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
        <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8z"></path>
      </svg>
    </div>
<FooterComp />

  </div>
</template>
<script>
import axios from 'axios';
import NavbarComp from '../components/Navbar.vue';
import FooterComp from '../components/Footer.vue';

export default {
  name: 'EventDetails',
  components: {
    NavbarComp,
    FooterComp,
  },
  data() {
  return {
    event: null,
    utilisateur: [],
    contenu: [],
    noteModalOpen: false,
    noteSelectionnee: 0,
    hoverNote: 0,
   imageLoaded: false, // ✅ suivi de l'état de l'image

    ouvrirModal: false,
    paiementEchoue: false,
    paiementReussi: false,
    note: 1,
    tickets: [],
    ticketSelectionne: null,
    ticketId: null,
    ticketType: '',
    error: '',
    form: {
      nom: '',
      email: '',
      telephone: null,
      montant: 2000,
    },
    loading: false,
    modalCommentSuccess: false,
    modalCommentFail: false,
    newComment: '',
    comments: [],
    popularConcerts: [
      { image: '../assets/images/first_img.png', artist: 'Sila Gencoglu', city: 'Boston', date: 'Dec 18, 22:00' },
      { image: '../assets/images/two_img.png', artist: 'Justin Bieber', city: 'San Francisco', date: 'Dec 16, 20:00' },
      { image: '../assets/images/three_img.png', artist: 'Celine Dion', city: 'New York City', date: 'Dec 13, 21:00' },
      { image: '../assets/images/four_img.png', artist: 'Taylor Swift', city: 'San Diego', date: 'Dec 14, 21:00' },
    ],
  };
},
  
  methods: {
    async fetchUser(){
    const options = {
      method: 'GET',
      url: '/auth/me',
      headers: {
        Accept: 'application/json',
        Authorization: `Bearer ${localStorage.getItem('access_token')}`
      }
    };

    try {
      const { data } = await axios.request(options);
      console.log(data);
      this.utilisateur = data.user
    } catch (error) {
      console.error(error);
    }
    },
      async fetchEvents(){
        const token = localStorage.getItem('access_token');
        console.log("Token envoyé :", token);
        let eventId = this.$route.params.id;
        // Convertir l'ID en entier pour éviter l'erreur SQL
        eventId = parseInt(eventId, 10);
        if (isNaN(eventId)) {
          console.error("ID de l'événement invalide :", eventId);
          return;
        }
        const options = {
          method: 'GET', 
          url: `/events/${eventId} \
    `,
          headers: {
            Accept: 'application/json',
            Authorization: `Bearer ${token}`
          }
        };
        try {
          const response = await axios.request(options);
          this.event = response.data.data;
        } catch (error) {
          console.error("Erreur lors de la récupération de l'événement :", error);
        }

      },
        
        async recup(){
          const token = localStorage.getItem('access_token');
          console.log("Token envoyé :", token);
          let eventId = this.$route.params.id;

          // Convertir l'ID en entier pour éviter l'erreur SQL
          eventId = parseInt(eventId, 10);

          if (isNaN(eventId)) {
            console.error("ID de l'événement invalide :", eventId);
            return;
          }
         // Récupération des tickets
              try {
                const ticketResponse = await axios.get(`/organisateur/ticket `, {
                  headers: {
                    Accept: 'application/json',
                    Authorization: `Bearer ${token}`
                  }
                });
                this.tickets = ticketResponse.data.tickets;
              } catch (error) {
                console.error("Erreur lors de la récupération des tickets :", error);
              }
              
        },
              async fetchComments(){
                const token = localStorage.getItem('access_token');
                console.log("Token envoyé :", token);
                let eventId = this.$route.params.id;

                // Convertir l'ID en entier pour éviter l'erreur SQL
                eventId = parseInt(eventId, 10);

                if (isNaN(eventId)) {
                  console.error("ID de l'événement invalide :", eventId);
                  return;
                }
                // Récupération des commentaires
              try {
                const commentResponse  = await axios.get(`/evenements/${eventId}/commentaires \
`, {
                    headers: {
                      Accept: 'application/json',
                      Authorization: `Bearer ${token}`
                    }
                  });
                  this.comments = commentResponse.data;
                  } catch (error) {
                    console.error("Erreur lors de la récupération des commentaires :", error);
                  }
              },
              afficherPopupEchec() {
                this.paiementEchoue = true;
                setTimeout(() => {
                  this.paiementEchoue = false;
                }, 3000); // 10 secondes
              },
              fermerPopupEchec() {
                this.paiementEchoue = false;
              },
                  afficherPopupSucces() {
                this.paiementReussi = true;
                setTimeout(() => {
                  this.paiementReussi = false;
                }, 3000); // 10 secondes
              },
              fermerPopupSucces() {
                this.paiementReussi = false;
              },
                payerTicket(ticket) {
                  // Affiche le formulaire de paiement pour le ticket sélectionné
                  this.ticketId = ticket.id;
                  this.ticketType = ticket.type;
                  this.form.montant = ticket.prix; // optionnel : tu adaptes le montant automatiquement
                  this.ouvrirModal = true;
                },

                 envoyerPaiement() {
                  // Exemple de génération de données personnalisées
                  // this.utilisateurid = `Bearer ${localStorage.getItem('access_token')}`; // ou localStorage.getItem('user_id'), etc.
                  // this.ticketId = this.ticketId,// ID du plan sélectionné
                  this.type = this.ticketType
                  this.reference = 'REF-' + Date.now(); // Générer une référence unique
                  console.log('Formulaire soumis :', this.form);
                if (!window.FedaPay) {
                  alert("FedaPay n'est pas chargé !");
                  return;
                }
                  window.FedaPay.init({
                          public_key: "pk_sandbox_zRwf7maxW0LdhJ_gnJ7jNVEB",
                          transaction: {
                            amount: parseInt(this.form.montant, 10),
                            currency: { iso: "XOF" },
                            description: "Achat de billet pour l'évènement "   + " type : " + this.ticketType + " par " + this.form.nom,
                            custom_metadata :{
                              type :'Billet',
                              user_id : this.utilisateur.id,
                              ticket_id: this.ticketId,
                              reference : this.reference
                            }        
                          },
                          customer: {
                            lastname: this.form.nom,
                            email: this.form.email,
                            phone_number: {
                              number: this.form.telephone,
                              country: "BJ"
                            },
                          },
                          onComplete: (response) => {
                          console.log("Réponse complète :", response);
                          const status = response?.transaction?.status;

                          if (status === "approved") {
                            this.afficherPopupSucces();
                          } else {
                            this.afficherPopupEchec(); // 👉 afficher popup échec si non approuvé
                          }

                          this.showModal = false;
                        },
                        onError: (error) => {
                          console.error("Erreur de paiement : ", error);
                          this.afficherPopupEchec(); // 👉 afficher popup échec en cas d’erreur
                        },
                        onClose: () => {
                          console.log("Paiement annulé ou fermé.");
                          this.afficherPopupEchec(); // 👉 considérer comme échec si l’utilisateur ferme
                        },
                          onError: (error) => {
                            console.error("Erreur de paiement : ", error);
                            alert("Une erreur est survenue pendant le paiement.");
                          },
                          onClose: () => {
                            console.log("Paiement annulé ou fermé.");
                          }
                        }).open(); // ✅ la bonne façon
                          // Facultatif : tu peux masquer le modal après ouverture si tu veux
                          // this.showModal = false;
                  
                },
                // fermerModalEtNotifier() {
                //   this.ouvrirModal = false;
                //   this.ticketId = null;
                //   this.form = {
                //     nom: this.nom,
                //     prenom: this.prenom,
                //     telephone: this.telephone
                //   };
                // },
                async getPositionEtEnvoyer() {
                    if (navigator.geolocation) {
                      navigator.geolocation.getCurrentPosition(async (position) => {
                        const latitude = position.coords.latitude;
                        const longitude = position.coords.longitude;

                        console.log("Position détectée :", latitude, longitude);

                        // Envoi au backend
                        const token = localStorage.getItem('access_token');

                        try {
                          const response = await axios.post(
                            '/evenements/proches',
                            { latitude, longitude },
                            {
                              headers: {
                                Accept: 'application/json',
                                Authorization: `Bearer ${token}`,
                              },
                            }
                          );

                          this.popularConcerts = response.data.evenements; // si ton backend renvoie ça
                        } catch (error) {
                          console.error("Erreur lors de l’envoi des coordonnées :", error);
                        }
                      },
                      (error) => {
                        console.error("Erreur de géolocalisation :", error.message);
                      });
                    } else {
                      console.error("La géolocalisation n’est pas supportée par ce navigateur.");
                    }
                  },
                 async submitComment() {
  this.loading = true;
  this.error = '';
  this.succes = '';
  this.modalCommentSuccess = false;
  this.modalCommentFail = false;

  let eventId = parseInt(this.$route.params.id, 10);
  const token = localStorage.getItem('access_token');

  try {
    const payload = { contenu: this.contenu };
    if (this.noteSelectionnee > 0) payload.note = this.noteSelectionnee;

    const response = await axios.post(
      `/evenements/${eventId}/commentaires`,
      payload,
      {
        headers: {
          'Content-Type': 'application/json',
          Accept: 'application/json',
          Authorization: `Bearer ${token}`,
        },
      }
    );

    this.comments.unshift(response.data);
    this.contenu = '';
    this.noteSelectionnee = 0;
    this.noteModalOpen = false;
    this.modalCommentSuccess = true;

  } catch (e) {
    console.error(e);
    this.modalCommentFail = true;
  } finally {
    this.loading = false;
  }
},

              // async MessagebilletAcheté(){
              //         const options = {
              //           method: 'GET',
              //           url: '/billet/webhook',
              //           headers: {
              //             Accept: 'application/json',
              //             Authorization: `Bearer ${token} `  
              //           }
              //         };

              //         try {
              //           const { data } = await axios.request(options);
              //           console.log(data);
              //           const message = data.message
              //           const billet = data.billet
              //           const qr_code = data.qr_code
              //           if (data) {
              //             console.log(data.message);
              //             console.log(data.billet);
              //             console.log(data.qr_code);
                          
              //           } else {
              //             alert("Une erreur est survenue. L'URL de paiement est introuvable.")
              //           }
              //         } catch (error) {
              //           console.error(error);
              //         }               

              // },
              
                      

              formatDate(dateStr) {
                const options = { year: 'numeric', month: 'long', day: 'numeric' };
                    return new Date(dateStr).toLocaleDateString('fr-FR', options);
               },
                          
              },
               async mounted() {
  this.fetchEvents();
  this.recup();
  this.fetchComments();
  this.fetchUser();
  this.getPositionEtEnvoyer();

  this.refreshInterval = setInterval(() => {
    this.fetchEvents();
    this.recup();
    this.fetchComments();
  }, 1000); // 30 secondes
},
beforeUnmount() {
  clearInterval(this.refreshInterval);
},

};
</script>
