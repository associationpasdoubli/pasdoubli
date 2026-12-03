<script setup>
import { ref, nextTick, onMounted, onBeforeUnmount } from 'vue';
import { supabase } from '../../services/supabase';
import runnerImg from '../../assets/affiche.png';

const helloAssoUrl = ref('https://www.helloasso.com/associations/pas-d-oubli');

const courses = [
  {
    id: 'course-10km',
    distance: '10 KM',
    title: 'COURSE + DE 16 ANS',
    subtitle: 'Course chronométrée',
    priceLabel: '10 €',
    isFreeDonation: false,
    ribbonBg: 'bg-[#1f7a4c] group-hover:bg-[#166534]',
    priceBorder: 'border-[#1f7a4c] text-[#1f7a4c] group-hover:bg-emerald-50',
    startTime: '10h20',
    terrain: 'Chemin et route',
    condition: 'PPS ou licence FFA (+16 ans)',
    description: 'Parcours de 10 km au départ du Square des Anciens Combattants d\'Athée-sur-Cher.',
    gpxUrl: '/gpx/course-10km.gpx'
  },
  {
    id: 'course-6km',
    distance: '6 KM',
    title: 'COURSE + DE 16 ANS',
    subtitle: 'Course chronométrée',
    priceLabel: '6 €',
    isFreeDonation: false,
    ribbonBg: 'bg-[#1f7a4c] group-hover:bg-[#166534]',
    priceBorder: 'border-[#1f7a4c] text-[#1f7a4c] group-hover:bg-emerald-50',
    startTime: '11h10',
    terrain: 'Route',
    condition: 'PPS ou licence FFA (+16 ans)',
    description: 'Une distance dynamique accessible à tous les coureurs dès 16 ans pour se dépasser dans une ambiance conviviale.',
    gpxUrl: '/gpx/course-6km.gpx'
  },
  {
    id: 'course-3km',
    distance: '3 KM',
    title: 'COURSE 12 / 16 ANS',
    subtitle: 'Course jeunes chronométrée',
    priceLabel: '3 €',
    isFreeDonation: false,
    ribbonBg: 'bg-[#1f7a4c] group-hover:bg-[#166534]',
    priceBorder: 'border-[#1f7a4c] text-[#1f7a4c] group-hover:bg-emerald-50',
    startTime: '11h55',
    terrain: 'Route',
    condition: 'Jeunes de 12 à 16 ans (accord parental)',
    description: 'Un tracé court et rapide spécialement calibré pour les jeunes coureurs de 12 à 16 ans.',
    gpxUrl: '/gpx/course-3km.gpx'
  },
  {
    id: 'course-0-6km',
    distance: '0,6 KM',
    title: 'COURSE - DE 12 ANS',
    subtitle: 'Course enfants chronométrée',
    priceLabel: 'DON LIBRE',
    isFreeDonation: true,
    ribbonBg: 'bg-[#0284c7] group-hover:bg-[#0369a1]',
    priceBorder: 'border-[#1e6091] text-[#1e6091] bg-sky-50 group-hover:bg-sky-100',
    startTime: '12h15',
    terrain: 'Boucle sécurisée au village',
    condition: 'Enfants de moins de 12 ans (accord parental)',
    description: 'La course dédiée aux enfants de moins de 12 ans !',
    gpxUrl: '/gpx/courses-1-5km.gpx'
  }
];

const marches = [
  {
    id: 'marche-6km',
    distance: '6 KM',
    title: 'MARCHE TOUT PUBLIC',
    subtitle: 'Grande boucle solidaire',
    priceLabel: '6 €',
    isFreeDonation: false,
    ribbonBg: 'bg-[#0d9488] group-hover:bg-[#0f766e]',
    priceBorder: 'border-[#0d9488] text-[#0d9488] group-hover:bg-teal-50',
    startTime: '9h',
    terrain: 'Route',
    condition: 'Ouvert à tous • Sans certificat médical',
    description: 'Une marche solidaire de 6 km sans chronomètre pour soutenir France Alzheimer 37 en famille ou entre amis.',
    gpxUrl: '/gpx/course-6km.gpx'
  },
  {
    id: 'marche-3km',
    distance: '3 KM',
    title: 'MARCHE TOUT PUBLIC',
    subtitle: 'Boucle découverte & familles',
    priceLabel: '3 €',
    isFreeDonation: false,
    ribbonBg: 'bg-[#0d9488] group-hover:bg-[#0f766e]',
    priceBorder: 'border-[#0d9488] text-[#0d9488] group-hover:bg-teal-50',
    startTime: '9h45',
    terrain: 'Route',
    condition: 'Ouvert à tous • Sans certificat médical',
    description: 'Une marche solidaire de 3 km sans chronomètre pour soutenir France Alzheimer 37 en famille ou entre amis.',
    gpxUrl: '/gpx/course-3km.gpx'
  }
];

