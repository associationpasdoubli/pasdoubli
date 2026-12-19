<script setup>
import { ref, onBeforeUnmount } from 'vue';
import { supabase } from '../../services/supabase';

const MAX_TEXT_LENGTH = 400;
const MAX_AUDIO_SIZE = 10 * 1024 * 1024; // 10 Mo

const recipients = [
  { id: 'participants', label: 'Aux participants', icon: 'fa-person-running' },
  { id: 'france_alzheimer', label: 'À France Alzheimer 37', icon: 'fa-heart' },
  { id: 'pas_doubli', label: "À l'association Pas d'Oubli", icon: 'fa-users' }
];

const selectedRecipient = ref('participants');
const messageType = ref('text'); // 'text' | 'audio'
const authorName = ref('');
const textContent = ref('');

// Audio upload / recording
const audioFile = ref(null);
const audioPreviewUrl = ref(null);
const isRecording = ref(false);
let mediaRecorder = null;
let audioChunks = [];

const isSubmitting = ref(false);
const successMessage = ref('');
const errorMessage = ref('');

const resetAudio = () => {
  if (audioPreviewUrl.value) {
    URL.revokeObjectURL(audioPreviewUrl.value);
  }
  audioFile.value = null;
  audioPreviewUrl.value = null;
};

const handleFileChange = (event) => {
  errorMessage.value = '';
  const file = event.target.files?.[0];
  if (!file) return;

  if (!file.type.startsWith('audio/')) {
    errorMessage.value = 'Veuillez sélectionner un fichier audio valide (MP3, WAV, M4A, OGG, WebM).';
    return;
  }
  if (file.size > MAX_AUDIO_SIZE) {
    errorMessage.value = 'Le fichier audio ne doit pas dépasser 10 Mo.';
    return;
  }

  resetAudio();
  audioFile.value = file;
  audioPreviewUrl.value = URL.createObjectURL(file);
};

const toggleRecording = async () => {
  errorMessage.value = '';

  if (isRecording.value && mediaRecorder) {
    mediaRecorder.stop();
    isRecording.value = false;
    return;
  }

  try {
    const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
    audioChunks = [];
    mediaRecorder = new MediaRecorder(stream);

    mediaRecorder.ondataavailable = (e) => {
      if (e.data.size > 0) audioChunks.push(e.data);
    };

    mediaRecorder.onstop = () => {
      const mimeType = mediaRecorder.mimeType || 'audio/webm';
      const ext = mimeType.includes('mp4') ? 'm4a' : mimeType.includes('ogg') ? 'ogg' : 'webm';
      const blob = new Blob(audioChunks, { type: mimeType });
      const file = new File([blob], `message-vocal-${Date.now()}.${ext}`, { type: mimeType });

      resetAudio();
      audioFile.value = file;
      audioPreviewUrl.value = URL.createObjectURL(file);

      // Coupe le micro proprement
      stream.getTracks().forEach((track) => track.stop());
    };

    mediaRecorder.start();
    isRecording.value = true;
  } catch {
    errorMessage.value = "Impossible d'accéder au microphone. Vérifiez les autorisations de votre navigateur ou déposez un fichier audio.";
  }
};

const submitMessage = async () => {
  errorMessage.value = '';
  successMessage.value = '';

  if (messageType.value === 'text' && !textContent.value.trim()) {
    errorMessage.value = 'Veuillez écrire un petit message avant de l’envoyer.';
    return;
  }
  if (messageType.value === 'audio' && !audioFile.value) {
    errorMessage.value = 'Veuillez sélectionner ou enregistrer un fichier audio.';
    return;
  }

  isSubmitting.value = true;
  try {
    let audioPath = null;
    let audioFilename = null;

    if (messageType.value === 'audio' && audioFile.value) {
      const safeName = audioFile.value.name.replace(/[^a-zA-Z0-9._-]/g, '_');
      audioPath = `${selectedRecipient.value}/${Date.now()}_${safeName}`;
      audioFilename = audioFile.value.name;

      const { error: uploadError } = await supabase.storage
        .from('audio-messages')
        .upload(audioPath, audioFile.value, {
          contentType: audioFile.value.type,
          upsert: false
        });

      if (uploadError) throw uploadError;
    }

    const { error: insertError } = await supabase.from('support_messages').insert({
      author_name: authorName.value.trim() || 'Anonyme',
      recipient: selectedRecipient.value,
      message_type: messageType.value,
      content: messageType.value === 'text' ? textContent.value.trim() : null,
      audio_path: audioPath,
      audio_filename: audioFilename
    });

    if (insertError) throw insertError;

    successMessage.value = 'Merci beaucoup ! Votre message a bien été transmis.';
    authorName.value = '';
    textContent.value = '';
    resetAudio();
  } catch (err) {
    console.error('Erreur envoi message:', err);
    errorMessage.value = "Une erreur est survenue lors de l'envoi. Veuillez réessayer.";
  } finally {
    isSubmitting.value = false;
  }
};

