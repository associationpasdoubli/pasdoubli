<script setup>
import { ref, onMounted } from 'vue';
import { supabase } from '../../services/supabase';

const documents = ref([]);
const loading = ref(true);

const categoryLabels = {
  reglement: 'Règlement',
  droit_image: 'Droit à l’image',
  autorisation: 'Autorisation / Certificat',
  autre: 'Document officiel'
};

const getDocLink = (doc) => doc.file_url || doc.external_url || '#';

onMounted(async () => {
  const { data } = await supabase
    .from('event_documents')
    .select('*')
    .order('sort_order', { ascending: true })
    .order('id', { ascending: true });

  if (data) documents.value = data;
  loading.value = false;
});
</script>

<template>
  <section v-if="!loading && documents.length > 0" id="documents" class="py-20 bg-white/95 backdrop-blur-xs border-t border-slate-200/80">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">

      <!-- En-tête -->
      <div class="text-center max-w-2xl mx-auto mb-12">
        <h2 class="text-3xl sm:text-4xl font-black text-slate-900 mt-3 tracking-tight">
          Documents & Règlements
        </h2>
        <p class="text-slate-600 text-sm sm:text-base mt-2">
          Consultez le règlement de l'épreuve, les dispositions liées au droit à l'image et les documents utiles.
        </p>
      </div>

      <!-- Liste des documents -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5">
        <div
          v-for="doc in documents"
          :key="doc.id"
          class="bg-slate-50 hover:bg-white rounded-2xl border border-slate-200 hover:border-[#1f7a4c]/50 p-5 shadow-xs hover:shadow-md transition flex flex-col justify-between gap-4"
        >
          <div>
            <div class="flex items-center justify-between gap-2 mb-3">
              <span class="px-2.5 py-1 rounded-lg bg-emerald-100 text-emerald-800 text-[10px] font-black uppercase tracking-wider">
                {{ categoryLabels[doc.category] || 'Document' }}
              </span>
              <i class="fa-regular fa-file-pdf text-slate-400 text-lg"></i>
            </div>

            <h3 class="text-base font-black text-slate-900 leading-snug">
              {{ doc.title }}
            </h3>
            <p v-if="doc.description" class="text-xs text-slate-600 mt-1.5 leading-relaxed">
              {{ doc.description }}
            </p>
          </div>

          <div class="pt-3 border-t border-slate-200/70 flex items-center justify-between">
            <a
              v-if="doc.file_url || doc.external_url"
              :href="getDocLink(doc)"
              target="_blank"
              rel="noopener noreferrer"
              class="text-xs font-extrabold text-[#1f7a4c] hover:text-[#166534] inline-flex items-center gap-1.5"
            >
              <span>Consulter le document</span>
              <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
            </a>
            <span v-else class="text-[11px] italic text-slate-400">Bientôt disponible</span>
          </div>
        </div>
      </div>

    </div>
  </section>
</template>