const selectedRace = ref(null);
const gpxLoading = ref(false);
const gpxError = ref('');
const computedElevationGain = ref(null);
const mapContainer = ref(null);

let leafletMap = null;
let routeLayer = null;

// Parse le fichier XML GPX en coordonnées [lat, lon] + calcul dénivelé positif
const parseGpxXml = (xmlText) => {
  const parser = new DOMParser();
  const xmlDoc = parser.parseFromString(xmlText, 'application/xml');

  if (xmlDoc.querySelector('parsererror')) {
    throw new Error('Fichier GPX invalide.');
  }

  let pts = Array.from(xmlDoc.querySelectorAll('trkpt'));
  if (pts.length === 0) {
    pts = Array.from(xmlDoc.querySelectorAll('rtept'));
  }

  const coords = [];
  let gain = 0;
  let prevEle = null;

  pts.forEach((pt) => {
    const lat = parseFloat(pt.getAttribute('lat'));
    const lon = parseFloat(pt.getAttribute('lon'));
    if (!Number.isNaN(lat) && !Number.isNaN(lon)) {
      coords.push([lat, lon]);
    }

    const eleNode = pt.querySelector('ele');
    if (eleNode) {
      const ele = parseFloat(eleNode.textContent);
      if (!Number.isNaN(ele)) {
        if (prevEle !== null && ele > prevEle) {
          gain += ele - prevEle;
        }
        prevEle = ele;
      }
    }
  });

  return {
    coords,
    elevationGain: prevEle !== null ? Math.round(gain) : null
  };
};

const openRaceDetails = async (race) => {
  selectedRace.value = race;
  gpxLoading.value = true;
  gpxError.value = '';
  computedElevationGain.value = null;

  await nextTick();

  if (!window.L || !mapContainer.value) {
    gpxError.value = 'Carte interactive indisponible.';
    gpxLoading.value = false;
    return;
  }

  if (leafletMap) {
    leafletMap.remove();
    leafletMap = null;
  }

  leafletMap = window.L.map(mapContainer.value, {
    scrollWheelZoom: false
  }).setView([47.3215, 0.9162], 14); // Athée-sur-Cher par défaut

  window.L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    attribution: '&copy; OpenStreetMap'
  }).addTo(leafletMap);

  try {
    const response = await fetch(race.gpxUrl);
    if (!response.ok) {
      throw new Error(`Le tracé (${race.gpxUrl}) n'a pas encore été déposé.`);
    }

    const gpxText = await response.text();
    const { coords, elevationGain } = parseGpxXml(gpxText);

    if (coords.length < 2) {
      throw new Error('Aucun point GPS dans ce fichier GPX.');
    }

    computedElevationGain.value = elevationGain;

    routeLayer = window.L.polyline(coords, {
      color: '#1f7a4c',
      weight: 5,
      opacity: 0.95,
      lineJoin: 'round'
    }).addTo(leafletMap);

    const startIcon = window.L.divIcon({
      className: 'custom-gpx-marker',
      html: `<div style="background:#1f7a4c;color:#fff;font-weight:900;font-size:10px;padding:3px 7px;border-radius:999px;border:2px solid #fff;box-shadow:0 2px 6px rgba(0,0,0,.35);white-space:nowrap;">DÉPART</div>`,
      iconSize: [54, 22],
      iconAnchor: [27, 11]
    });

    const endIcon = window.L.divIcon({
      className: 'custom-gpx-marker',
      html: `<div style="background:#d97706;color:#fff;font-weight:900;font-size:10px;padding:3px 7px;border-radius:999px;border:2px solid #fff;box-shadow:0 2px 6px rgba(0,0,0,.35);white-space:nowrap;">ARRIVÉE</div>`,
      iconSize: [58, 22],
      iconAnchor: [29, 11]
    });

    window.L.marker(coords[0], { icon: startIcon }).addTo(leafletMap);
    window.L.marker(coords[coords.length - 1], { icon: endIcon }).addTo(leafletMap);

    leafletMap.fitBounds(routeLayer.getBounds(), { padding: [25, 25] });
  } catch (err) {
    gpxError.value = err.message || 'Impossible de charger le parcours.';
  } finally {
    gpxLoading.value = false;
  }
};

