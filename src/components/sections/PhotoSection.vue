<script setup>
import { ref, computed, onMounted } from 'vue';
import { supabase } from '../../services/supabase';

const isVisible = ref(false);
const loading = ref(true);
const photos = ref([]);
const selectedCategory = ref('all');
const bibSearch = ref('');
const lightboxIndex = ref(null);

const categories = [
  { id: 'all', label: 'Toutes les photos' },
  { id: 'course', label: 'Courses & Marches' },
  { id: 'village', label: 'Village Solidaire' },
  { id: 'podium', label: 'Podiums & Arrivées' },
  { id: 'benevoles', label: 'Bénévoles & Coulisses' }
];

const filteredPhotos = computed(() => {
  const query = bibSearch.value.trim().toLowerCase().replace(/^#/, '');

  return photos.value.filter(p => {
    const matchCategory = selectedCategory.value === 'all' || p.category === selectedCategory.value;
    if (!matchCategory) return false;

    if (query) {
      const bibs = Array.isArray(p.bib_numbers) ? p.bib_numbers : [];
      // Correspondance exacte sur un numéro de dossard (ou correspondance dans la légende)
      const matchBib = bibs.some(b => String(b).toLowerCase() === query);
      const matchCaption = (p.caption || '').toLowerCase().includes(query);
      return matchBib || matchCaption;
    }

    return true;
  });
});

const currentLightboxPhoto = computed(() => {
  if (lightboxIndex.value === null) return null;
  return filteredPhotos.value[lightboxIndex.value] || null;
});

const openLightbox = (index) => {
  lightboxIndex.value = index;
};

const closeLightbox = () => {
  lightboxIndex.value = null;
};

const prevPhoto = () => {
  if (lightboxIndex.value === null) return;
  lightboxIndex.value = (lightboxIndex.value - 1 + filteredPhotos.value.length) % filteredPhotos.value.length;
};

const nextPhoto = () => {
  if (lightboxIndex.value === null) return;
  lightboxIndex.value = (lightboxIndex.value + 1) % filteredPhotos.value.length;
};

onMounted(async () => {
  const { data: setting } = await supabase
    .from('site_settings')
    .select('value')
    .eq('key', 'show_photo_section')
    .maybeSingle();

  isVisible.value = setting?.value === 'true';

  if (isVisible.value) {
    const { data: photoData } = await supabase
      .from('event_photos')
      .select('*')
      .order('created_at', { ascending: false });

    if (photoData) photos.value = photoData;
  }

  loading.value = false;
});
</script>

<template>
  <section v-if="!loading && isVisible" id="photos" class="py-20 bg-slate-50 border-t border-slate-200/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">

      <!-- En-tête -->
      <div class="text-center max-w-2xl mx-auto mb-8">
        <span class="inline-block px-3.5 py-1 rounded-full text-xs font-extrabold uppercase tracking-wider bg-emerald-100 text-emerald-800">
          Souvenirs en images
        </span>
        <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mt-3 tracking-tight">
          La Galerie Photos
        </h2>
        <p class="text-slate-600 text-sm sm:text-base mt-2">
          Recherchez votre numéro de dossard ou parcourez les moments forts de la journée.
        </p>
      </div>

      <!-- Barre de recherche par dossard + Filtres par catégorie -->
      <div class="flex flex-col md:flex-row items-center justify-between gap-4 mb-8">
        <div class="flex items-center justify-center flex-wrap gap-2">
          <button
            v-for="cat in categories"
            :key="cat.id"
            @click="selectedCategory = cat.id"
            :class="selectedCategory === cat.id
              ? 'bg-[#1f7a4c] text-white font-bold shadow-xs'
              : 'bg-white text-slate-700 hover:bg-emerald-50 border border-slate-200 font-medium'"
            class="px-4 py-2 rounded-xl text-xs transition cursor-pointer"
          >
            {{ cat.label }}
          </button>
        </div>

        <!-- Recherche par numéro de dossard -->
        <div class="relative w-full md:w-64">
          <i class="fa-solid fa-hashtag text-slate-400 text-xs absolute left-3.5 top-1/2 -translate-y-1/2"></i>
          <input
            v-model="bibSearch"
            type="text"
            inputmode="numeric"
            placeholder="N° de dossard (ex. 142)..."
            class="w-full pl-9 pr-8 py-2 rounded-xl border border-slate-300 bg-white text-xs font-semibold text-slate-800 outline-none focus:border-[#1f7a4c] shadow-2xs"
          />
          <button
            v-if="bibSearch"
            @click="bibSearch = ''"
            class="absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-700 cursor-pointer text-xs"
            title="Effacer"
          >
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>
      </div>

      <!-- Grille de photos -->
      <div
        v-if="filteredPhotos.length > 0"
        class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 sm:gap-5"
      >
        <div
          v-for="(photo, index) in filteredPhotos"
          :key="photo.id"
          @click="openLightbox(index)"
          class="group relative aspect-square rounded-2xl overflow-hidden bg-slate-200 border border-slate-200 shadow-xs cursor-pointer"
        >
          <img
            :src="photo.image_url"
            :alt="photo.caption || 'Photo événement Pas d\'oubli'"
            loading="lazy"
            class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
          />

          <!-- Badges dossards en haut à gauche si renseignés -->
          <div
            v-if="photo.bib_numbers && photo.bib_numbers.length > 0"
            class="absolute top-2.5 left-2.5 flex flex-wrap gap-1 max-w-[85%]"
          >
            <span
              v-for="bib in photo.bib_numbers.slice(0, 4)"
              :key="bib"
              class="px-2 py-0.5 rounded-md bg-black/75 backdrop-blur-xs text-white font-mono font-bold text-[10px]"
            >
              #{{ bib }}
            </span>
            <span
              v-if="photo.bib_numbers.length > 4"
              class="px-1.5 py-0.5 rounded-md bg-black/75 text-white font-mono font-bold text-[10px]"
            >
              +{{ photo.bib_numbers.length - 4 }}
            </span>
          </div>

          <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/15 to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex flex-col justify-end p-4">
            <p v-if="photo.caption" class="text-white text-xs font-bold line-clamp-2">
              {{ photo.caption }}
            </p>
            <span class="text-emerald-300 text-[10px] font-bold uppercase mt-1 flex items-center gap-1">
              <i class="fa-solid fa-expand"></i>
              <span>Agrandir</span>
            </span>
          </div>
        </div>
      </div>

      <div v-else class="text-center py-12 bg-white rounded-3xl border border-dashed border-slate-300 text-slate-500 text-xs sm:text-sm">
        <span v-if="bibSearch">Aucune photo trouvée pour le dossard <strong>#{{ bibSearch }}</strong>.</span>
        <span v-else>Aucune photo dans cette catégorie pour le moment.</span>
      </div>

    </div>

    <!-- VISIONNEUSE PLEIN ÉCRAN (LIGHTBOX) -->
    <Teleport to="body">
      <div
        v-if="currentLightboxPhoto"
        @click.self="closeLightbox"
        class="fixed inset-0 z-[9999] bg-black/90 backdrop-blur-xs flex items-center justify-center p-4"
      >
        <button
          @click="closeLightbox"
          class="absolute top-5 right-5 w-10 h-10 rounded-full bg-white/15 hover:bg-white/25 text-white flex items-center justify-center cursor-pointer transition"
          title="Fermer"
        >
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>

        <button
          v-if="filteredPhotos.length > 1"
          @click.stop="prevPhoto"
          class="absolute left-4 sm:left-8 w-11 h-11 rounded-full bg-white/15 hover:bg-white/25 text-white flex items-center justify-center cursor-pointer transition"
          title="Photo précédente"
        >
          <i class="fa-solid fa-chevron-left"></i>
        </button>

        <div class="max-w-4xl max-h-[85vh] flex flex-col items-center">
          <img
            :src="currentLightboxPhoto.image_url"
            :alt="currentLightboxPhoto.caption || 'Photo'"
            class="max-h-[72vh] w-auto max-w-full rounded-2xl object-contain shadow-2xl"
          />

          <div
            v-if="currentLightboxPhoto.bib_numbers && currentLightboxPhoto.bib_numbers.length > 0"
            class="flex items-center justify-center flex-wrap gap-1.5 mt-3"
          >
            <span class="text-slate-400 text-xs mr-1">Dossards :</span>
            <span
              v-for="bib in currentLightboxPhoto.bib_numbers"
              :key="bib"
              class="px-2.5 py-0.5 rounded-full bg-emerald-600/30 border border-emerald-400/50 text-emerald-200 font-mono font-bold text-xs"
            >
              #{{ bib }}
            </span>
          </div>

          <p v-if="currentLightboxPhoto.caption" class="text-white text-sm font-semibold mt-2 text-center max-w-xl">
            {{ currentLightboxPhoto.caption }}
          </p>
          <span class="text-slate-400 text-xs mt-1 font-mono">
            {{ lightboxIndex + 1 }} / {{ filteredPhotos.length }}
          </span>
        </div>

        <button
          v-if="filteredPhotos.length > 1"
          @click.stop="nextPhoto"
          class="absolute right-4 sm:right-8 w-11 h-11 rounded-full bg-white/15 hover:bg-white/25 text-white flex items-center justify-center cursor-pointer transition"
          title="Photo suivante"
        >
          <i class="fa-solid fa-chevron-right"></i>
        </button>
      </div>
    </Teleport>
  </section>
</template>