<template>
  <div class="flex flex-col h-full">
    <!-- Navbar fixée en haut -->
    <NavbarSearch class="bg-white h-20 fixed top-0 left-0 right-0 z-50" />

    <div class="bg-[rgba(240,240,242,1)] mt-5">
      <!-- Sidebar -->
      <aside class="w-1/6 ml-4 pl-7 hidden md:block fixed mb-100">
        <ul class="bg-white min-h-149 mt-24 pl-7 rounded-3xl mb-12 -mt-6 pt-4">
          <!-- Bloc Avatar + Nom -->
          <li class="mb-8 text-[#3D3D49]">
            <router-link to="" class="flex flex-col items-center hover:no-underline">
              <div class="relative w-24 h-24">
                <!-- Spinner si avatar en chargement -->
                <div
                  v-if="isLoadingAvatar"
                  class="absolute top-0 right-0 z-10 bg-white rounded-full p-1 shadow"
                >
                  <svg
                    class="animate-spin h-5 w-5 text-pink-600"
                    xmlns="http://www.w3.org/2000/svg"
                    fill="none"
                    viewBox="0 0 24 24"
                  >
                    <circle
                      class="opacity-25"
                      cx="12"
                      cy="12"
                      r="10"
                      stroke="currentColor"
                      stroke-width="4"
                    ></circle>
                    <path
                      class="opacity-75"
                      fill="currentColor"
                      d="M4 12a8 8 0 018-8v8z"
                    ></path>
                  </svg>
                </div>

                <!-- Avatar dynamique -->
                <img
                  v-if="utilisateur && utilisateur.avatar"
                  :src="utilisateur.avatar + '?t=' + Date.now()"
                  alt="Avatar"
                  class="w-24 h-24 rounded-full object-cover border border-gray-300"
                  @load="isLoadingAvatar = false"
                  @error="isLoadingAvatar = false"
                  :class="{ 'opacity-50': isLoadingAvatar }"
                />

                <!-- Fallback si pas d'avatar -->
                <img
                  v-else
                  src="../assets/icones/user.png"
                  alt="Avatar"
                  class="w-24 h-24 rounded-full object-cover border border-gray-300"
                />

                <!-- Point vert (statut en ligne) -->
                <span
                  v-if="utilisateur && utilisateur.est_en_ligne"
                  class="absolute bottom-1 right-1 w-4 h-4 bg-green-500 border-2 border-white rounded-full"
                ></span>
              </div>

              <!-- Nom de l'utilisateur -->
              <div v-if="utilisateur" class="mt-2 text-xl text-[#3D3D49] text-center">
                <p>{{ utilisateur.nom }}</p>
              </div>
            </router-link>
          </li>

          <!-- Liens Sidebar -->
          <li class="hover:text-pink-600 mb-5 text-[#848495]">
            <router-link
              to="/Profil"
              active-class="text-pink-600 font-semibold"
              class="flex gap-4 items-center"
            >
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"
                   stroke-width="1.5" stroke="currentColor" class="size-6">
                <path stroke-linecap="round" stroke-linejoin="round"
                      d="M15.75 6a3.75 3.75 0 1 1-7.5 0 3.75 3.75 0 0 1 7.5 0ZM4.501 
                      20.118a7.5 7.5 0 0 1 14.998 0A17.933 17.933 0 0 1 12 
                      21.75c-2.676 0-5.216-.584-7.499-1.632Z" />
              </svg>
              <p>Mon Profil</p>
            </router-link>
          </li>

          <li class="hover:text-pink-600 mb-5 text-[#848495]">
            <router-link
              to="/MyTickets"
              active-class="text-pink-600 font-semibold"
              class="flex gap-4 items-center"
            >
              <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24"
                   stroke-width="1.5" stroke="currentColor" class="size-6">
                <path stroke-linecap="round" stroke-linejoin="round"
                      d="M16.5 6v.75m0 3v.75m0 3v.75m0 
                      3V18m-9-5.25h5.25M7.5 15h3M3.375 
                      5.25c-.621 0-1.125.504-1.125 
                      1.125v3.026a2.999 2.999 0 0 1 
                      0 5.198v3.026c0 .621.504 1.125 
                      1.125 1.125h17.25c.621 0 
                      1.125-.504 1.125-1.125v-3.026a2.999 
                      2.999 0 0 1 0-5.198V6.375c0-.621-.504-1.125-1.125-1.125H3.375Z" />
              </svg>
              <p>Mes Billets</p>
            </router-link>
          </li>

          <li class="hover:text-pink-600 mb-5  text-[#848495]">
            <router-link
              to="/Recompense"
              active-class="text-pink-600 font-semibold"
              class="flex gap-4 items-center"
            >
              <svg xmlns="http://www.w3.org/2000/svg" fill="none"
                   viewBox="0 0 24 24" stroke-width="1.5"
                   stroke="currentColor" class="size-6">
                <path stroke-linecap="round" stroke-linejoin="round"
                      d="M21 11.25v8.25a1.5 1.5 0 0 1-1.5 
                      1.5H5.25a1.5 1.5 0 0 1-1.5-1.5v-8.25M12 
                      4.5v16.5m-8.25-8.25h16.5" />
              </svg>
              <p >Récompenses</p>
            </router-link>
            <router-link active-class="text-pink-600 font-semibold" to="/Setting" class="flex gap-4 mt-6 mb-6 items-center"> <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6"> <path stroke-linecap="round" stroke-linejoin="round" d="M9.594 3.94c.09-.542.56-.94 1.11-.94h2.593c.55 0 1.02.398 1.11.94l.213 1.281c.063.374.313.686.645.87.074.04.147.083.22.127.325.196.72.257 1.075.124l1.217-.456a1.125 1.125 0 0 1 1.37.49l1.296 2.247a1.125 1.125 0 0 1-.26 1.431l-1.003.827c-.293.241-.438.613-.43.992a7.723 7.723 0 0 1 0 .255c-.008.378.137.75.43.991l1.004.827c.424.35.534.955.26 1.43l-1.298 2.247a1.125 1.125 0 0 1-1.369.491l-1.217-.456c-.355-.133-.75-.072-1.076.124a6.47 6.47 0 0 1-.22.128c-.331.183-.581.495-.644.869l-.213 1.281c-.09.543-.56.94-1.11.94h-2.594c-.55 0-1.019-.398-1.11-.94l-.213-1.281c-.062-.374-.312-.686-.644-.87a6.52 6.52 0 0 1-.22-.127c-.325-.196-.72-.257-1.076-.124l-1.217.456a1.125 1.125 0 0 1-1.369-.49l-1.297-2.247a1.125 1.125 0 0 1 .26-1.431l1.004-.827c.292-.24.437-.613.43-.991a6.932 6.932 0 0 1 0-.255c.007-.38-.138-.751-.43-.992l-1.004-.827a1.125 1.125 0 0 1-.26-1.43l1.297-2.247a1.125 1.125 0 0 1 1.37-.491l1.216.456c.356.133.751.072 1.076-.124.072-.044.146-.086.22-.128.332-.183.582-.495.644-.869l.214-1.28Z" /> <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 1 1-6 0 3 3 0 0 1 6 0Z" /></svg> <p>Paramètres</p> </router-link> </li> <li class="hover:text-pink-600 mb-6 text-[#848495]"> 
            <router-link active-class="text-pink-600 font-semibold" to="/AidePage" class="flex gap-4 items-center"> <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6"> <path stroke-linecap="round" stroke-linejoin="round" d="m11.25 11.25.041-.02a.75.75 0 0 1 1.063.852l-.708 2.836a.75.75 0 0 0 1.063.853l.041-.021M21 12a9 9 0 1 1-18 0 9 9 0 0 1 18 0Zm-9-3.75h.008v.008H12V8.25Z" /></svg> <p>Aide</p> </router-link> </li> 
            <li class="hover:text-pink-600 text-[#848495]">
             <router-link active-class="text-pink-600 font-semibold" to="/login" class="flex gap-4 items-center"> <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="size-6"> <path stroke-linecap="round" stroke-linejoin="round" d="M8.25 9V5.25A2.25 2.25 0 0 1 10.5 3h6a2.25 2.25 0 0 1 2.25 2.25v13.5A2.25 2.25 0 0 1 16.5 21h-6a2.25 2.25 0 0 1-2.25-2.25V15m-3 0-3-3m0 0 3-3m-3 3H15" /></svg> <p>Déconnexion</p> </router-link> </li>
        </ul>
      </aside>

      <!-- Contenu principal -->
      <main class="md:ml-[16.6667%] w-full md:w-5/6 bg-[rgba(240,240,242,1)] min-h-screen md:p-12 p-3 pt-20 md:pt-24">
        <div class="bg-white p-6 rounded-3xl shadow-md min-h-[calc(100vh-6rem)]">
          <h2 v-if="utilisateur" class="text-[#282831] mb-2 text-xl sm:text-2xl">
            Salut ! {{ utilisateur.nom }},
          </h2>
          <slot />
        </div>
      </main>
    </div>
  </div>
</template>

<script>
import NavbarSearch from '../components/Navbarsearch.vue';
export default {
  components: { NavbarSearch },
  name: 'DefaultLayout',
  data() {
    return {
      isMenuOpen: false,
       utilisateur: null,
      isLoadingAvatar: true
    };
  },
   
  
  methods: {
     toggleMenu() {
      this.isMenuOpen = !this.isMenuOpen;
    },
    async fetchProfil() {
      const token = localStorage.getItem('access_token')
      try {
        const response = await axios.get('/me', {
          headers: {
            Accept: 'application/json',
            Authorization: `Bearer ${token}`
          }
        })
        this.utilisateur = {
          ...response.data,
          est_en_ligne: true
        }
      } catch (error) {
        console.error('Erreur profil :', error)
      }
    }
    
  },


    closeMenu() {
      this.isMenuOpen = false;
    },
      mounted() {
    this.fetchProfil()
  }
};
</script>

<style scoped>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter, .fade-leave-to {
  opacity: 0;
}
</style>