const closeRaceModal = () => {
  if (leafletMap) {
    leafletMap.remove();
    leafletMap = null;
  }
  selectedRace.value = null;
};

onMounted(async () => {
  const { data } = await supabase
    .from('site_settings')
    .select('value')
    .eq('key', 'helloasso_url')
    .maybeSingle();
  if (data?.value) helloAssoUrl.value = data.value;
});

onBeforeUnmount(() => {
  if (leafletMap) {
    leafletMap.remove();
    leafletMap = null;
  }
});
</script>

<template>
  <section id="epreuves" class="relative py-16 sm:py-24 bg-white overflow-hidden">
    
    <!-- ILLUSTRATION COUREUSE COLLÉE AU BORD DROIT DE L'ÉCRAN -->
    <div class="hidden xl:block pointer-events-none select-none absolute right-0 top-1/2 -translate-y-1/2 z-0">
      <img
        :src="runnerImg"
        alt="Coureuse Pas d'oubli"
        class="h-[620px] 2xl:h-[700px] w-auto object-contain object-right mix-blend-multiply"
      />
    </div>

    <div class="relative z-10 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="xl:pr-56">
        
        <!-- En-tête -->
        <div class="text-center lg:text-left max-w-2xl mx-auto lg:mx-0 mb-12">
          <h2 class="text-3xl sm:text-5xl font-black uppercase text-[#1f7a4c] tracking-tight">
            Les Épreuves & Tarifs
          </h2>
          <p class="text-slate-600 text-sm sm:text-base mt-2">
            Cliquez sur une épreuve pour consulter le parcours et les modalités d'inscription. Les horaires arrivent bientôt!
          </p>
          <p class="text-slate-600 text-sm sm:text-base mt-2">
            Retrouver  <a href="#documents" class="font-extrabold text-[#1f7a4c] underline hover:text-[#166534]">ici</a> l'ensemble des documents (règlement, droit à l'image, autorisation parentale, questionnaire de santé..)
          </p>
        </div>

        <div class="space-y-12 select-none">
          
          <!-- BLOC 1 : LES COURSES -->
          <div>
            <div class="flex items-center gap-3 mb-5">
              <h3 class="text-xl sm:text-2xl font-black uppercase tracking-tight text-slate-900">
                Les Courses
              </h3>
              <div class="flex-1 h-[2px] bg-[#1f7a4c]/20 rounded-full"></div>
            </div>

            <div class="space-y-4">
              <div
                v-for="race in courses"
                :key="race.id"
                @click="openRaceDetails(race)"
                class="group flex flex-col sm:flex-row items-stretch sm:items-center gap-3 sm:gap-5 cursor-pointer transition-transform duration-200 hover:translate-x-1"
              >
                <div :class="[race.ribbonBg, 'flex-1 text-white px-5 sm:px-7 py-4 ribbon-slant shadow-md flex items-center justify-between gap-4 transition-colors']">
                  <div class="flex items-center gap-4 sm:gap-6">
                    <span class="text-3xl sm:text-5xl font-black tracking-tighter leading-none whitespace-nowrap">
                      {{ race.distance }}
                    </span>

                    <div class="flex flex-col justify-center border-l-2 border-white/30 pl-4">
                      <span class="text-sm sm:text-lg font-black uppercase tracking-tight leading-tight">
                        {{ race.title }}
                      </span>
                      <span class="text-[11px] sm:text-xs font-semibold text-white/85">
                        {{ race.subtitle }} • Départ {{ race.startTime }}
                      </span>
                    </div>
                  </div>

                  <span class="hidden md:inline-flex items-center gap-1.5 text-[11px] font-extrabold uppercase tracking-wider bg-white/15 px-3 py-1.5 rounded-lg">
                    <span>Parcours</span>
                    <i class="fa-solid fa-chevron-right text-[9px]"></i>
                  </span>
                </div>

                <div class="sm:w-44 flex items-center justify-between sm:justify-center flex-shrink-0">
                  <span class="text-xs font-bold uppercase text-slate-500 sm:hidden">Tarif :</span>
                  <span
                    :class="[
                      race.priceBorder,
                      race.isFreeDonation ? 'text-base sm:text-lg font-sans' : 'text-2xl sm:text-3xl font-mono',
                      'w-full text-center px-4 py-2 bg-white border-[3px] font-black tracking-tight rounded-xl shadow-xs transition-colors'
                    ]"
                  >
                    {{ race.priceLabel }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- BLOC 2 : LES MARCHES -->
          <div>
            <div class="flex items-center gap-3 mb-5">
              <h3 class="text-xl sm:text-2xl font-black uppercase tracking-tight text-slate-900">
                Les Marches Solidaires
              </h3>
              <div class="flex-1 h-[2px] bg-[#0d9488]/20 rounded-full"></div>
            </div>

            <div class="space-y-4">
              <div
                v-for="marche in marches"
                :key="marche.id"
                @click="openRaceDetails(marche)"
                class="group flex flex-col sm:flex-row items-stretch sm:items-center gap-3 sm:gap-5 cursor-pointer transition-transform duration-200 hover:translate-x-1"
              >
                <div :class="[marche.ribbonBg, 'flex-1 text-white px-5 sm:px-7 py-4 ribbon-slant shadow-md flex items-center justify-between gap-4 transition-colors']">
                  <div class="flex items-center gap-4 sm:gap-6">
                    <span class="text-3xl sm:text-5xl font-black tracking-tighter leading-none whitespace-nowrap">
                      {{ marche.distance }}
                    </span>

                    <div class="flex flex-col justify-center border-l-2 border-white/30 pl-4">
                      <span class="text-sm sm:text-lg font-black uppercase tracking-tight leading-tight">
                        {{ marche.title }}
                      </span>
                      <span class="text-[11px] sm:text-xs font-semibold text-white/85">
                        {{ marche.subtitle }} • Départ {{ marche.startTime }}
                      </span>
                    </div>
                  </div>

                  <span class="hidden md:inline-flex items-center gap-1.5 text-[11px] font-extrabold uppercase tracking-wider bg-white/15 px-3 py-1.5 rounded-lg">
                    <span>Parcours</span>
                    <i class="fa-solid fa-chevron-right text-[9px]"></i>
                  </span>
                </div>

                <div class="sm:w-44 flex items-center justify-between sm:justify-center flex-shrink-0">
                  <span class="text-xs font-bold uppercase text-slate-500 sm:hidden">Tarif :</span>
                  <span
                    :class="[
                      marche.priceBorder,
                      'w-full text-center px-4 py-2 bg-white border-[3px] font-mono font-black text-2xl sm:text-3xl tracking-tight rounded-xl shadow-xs transition-colors'
                    ]"
                  >
                    {{ marche.priceLabel }}
                  </span>
                </div>
              </div>
            </div>
          </div>

        </div>
        <!-- En-tête -->
        <!-- ENCART REDIRECTION HELLOASSO -->
        <div class="mt-12 bg-sky-50/90 border-[3px] border-[#1f7a4c] rounded-2xl p-6 flex flex-col sm:flex-row items-center justify-between gap-5 shadow-xs">
          <div class="text-center sm:text-left">
            <p class="text-xs sm:text-sm text-slate-800 font-bold">
              Ouverture officielle des inscriptions sur <span class="text-[#1f7a4c] font-black">HelloAsso</span> le <span class="underline">14 décembre</span>.
            </p>
            <p class="text-xs text-slate-500 mt-0.5">
              Médaille finisher & t-shirt offerts • 100% des bénéfices reversés à France Alzheimer 37.
            </p>
          </div>

          <a
            :href="helloAssoUrl"
            target="_blank"
            rel="noopener noreferrer"
            class="w-full sm:w-auto px-7 py-3.5 bg-[#1f7a4c] hover:bg-[#166534] text-white font-black text-xs uppercase tracking-wider ribbon-slant-both shadow-md transition hover:-translate-y-0.5 text-center whitespace-nowrap flex items-center justify-center gap-2"
          >
            <span>S'inscrire sur HelloAsso</span>
            <i class="fa-solid fa-arrow-up-right-from-square text-[11px]"></i>
          </a>
        </div>

      </div>
    </div>

    <!-- MODALE TÉLÉPORTÉE AU-DESSUS DE LA NAVBAR -->
    <Teleport to="body">
      <div
        v-if="selectedRace"
        @click.self="closeRaceModal"
        class="fixed inset-0 z-[9999] bg-black/65 backdrop-blur-xs flex items-start sm:items-center justify-center p-4 pt-20 sm:pt-4 overflow-y-auto"
      >
        <div
          :class="[selectedRace.modalBorder || 'border-[#1f7a4c]']"
          class="bg-white rounded-3xl max-w-2xl w-full p-6 sm:p-7 shadow-2xl relative border-[3px] my-auto max-h-[88vh] overflow-y-auto"
        >
          <button
            @click="closeRaceModal"
            class="absolute top-4 right-4 w-9 h-9 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-600 hover:text-slate-900 flex items-center justify-center cursor-pointer transition z-20"
            title="Fermer"
          >
            <i class="fa-solid fa-xmark text-base"></i>
          </button>

          <div class="flex items-center gap-3 flex-wrap pr-10">
            <div :class="[selectedRace.ribbonBg, 'text-white font-black text-2xl uppercase px-4 py-1.5 ribbon-slant inline-block']">
              {{ selectedRace.distance }}
            </div>
            <span v-if="computedElevationGain !== null" class="px-2.5 py-1 rounded-lg bg-emerald-50 text-[#1f7a4c] border border-emerald-200 text-xs font-black">
              + {{ computedElevationGain }} m D+
            </span>
          </div>

          <h4 class="text-lg font-black uppercase text-slate-900 mt-3">
            {{ selectedRace.title }}
          </h4>

          <p class="text-sm text-slate-600 leading-relaxed mt-1.5">
            {{ selectedRace.description }}
          </p>

          <!-- CARTE INTERACTIVE DU PARCOURS GPX -->
          <div class="relative w-full h-56 sm:h-68 rounded-2xl overflow-hidden border-2 border-slate-200 bg-slate-100 mt-4">
            <div ref="mapContainer" class="w-full h-full z-10"></div>

            <div
              v-if="gpxLoading"
              class="absolute inset-0 z-20 bg-white/80 flex flex-col items-center justify-center gap-2 text-[#1f7a4c]"
            >
              <i class="fa-solid fa-circle-notch fa-spin text-2xl"></i>
              <span class="text-xs font-bold">Chargement du tracé GPS...</span>
            </div>

            <div
              v-if="gpxError"
              class="absolute bottom-3 left-3 right-3 z-20 bg-amber-50 border border-amber-300 text-amber-900 px-3 py-2 rounded-lg text-[11px] font-semibold shadow-sm"
            >
              {{ gpxError }}
            </div>
          </div>

          <div class="grid grid-cols-2 sm:grid-cols-3 gap-3 my-4">
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
              <div class="text-[10px] font-bold uppercase text-slate-400">Départ</div>
              <div class="text-sm font-black text-slate-900 font-mono mt-0.5">{{ selectedRace.startTime }}</div>
            </div>

            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
              <div class="text-[10px] font-bold uppercase text-slate-400">Tarif</div>
              <div class="text-sm font-black text-[#1f7a4c] mt-0.5">{{ selectedRace.priceLabel }}</div>
            </div>

            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 col-span-2 sm:col-span-1">
              <div class="text-[10px] font-bold uppercase text-slate-400">Terrain</div>
              <div class="text-xs font-bold text-slate-800 mt-0.5">{{ selectedRace.terrain }}</div>
            </div>

            <div class="p-3 rounded-xl bg-slate-50 border border-slate-200 col-span-2 sm:col-span-3">
              <div class="text-[10px] font-bold uppercase text-slate-400">Conditions d'accès</div>
              <div class="text-xs font-bold text-slate-800 mt-0.5">{{ selectedRace.condition }}</div>
            </div>
          </div>

          <div class="flex items-center justify-between flex-wrap gap-3 pt-2">
            <a
              :href="selectedRace.gpxUrl"
              download
              class="px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 font-bold text-xs hover:bg-slate-50 flex items-center gap-2"
            >
              <i class="fa-solid fa-download text-[#1f7a4c]"></i>
              <span>Télécharger le GPX</span>
            </a>

            <div class="flex items-center gap-2.5 ml-auto">
              <button
                @click="closeRaceModal"
                class="px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 font-bold text-xs cursor-pointer hover:bg-slate-50"
              >
                Fermer
              </button>
              <a
                :href="helloAssoUrl"
                target="_blank"
                rel="noopener noreferrer"
                @click="closeRaceModal"
                class="px-6 py-2.5 bg-[#1f7a4c] hover:bg-[#166534] text-white font-black text-xs uppercase tracking-wider rounded-xl shadow-sm flex items-center gap-2"
              >
                <span>S'inscrire (HelloAsso)</span>
                <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
              </a>
            </div>
          </div>
        </div>
      </div>
    </Teleport>
  </section>
</template>