onBeforeUnmount(() => {
  if (isRecording.value && mediaRecorder) mediaRecorder.stop();
  resetAudio();
});
</script>

<template>
  <section id="messages" class="py-16 bg-slate-50 border-t border-slate-200">
    <div class="max-w-3xl mx-auto px-4 sm:px-6">
      <div class="text-center mb-8">
        <p class="text-xs font-black uppercase tracking-[0.2em] text-[#14b8a6] mb-2">
          Boîte à encouragements
        </p>
        <h2 class="text-3xl sm:text-4xl font-black uppercase text-slate-900">
          Laissez un message
        </h2>
        <p class="mt-2 text-slate-600 text-sm sm:text-base">
          Envoyez un mot court ou un message audio aux participants, à France Alzheimer 37 ou à l'association Pas d'Oubli.
        </p>
      </div>

      <form
        @submit.prevent="submitMessage"
        class="bg-white rounded-2xl shadow-md border border-slate-200 p-6 sm:p-8 space-y-6"
      >
        <!-- 1. Destinataire -->
        <div>
          <label class="block text-xs font-black uppercase tracking-wider text-slate-700 mb-3">
            Destinataire du message
          </label>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <button
              v-for="item in recipients"
              :key="item.id"
              type="button"
              @click="selectedRecipient = item.id"
              :class="[
                'px-3 py-3 rounded-xl border-2 text-xs sm:text-sm font-bold flex items-center justify-center gap-2 transition cursor-pointer',
                selectedRecipient === item.id
                  ? 'border-[#1f7a4c] bg-emerald-50 text-[#1f7a4c]'
                  : 'border-slate-200 bg-white text-slate-600 hover:border-slate-300'
              ]"
            >
              <i :class="['fa-solid', item.icon]"></i>
              <span>{{ item.label }}</span>
            </button>
          </div>
        </div>

        <!-- 2. Prénom / Pseudo -->
        <div>
          <label for="msg-author" class="block text-xs font-black uppercase tracking-wider text-slate-700 mb-2">
            Votre prénom ou pseudo <span class="text-slate-400 font-normal lowercase">(facultatif)</span>
          </label>
          <input
            id="msg-author"
            v-model="authorName"
            type="text"
            maxlength="60"
            placeholder="Ex. Camille, Famille Martin…"
            class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-[#1f7a4c] text-sm"
          />
        </div>

        <!-- 3. Choix du format -->
        <div>
          <label class="block text-xs font-black uppercase tracking-wider text-slate-700 mb-3">
            Format du message
          </label>
          <div class="flex rounded-xl bg-slate-100 p-1 gap-1">
            <button
              type="button"
              @click="messageType = 'text'"
              :class="[
                'flex-1 py-2.5 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition cursor-pointer',
                messageType === 'text' ? 'bg-white text-[#1f7a4c] shadow-sm' : 'text-slate-600'
              ]"
            >
              <i class="fa-solid fa-pen"></i>
              <span>Message écrit</span>
            </button>
            <button
              type="button"
              @click="messageType = 'audio'"
              :class="[
                'flex-1 py-2.5 rounded-lg text-sm font-bold flex items-center justify-center gap-2 transition cursor-pointer',
                messageType === 'audio' ? 'bg-white text-[#1e6091] shadow-sm' : 'text-slate-600'
              ]"
            >
              <i class="fa-solid fa-microphone"></i>
              <span>Message audio</span>
            </button>
          </div>
        </div>

        <!-- Zone Texte -->
        <div v-if="messageType === 'text'">
          <textarea
            v-model="textContent"
            :maxlength="MAX_TEXT_LENGTH"
            rows="4"
            placeholder="Écrivez votre mot d'encouragement ou de soutien..."
            class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:outline-none focus:ring-2 focus:ring-[#1f7a4c] text-sm resize-none"
          ></textarea>
          <div class="text-right text-xs text-slate-500 mt-1">
            {{ textContent.length }} / {{ MAX_TEXT_LENGTH }} caractères
          </div>
        </div>

        <!-- Zone Audio -->
        <div v-else class="space-y-4">
          <div class="flex flex-col sm:flex-row gap-3">
            <!-- Dépôt de fichier -->
            <label
              class="flex-1 flex flex-col items-center justify-center px-4 py-5 border-2 border-dashed border-slate-300 hover:border-[#1e6091] rounded-xl cursor-pointer bg-slate-50 transition text-center"
            >
              <i class="fa-solid fa-upload text-[#1e6091] text-xl mb-1.5"></i>
              <span class="text-sm font-bold text-slate-700">Choisir un fichier audio</span>
              <span class="text-xs text-slate-500 mt-0.5">MP3, WAV, M4A, OGG (max 10 Mo)</span>
              <input type="file" accept="audio/*" class="hidden" @change="handleFileChange" />
            </label>

            <!-- Enregistrement micro -->
            <button
              type="button"
              @click="toggleRecording"
              :class="[
                'flex-1 flex flex-col items-center justify-center px-4 py-5 rounded-xl border-2 transition cursor-pointer',
                isRecording
                  ? 'border-rose-500 bg-rose-50 text-rose-700 animate-pulse'
                  : 'border-[#1e6091] bg-sky-50 text-[#1e6091] hover:bg-sky-100'
              ]"
            >
              <i :class="['fa-solid text-xl mb-1.5', isRecording ? 'fa-stop' : 'fa-microphone']"></i>
              <span class="text-sm font-bold">
                {{ isRecording ? "Arrêter l'enregistrement" : 'Enregistrer au micro' }}
              </span>
              <span class="text-xs opacity-80 mt-0.5">
                {{ isRecording ? 'Enregistrement en cours...' : 'Rapide et sans fichier' }}
              </span>
            </button>
          </div>

          <!-- Préécoute -->
          <div v-if="audioFile && audioPreviewUrl" class="p-4 rounded-xl bg-sky-50 border border-sky-200 space-y-2">
            <div class="flex items-center justify-between gap-2">
              <span class="text-xs font-bold text-[#1e6091] truncate">
                <i class="fa-solid fa-file-audio mr-1.5"></i>{{ audioFile.name }}
              </span>
              <button
                type="button"
                @click="resetAudio"
                class="text-xs text-rose-600 hover:underline font-bold cursor-pointer"
              >
                Supprimer
              </button>
            </div>
            <audio :src="audioPreviewUrl" controls class="w-full h-10"></audio>
          </div>
        </div>

        <!-- Messages d'état -->
        <p v-if="errorMessage" class="text-sm font-semibold text-rose-600 bg-rose-50 border border-rose-200 rounded-xl px-4 py-2.5">
          {{ errorMessage }}
        </p>
        <p v-if="successMessage" class="text-sm font-semibold text-emerald-700 bg-emerald-50 border border-emerald-200 rounded-xl px-4 py-2.5">
          <i class="fa-solid fa-circle-check mr-1.5"></i>{{ successMessage }}
        </p>

        <!-- Bouton d'envoi -->
        <button
          type="submit"
          :disabled="isSubmitting || isRecording"
          class="w-full py-3.5 rounded-xl bg-[#1f7a4c] hover:bg-[#166534] disabled:opacity-50 text-white font-black text-sm uppercase tracking-wider shadow-md transition flex items-center justify-center gap-2 cursor-pointer"
        >
          <i v-if="isSubmitting" class="fa-solid fa-spinner fa-spin"></i>
          <i v-else class="fa-solid fa-paper-plane"></i>
          <span>{{ isSubmitting ? 'Envoi en cours...' : 'Envoyer mon message' }}</span>
        </button>
      </form>
    </div>
  </section>
</template>