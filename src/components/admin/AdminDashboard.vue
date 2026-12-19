<script setup>
import { ref, computed, onMounted } from 'vue';
import { supabase } from '../../services/supabase';
import { useToast } from '../../composables/useToast';
import { jsPDF } from 'jspdf';
const { triggerToast } = useToast();

// ================= MENTIONS LÉGALES & BANCAIRES ASSOCIATION ================= //
const ASSO_LEGAL_INFO = {
  name: "ASSOCIATION PAS D'OUBLI",
  legalStatus: "Association régie par la loi du 1er juillet 1901",
  address: "18 rue de saint martin le beau, 37270 Athée sur cher",
  street: "18 rue de saint martin le beau",
  city: "37270 Athée sur cher",
  siret: "13113681400012",
  siren: "131136814",
  rna: "W372021480",
  ape: "94.99Z",
  email: "contact@pasdoubli.fr",
  website: "pasdoubli.fr",
  eventLabel: "23/05/2027 — Athée-sur-Cher (37)",
  iban: "FR76 1940 6370 0367 2141 6063 028",
  bic: "AGRIFRPP894"
};

// ================= AUTHENTIFICATION & RÔLES ================= //
const user = ref(null);
const userProfile = ref(null);
const authLoading = ref(true);
const loginEmail = ref('');
const loginPassword = ref('');
const loginError = ref('');

const showSwitchAccountModal = ref(false);

const directionEmails = [
  'rodrigues.thomas2005@gmail.com',
  'lucierdg@outlook.fr'
];

const currentRole = computed(() => {
  if (!user.value) return null;
  const email = user.value.email?.toLowerCase();
  if (directionEmails.includes(email)) return 'direction';
  return userProfile.value?.role || 'visiteur';
});

const isDirection = computed(() => currentRole.value === 'direction');

const userRoleTitle = computed(() => {
  const email = user.value?.email?.toLowerCase();
  if (email === 'rodrigues.thomas2005@gmail.com') return 'Président';
  if (email === 'lucierdg@outlook.fr') return 'Vice-Présidente';
  const roleMap = {
    communication: 'Pôle Communication',
    sponsor: 'Pôle Sponsors',
    tresorerie: 'Trésorerie',
    animation: 'Pôle Animation',
    logistique: 'Pôle Logistique',
    parcours: 'Pôle Parcours',
    direction: 'Pôle Direction'
  };
  return roleMap[currentRole.value] || 'Membre Association';
});

// ================= PÔLES & GESTION DES ACCÈS ================= //
const allPoles = [
  { id: 'direction', label: 'Direction', icon: 'fa-crown' },
  { id: 'animation', label: 'Animation', icon: 'fa-bullhorn' },
  { id: 'sponsor', label: 'Sponsors', icon: 'fa-handshake' },
  { id: 'logistique', label: 'Logistique', icon: 'fa-boxes-packing' },
  { id: 'tresorerie', label: 'Trésorerie', icon: 'fa-vault' },
  { id: 'communication', label: 'Communication', icon: 'fa-hashtag' },
  { id: 'parcours', label: 'Parcours', icon: 'fa-route' }
];

const accessiblePoles = computed(() => {
  if (isDirection.value) return allPoles;
  return allPoles.filter(p => p.id === currentRole.value);
});

const selectedPole = ref('direction');

const canAccessTab = (tab) => {
  if (tab === 'gestion_site') return isDirection.value;
  
  if (isDirection.value) return true;
  const r = currentRole.value;
  if (tab === 'cagnotte') return r === 'tresorerie';
if (tab === 'factures_docs') return r === 'sponsor' || r === 'tresorerie';
if (tab === 'mur_messages') return r === 'communication' || r === 'animation'; // <-- à ajouter
  if (tab === 'poles') return accessiblePoles.value.length > 0;
  if (tab === 'materiel') return r !== 'tresorerie';
  if (tab === 'budget_tresorerie') return r === 'tresorerie';
  if (tab === 'photos') return r === 'animation';
  if (tab === 'messages') return r === 'communication';
  if (tab === 'benevoles') return r === 'communication';
  if (tab === 'faq') return r === 'communication';
  if (tab === 'annuaire_sponsors') return r === 'sponsor';
  if (tab === 'besoins_sponsors') return r === 'sponsor';
  return false;
};

const currentTab = ref('poles');
const showMobileMenu = ref(false);

const selectAdminTab = (tab) => {
  currentTab.value = tab;
  showMobileMenu.value = false;
};

// Droits spécifiques
const isLogistiqueOrDirection = computed(() => isDirection.value || currentRole.value === 'logistique');
const isTresorerieOrDirection = computed(() => isDirection.value || currentRole.value === 'tresorerie');
const canDelegateToSponsors = computed(() => isDirection.value || currentRole.value === 'logistique' || currentRole.value === 'tresorerie');

// ================= DONNÉES DU DASHBOARD ================= //
const messages = ref([]);
const selectedMessage = ref(null);
const volunteers = ref([]);
const faqs = ref([]);
const sponsors = ref([]);
const fundraisingCurrent = ref(0);
const fundraisingGoal = ref(5000);
const fundraisingParticipants = ref(0);
const updatingFundraising = ref(false);

// ================= GÉNÉRATION & VALIDATION FACTURES / ATTESTATIONS (SPONSORS & TRÉSORERIE) ================= //
const financialDocuments = ref([]);
const activeDocSection = ref('facture_sponsoring'); // 'facture_sponsoring' | 'attestation_don' | 'facture_materiel'
const previewFinancialDoc = ref(null);
const savingFinancialDoc = ref(false);

const docSectionConfigs = [
  {
    id: 'facture_sponsoring',
    title: '1. Facture — Sponsoring Financier',
    prefix: '2026-',
    badge: 'bg-emerald-100 text-emerald-800 border-emerald-200'
  },
  {
    id: 'attestation_don',
    title: '2. Attestation de Don / Reçu',
    prefix: 'DON-2026-',
    badge: 'bg-sky-100 text-sky-800 border-sky-200'
  },
  {
    id: 'facture_materiel',
    title: '3. Facture — Dotation / Matériel',
    prefix: 'PART-2026-',
    badge: 'bg-amber-100 text-amber-800 border-amber-200'
  }
];

const getNextDocNumber = (type) => {
  const prefix = docSectionConfigs.find(c => c.id === type)?.prefix || '2026-';
  const maxNum = financialDocuments.value
    .filter(d => d.doc_type === type)
    .reduce((max, d) => {
      const match = String(d.doc_number || '').match(/(\d+)\s*$/);
      const num = match ? parseInt(match[1], 10) : 0;
      return Math.max(max, num);
    }, 0);

  return `${prefix}${String(maxNum + 1).padStart(3, '0')}`;
};

const addDaysToDateStr = (dateStr, days = 30) => {
  if (!dateStr) return '';
  const d = new Date(`${dateStr}T00:00:00`);
  d.setDate(d.getDate() + days);
  return d.toISOString().slice(0, 10);
};

const formatDateFr = (dateStr) => {
  if (!dateStr) return '';
  return new Date(`${dateStr}T00:00:00`).toLocaleDateString('fr-FR');
};

const financialForms = ref({
  facture_sponsoring: {
    doc_number: '2026-001',
    issue_date: new Date().toISOString().slice(0, 10),
    due_date: addDaysToDateStr(new Date().toISOString().slice(0, 10), 30),
    event_date_location: '23/05/2027 — Athée-sur-Cher',
    partner_name: '',
    contact_name: '',
    contact_role: '',
    partner_address: '',
    partner_siret: '',
    quantity: 1,
    amount: 0,
    counterpart_pack: 'pack_supporter',
    custom_counterpart: ''
  },
  attestation_don: {
    doc_number: 'DON-2026-001',
    issue_date: new Date().toISOString().slice(0, 10),
    partner_type: 'Entreprise',
    partner_name: '',
    partner_address: '',
    partner_contact_info: '',
    amount: 0,
    amount_words: '',
    payment_mode: 'Virement bancaire'
  },
  facture_materiel: {
    doc_number: 'PART-2026-001',
    issue_date: new Date().toISOString().slice(0, 10),
    due_date: addDaysToDateStr(new Date().toISOString().slice(0, 10), 30),
    event_date_location: '23/05/2027 — Athée-sur-Cher',
    partner_name: '',
    contact_name: '',
    contact_role: '',
    partner_address: '',
    partner_siret: '',
    items: [
      { description: '', unit_price: 0, quantity: 1 }
    ],
    counterpart_pack: 'pack_supporter',
    custom_counterpart: ''
  }
});

// Ajout / suppression de lignes sur la facture matériel
const addMaterialLine = () => {
  financialForms.value.facture_materiel.items.push({
    description: '',
    unit_price: 0,
    quantity: 1
  });
};

const removeMaterialLine = (index) => {
  if (financialForms.value.facture_materiel.items.length > 1) {
    financialForms.value.facture_materiel.items.splice(index, 1);
  }
};

// Calcul du total d'une facture matériel (formulaire ou document enregistré)
const getMaterialDocTotal = (docOrForm) => {
  if (Array.isArray(docOrForm?.items) && docOrForm.items.length > 0) {
    return docOrForm.items.reduce(
      (sum, item) => sum + (Number(item.unit_price) || 0) * (Number(item.quantity) || 0),
      0
    );
  }
  return (Number(docOrForm?.unit_price ?? docOrForm?.amount ?? 0)) * (Number(docOrForm?.quantity) || 1);
};

const fetchFinancialDocuments = async () => {
  const { data } = await supabase
    .from('financial_documents')
    .select('*')
    .order('created_at', { ascending: false });

  if (data) {
    financialDocuments.value = data;
    financialForms.value.facture_sponsoring.doc_number = getNextDocNumber('facture_sponsoring');
    financialForms.value.attestation_don.doc_number = getNextDocNumber('attestation_don');
    financialForms.value.facture_materiel.doc_number = getNextDocNumber('facture_materiel');
  }
};

const openPreviewBeforeSubmit = (type) => {
  const f = financialForms.value[type];
  if (!f.doc_number.trim() || !f.partner_name.trim()) {
    triggerToast('Veuillez renseigner le numéro du document et le nom du partenaire.');
    return;
  }

  const resolvedCounterparts =
    type === 'attestation_don'
      ? ''
      : f.counterpart_pack === 'autre'
        ? (f.custom_counterpart?.trim() || '')
        : (counterpartOptions.find(o => o.id === f.counterpart_pack)?.details || '');

  const cleanItems = type === 'facture_materiel'
    ? f.items.filter(it => it.description?.trim())
    : [];

  previewFinancialDoc.value = {
    ...f,
    doc_type: type,
    due_date: f.due_date || addDaysToDateStr(f.issue_date, 30),
    event_date_location: f.event_date_location || '23/05/2027 — Athée-sur-Cher',
    items: cleanItems,
    quantity: type === 'facture_materiel' ? cleanItems.reduce((s, i) => s + (Number(i.quantity) || 0), 0) : (Number(f.quantity) || 1),
    amount: type === 'facture_materiel' ? getMaterialDocTotal({ items: cleanItems }) : Number(f.amount) || 0,
    counterparts_text: resolvedCounterparts,
    status: 'aperçu',
    validated_by: null
  };
};

const submitFinancialDocumentForValidation = async (type) => {
  const f = financialForms.value[type];
  if (!f.doc_number.trim() || !f.partner_name.trim()) {
    triggerToast('Le numéro de document et le nom du partenaire sont obligatoires.');
    return;
  }

  const cleanItems = type === 'facture_materiel'
    ? f.items
        .filter(it => it.description && it.description.trim())
        .map(it => ({
          description: it.description.trim(),
          unit_price: Number(it.unit_price) || 0,
          quantity: Number(it.quantity) || 1
        }))
    : [];

  if (type === 'facture_materiel' && cleanItems.length === 0) {
    triggerToast('Veuillez renseigner au moins une ligne de matériel.');
    return;
  }

  const resolvedCounterparts =
    type === 'attestation_don'
      ? null
      : f.counterpart_pack === 'autre'
        ? (f.custom_counterpart?.trim() || null)
        : (counterpartOptions.find(o => o.id === f.counterpart_pack)?.details || null);

  savingFinancialDoc.value = true;
  try {
    const qty = type === 'facture_materiel'
      ? cleanItems.reduce((s, i) => s + i.quantity, 0)
      : (Number(f.quantity) || 1);

    const unitAmount = type === 'facture_materiel'
      ? 0
      : (Number(f.amount) || 0);

    const totalAmount = type === 'attestation_don'
      ? unitAmount
      : type === 'facture_materiel'
        ? getMaterialDocTotal({ items: cleanItems })
        : unitAmount * qty;

    const payload = {
      doc_type: type,
      doc_number: f.doc_number.trim(),
      issue_date: f.issue_date || new Date().toISOString().slice(0, 10),
      due_date: f.due_date || addDaysToDateStr(f.issue_date || new Date().toISOString().slice(0, 10), 30),
      event_date_location: f.event_date_location?.trim() || '23/05/2027 — Athée-sur-Cher',
      partner_type: f.partner_type || 'Entreprise',
      partner_name: f.partner_name.trim(),
      contact_name: f.contact_name?.trim() || null,
      contact_role: f.contact_role?.trim() || null,
      partner_address: f.partner_address?.trim() || null,
      partner_siret: f.partner_siret?.trim() || null,
      partner_contact_info: f.partner_contact_info?.trim() || null,
      quantity: qty,
      unit_price: unitAmount,
      amount: totalAmount,
      iban: ASSO_LEGAL_INFO.iban,
      amount_words: f.amount_words?.trim() || null,
      payment_mode: f.payment_mode?.trim() || null,
      material_details: type === 'facture_materiel'
        ? cleanItems.map(i => `${i.description} (${i.quantity} × ${i.unit_price.toFixed(2)} €)`).join(' | ')
        : null,
      items: type === 'facture_materiel' ? cleanItems : null,
      counterpart_pack: type === 'attestation_don' ? null : (f.counterpart_pack || null),
      counterparts_text: resolvedCounterparts,
      created_by_role: userRoleTitle.value,
      status: isDirection.value ? 'valide' : 'en_attente_validation',
      validated_by: isDirection.value ? `Thomas Rodrigues (${userRoleTitle.value})` : null,
      validated_at: isDirection.value ? new Date().toISOString() : null
    };

    const { data, error } = await supabase
      .from('financial_documents')
      .insert([payload])
      .select();

    if (error) throw error;

    if (data?.[0]) {
      financialDocuments.value.unshift(data[0]);
    }

    if (!isDirection.value) {
      await supabase.from('notifications').insert([{
        target_pole: 'direction',
        title: `Document à signer : ${payload.doc_number}`,
        message: `${userRoleTitle.value} a préparé le document ${payload.doc_number} pour ${payload.partner_name} (${payload.amount.toFixed(2)} €).`,
        related_tab: 'factures_docs',
        read: false
      }]);
    }

    previewFinancialDoc.value = null;
    const todayIso = new Date().toISOString().slice(0, 10);
    financialForms.value[type] = {
      ...financialForms.value[type],
      doc_number: getNextDocNumber(type),
      issue_date: todayIso,
      due_date: addDaysToDateStr(todayIso, 30),
      partner_name: '',
      contact_name: '',
      contact_role: '',
      partner_address: '',
      partner_siret: '',
      partner_contact_info: '',
      quantity: 1,
      amount: 0,
      amount_words: '',
      items: [{ description: '', unit_price: 0, quantity: 1 }],
      custom_counterpart: ''
    };

    triggerToast(
      isDirection.value
        ? 'Document validé, signé et prêt au téléchargement !'
        : 'Document envoyé au Président / Vice-Présidente pour signature !'
    );
  } catch (err) {
    console.error('Erreur création document financier :', err);
    triggerToast(`Erreur : ${err.message || 'Vérifiez que ce numéro n’existe pas déjà.'}`);
  } finally {
    savingFinancialDoc.value = false;
  }
};

const validateAndSignFinancialDoc = async (doc) => {
  if (!isDirection.value) {
    triggerToast('Seul le Président ou la Vice-Présidente peut apposer la signature.');
    return;
  }

  const signerLabel = `Thomas Rodrigues — ${userRoleTitle.value}`;
  const { error } = await supabase
    .from('financial_documents')
    .update({
      status: 'valide',
      validated_by: signerLabel,
      validated_at: new Date().toISOString()
    })
    .eq('id', doc.id);

  if (!error) {
    doc.status = 'valide';
    doc.validated_by = signerLabel;
    doc.validated_at = new Date().toISOString();

    await supabase.from('notifications').insert([
      {
        target_pole: 'sponsor',
        title: `Document signé disponible : ${doc.doc_number}`,
        message: `La présidence a validé et signé le document ${doc.doc_number} (${doc.partner_name}).`,
        related_tab: 'factures_docs',
        read: false
      },
      {
        target_pole: 'tresorerie',
        title: `Document signé disponible : ${doc.doc_number}`,
        message: `La présidence a validé et signé le document ${doc.doc_number} (${doc.partner_name}).`,
        related_tab: 'factures_docs',
        read: false
      }
    ]);

    triggerToast(`Document ${doc.doc_number} signé et débloqué au téléchargement !`);
  }
};

const loadSignatureDataUrl = async () => {
  try {
    const res = await fetch('/signature-presidence.png', { cache: 'no-store' });
    if (res.ok) {
      const blob = await res.blob();
      return await new Promise((resolve) => {
        const reader = new FileReader();
        reader.onloadend = () => resolve(reader.result);
        reader.onerror = () => resolve(null);
        reader.readAsDataURL(blob);
      });
    }
  } catch (e) {
    console.warn('Chargement fetch signature échoué, repli Image():', e);
  }

  return new Promise((resolve) => {
    const img = new Image();
    img.onload = () => {
      try {
        const canvas = document.createElement('canvas');
        canvas.width = img.naturalWidth || img.width;
        canvas.height = img.naturalHeight || img.height;
        const ctx = canvas.getContext('2d');
        ctx.drawImage(img, 0, 0);
        resolve(canvas.toDataURL('image/png'));
      } catch {
        resolve(null);
      }
    };
    img.onerror = () => resolve(null);
    img.src = '/signature-presidence.png';
  });
};

const downloadSignedPdf = async (doc) => {
  if (doc.status !== 'valide') {
    triggerToast('Ce document doit être validé par la présidence avant téléchargement.');
    return;
  }

  const pdf = new jsPDF({ unit: 'mm', format: 'a4' });
  const dateFr = formatDateFr(doc.issue_date);
  const dueDateFr = formatDateFr(doc.due_date || addDaysToDateStr(doc.issue_date, 30));
  const qty = Number(doc.quantity) || 1;
  const totalAmountNum = Number(doc.amount || 0);
  const unitPriceNum = doc.unit_price !== undefined && doc.unit_price !== null
    ? Number(doc.unit_price)
    : (qty > 0 ? totalAmountNum / qty : totalAmountNum);

  const unitFmt = `${unitPriceNum.toFixed(2).replace('.', ',')} €`;
  const totalFmt = `${totalAmountNum.toFixed(2).replace('.', ',')} €`;
  const sigDataUrl = await loadSignatureDataUrl();

  // ---- EN-TÊTE GAUCHE : ASSOCIATION PAS D'OUBLI ----
  pdf.setFont('helvetica', 'bold');
  pdf.setFontSize(12);
  pdf.setTextColor(34, 139, 34);
  pdf.text(ASSO_LEGAL_INFO.name, 15, 16);

  pdf.setFont('helvetica', 'normal');
  pdf.setFontSize(8.5);
  pdf.setTextColor(35, 35, 35);
  pdf.text(ASSO_LEGAL_INFO.legalStatus, 15, 20.5);

  pdf.setFont('helvetica', 'italic');
  pdf.text(ASSO_LEGAL_INFO.street, 15, 25);
  pdf.text(ASSO_LEGAL_INFO.city, 15, 29);

  pdf.setFont('helvetica', 'normal');
  pdf.text(`SIRET : ${ASSO_LEGAL_INFO.siret}`, 15, 34.5);
  pdf.text(`SIREN : ${ASSO_LEGAL_INFO.siren}`, 15, 39);
  pdf.text(`RNA : ${ASSO_LEGAL_INFO.rna}`, 15, 43.5);
  pdf.text(`Code APE : ${ASSO_LEGAL_INFO.ape}`, 15, 48);
  pdf.text(`Contact : ${ASSO_LEGAL_INFO.email}`, 15, 52.5);

  // ---- BLOC DROIT : CLIENT SPONSOR / DESTINATAIRE ----
  pdf.setFont('helvetica', 'normal');
  pdf.setFontSize(9);
  pdf.setTextColor(40, 40, 40);
  pdf.text(doc.doc_type === 'attestation_don' ? 'DONATEUR :' : 'CLIENT SPONSOR :', 195, 54, { align: 'right' });

  pdf.setFont('helvetica', 'bold');
  pdf.setFontSize(11.5);
  pdf.setTextColor(34, 139, 34);
  pdf.text(String(doc.partner_name || '').toUpperCase(), 195, 59.5, { align: 'right' });

  pdf.setFont('helvetica', 'normal');
  pdf.setFontSize(8.5);
  pdf.setTextColor(50, 50, 50);
  let rightY = 64;
  if (doc.contact_name) {
    pdf.text(`À l'attention de : ${doc.contact_name}${doc.contact_role ? ` (${doc.contact_role})` : ''}`, 195, rightY, { align: 'right' });
    rightY += 4.2;
  }
  if (doc.partner_address) {
    const addrLines = pdf.splitTextToSize(`Adresse : ${doc.partner_address}`, 80);
    pdf.text(addrLines, 195, rightY, { align: 'right' });
    rightY += addrLines.length * 4;
  }
  if (doc.partner_siret) {
    pdf.text(`SIRET : ${doc.partner_siret}`, 195, rightY, { align: 'right' });
    rightY += 4;
  }

  let y = Math.max(76, rightY + 3);

  if (doc.doc_type === 'facture_sponsoring' || doc.doc_type === 'facture_materiel') {
    // ---- CADRE TITRE "FACTURE" ----
    pdf.setDrawColor(90, 90, 90);
    pdf.setLineWidth(0.4);
    pdf.rect(15, y, 180, 12);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(20);
    pdf.setTextColor(25, 25, 25);
    pdf.text(
      doc.doc_type === 'facture_materiel' ? 'FACTURE DE DOTATION' : 'FACTURE',
      105,
      y + 8.5,
      { align: 'center' }
    );

    y += 14.5;

    // ---- BANDEAU VERT CLAIR MÉTADONNÉES ----
    pdf.setFillColor(220, 237, 200);
    pdf.rect(15, y, 180, 14.5, 'F');
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(8.5);
    pdf.setTextColor(25, 25, 25);
    pdf.text(`n° ${doc.doc_number}`, 17, y + 4.3);
    pdf.setFont('helvetica', 'normal');
    pdf.text(`Date d'émission : ${dateFr}`, 17, y + 8.8);
    pdf.text(
      `Date et lieu de la prestation / de l'événement : ${doc.event_date_location || '23/05/2027 — Athée-sur-Cher'}`,
      17,
      y + 13.2
    );

    y += 17.5;

    // ---- TABLEAU PRESTATION (3 COLONNES : DÉNOMINATION | PRIX | QUANTITÉ) ----
    const col1W = 100;
    const col2W = 42;
    const col3W = 38;

    pdf.setFillColor(46, 125, 17);
    pdf.rect(15, y, 180, 10, 'F');
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(8.5);
    pdf.setTextColor(255, 255, 255);
    pdf.text('Dénomination de la prestation', 17, y + 4.2);
    pdf.text('ou du produit fourni', 17, y + 8.2);
    pdf.text('Prix', 15 + col1W + 3, y + 5.5);
    pdf.text('Quantité', 15 + col1W + col2W + 3, y + 5.5);

    y += 10;

    const counterpartsBlock = getResolvedCounterpartsText(doc);

    const tableRows =
      doc.doc_type === 'facture_materiel' && Array.isArray(doc.items) && doc.items.length > 0
        ? [
            ...doc.items.map(it => ({
              label: it.description,
              priceText: `${Number(it.unit_price || 0).toFixed(2).replace('.', ',')} €`,
              qtyText: String(Number(it.quantity || 1))
            })),
            ...(counterpartsBlock
              ? [{ label: `Contreparties accordées :\n${counterpartsBlock}`, priceText: 'Inclus', qtyText: '1' }]
              : [])
          ]
        : [
            {
              label:
                doc.doc_type === 'facture_materiel'
                  ? `Dotation matériel / échange marchandise :\n${doc.material_details || 'Matériel fourni'}\n\nContreparties :\n${counterpartsBlock || 'Visibilité partenaire'}`
                  : `Prestation publicitaire (visibilité, logo sur maillot, stand, message promotionnel)\n\n${counterpartsBlock}`,
              priceText: unitFmt,
              qtyText: String(qty)
            }
          ];

    tableRows.forEach((row) => {
      const cellLines = pdf.splitTextToSize(row.label, col1W - 5);
      const rowHeight = Math.max(11, cellLines.length * 3.5 + 5);

      pdf.setFillColor(85, 172, 28);
      pdf.rect(15, y, col1W, rowHeight, 'F');

      pdf.setDrawColor(190, 195, 190);
      pdf.setLineWidth(0.25);
      pdf.rect(15, y, col1W, rowHeight);
      pdf.rect(15 + col1W, y, col2W, rowHeight);
      pdf.rect(15 + col1W + col2W, y, col3W, rowHeight);

      pdf.setFont('helvetica', 'bold');
      pdf.setFontSize(8);
      pdf.setTextColor(255, 255, 255);
      pdf.text(cellLines, 17, y + 4.5);

      pdf.setFont('helvetica', 'bold');
      pdf.setFontSize(9);
      pdf.setTextColor(30, 30, 30);
      pdf.text(row.priceText, 15 + col1W + 3, y + 5);
      pdf.text(row.qtyText, 15 + col1W + col2W + 3, y + 5);

      y += rowHeight;
    });

    y += 6;

    // ---- TOTAUX & MENTION TVA ART. 293 B CGI ----
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(9);
    pdf.setTextColor(25, 25, 25);
    pdf.text(`Total HT : ${totalFmt}`, 15, y);

    pdf.setFont('helvetica', 'bold');
    pdf.text('TVA : ', 15, y + 4.8);
    pdf.setFont('helvetica', 'italic');
    pdf.text("non applicable car l'Association est soumise à l'application de l'article 293 B du CGI.", 25, y + 4.8);

    pdf.setFont('helvetica', 'bold');
    pdf.text(
      doc.doc_type === 'facture_materiel'
        ? `Total TTC à payer : 0,00 € (Réglé par compensation en nature de ${totalFmt})`
        : `Total TTC à payer : ${totalFmt}`,
      15,
      y + 9.6
    );

    y += 16;

    // ---- CONDITIONS DE PAIEMENT ----
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(8.8);
    pdf.setTextColor(25, 25, 25);
    pdf.text('Conditions de paiement :', 15, y);

    pdf.setFontSize(8.2);
    let condY = y + 4.8;
    const maxRightX = 195;

    // Puce 1 : Date limite
    pdf.text('•', 20, condY);
    pdf.setFont('helvetica', 'bold');
    pdf.text('Date limite de paiement : ', 24, condY);
    pdf.setFont('helvetica', 'normal');
    pdf.text(`${dueDateFr} (à 30 jours)`, 60, condY);

    condY += 4.5;

    // Puce 2 : Mode de règlement + IBAN
    pdf.text('•', 20, condY);
    pdf.setFont('helvetica', 'bold');
    pdf.text('Mode de règlement : ', 24, condY);
    pdf.setFont('helvetica', 'normal');
    const ibanText = `Virement bancaire (IBAN : ${ASSO_LEGAL_INFO.iban} — BIC : ${ASSO_LEGAL_INFO.bic})`;
    const ibanLines = pdf.splitTextToSize(ibanText, maxRightX - 55);
    pdf.text(ibanLines[0], 55, condY);
    if (ibanLines.length > 1) {
      pdf.text(ibanLines.slice(1), 24, condY + 4);
    }

    condY += ibanLines.length * 4.2 + 0.5;

    // Puce 3 : Pénalités de retard & indemnité 40 €
    pdf.text('•', 20, condY);
    pdf.setFont('helvetica', 'bold');
    pdf.text('Pénalités de retard : ', 24, condY);
    pdf.setFont('helvetica', 'normal');

    const penaltyText = "En cas de retard de paiement, application d'une pénalité calculée au taux d'intérêt légal majoré (ou taux prévu), ainsi qu'une indemnité forfaitaire de 40 € pour frais de recouvrement.";
    const wrappedPenalty = pdf.splitTextToSize(penaltyText, maxRightX - 54);
    pdf.text(wrappedPenalty[0], 54, condY);
    condY += 4.2;

    if (wrappedPenalty.length > 1) {
      pdf.text(wrappedPenalty.slice(1), 24, condY);
      condY += (wrappedPenalty.length - 1) * 4.2;
    }

    y = condY + 3;
  } else {
    // ---- ATTESTATION DE DON ----
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(15);
    pdf.setTextColor(31, 122, 76);
    pdf.text('ATTESTATION DE DON / REÇU DE VERSEMENT', 15, y);
    pdf.setFontSize(10);
    pdf.setTextColor(40, 40, 40);
    pdf.text(`(Hors dispositif de réduction d'impôt) — Réf. N° ${doc.doc_number}`, 15, y + 6);

    y += 15;
    pdf.setFont('helvetica', 'bold');
    pdf.text('1. Identité du donateur', 15, y);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(9);
    pdf.text(`Nature : ${doc.partner_type || 'Entreprise'}  |  Nom / Raison sociale : ${doc.partner_name}`, 15, y + 6);
    if (doc.partner_address) pdf.text(`Adresse : ${doc.partner_address}`, 15, y + 11);
    if (doc.partner_contact_info) pdf.text(`Coordonnées : ${doc.partner_contact_info}`, 15, y + 16);

    y += 24;
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(10);
    pdf.text('2. Détail et objet du versement', 15, y);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(9);
    pdf.text(`Montant versé : ${totalFmt}${doc.amount_words ? ` (${doc.amount_words})` : ''}`, 15, y + 6);
    pdf.text(`Date du versement : ${dateFr}  |  Mode de règlement : ${doc.payment_mode || 'Virement bancaire'}`, 15, y + 11);
    pdf.text("Événement soutenu : « Pas d'Oubli » du 23 mai 2027 à Athée-sur-Cher (au profit de France Alzheimer 37)", 15, y + 16);

    y += 25;
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(9.5);
    pdf.text('3. Cadre juridique et mentions fiscales', 15, y);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(8.5);
    const legalDon = pdf.splitTextToSize(
      "- Justificatif comptable : Le présent document atteste de la réalité du versement et tient lieu de pièce justificative comptable.\n- Absence de rescrit fiscal : L'Association Pas d'Oubli ne disposant pas d'un rescrit fiscal d'intérêt général, ce reçu ne constitue pas un reçu fiscal Cerfa n° 11580 et n'ouvre pas droit aux réductions d'impôt des articles 200 et 238 bis du CGI.\n- Absence de contrepartie : Aucune contrepartie publicitaire n'a été consentie en échange de ce don.",
      180
    );
    pdf.text(legalDon, 15, y + 5);
    y += 28;
  }

  // ---- BLOC SIGNATURE PRÉSIDENCE (RESTE SUR LA PAGE 1) ----
  let sigY = Math.min(y + 3, 258);

  if (sigY > 265) {
    pdf.addPage();
    sigY = 20;
  }

  pdf.setFont('helvetica', 'bold');
  pdf.setFontSize(8.8);
  pdf.setTextColor(20, 20, 20);
  pdf.text(`Fait à Athée-sur-Cher, le ${dateFr}`, 115, sigY);
  pdf.text("Pour l'Association Pas d'Oubli,", 115, sigY + 4.5);
  pdf.setFont('helvetica', 'normal');
  pdf.text(doc.validated_by || 'Thomas Rodrigues — Président', 115, sigY + 9);

  if (sigDataUrl) {
    pdf.addImage(sigDataUrl, 'PNG', 117, sigY + 10.5, 44, 18);
  }

  const safePartner = String(doc.partner_name || 'Partenaire').replace(/[^a-zA-Z0-9_-]/g, '_');
  pdf.save(`${doc.doc_number}_${safePartner}.pdf`);
};

const deleteFinancialDoc = async (id) => {
  if (!confirm('Supprimer ce document ?')) return;
  const { error } = await supabase.from('financial_documents').delete().eq('id', id);
  if (!error) {
    financialDocuments.value = financialDocuments.value.filter(d => d.id !== id);
    financialForms.value.facture_sponsoring.doc_number = getNextDocNumber('facture_sponsoring');
    financialForms.value.attestation_don.doc_number = getNextDocNumber('attestation_don');
    financialForms.value.facture_materiel.doc_number = getNextDocNumber('facture_materiel');
    triggerToast('Document supprimé.');
  }
};

// ================= KANBAN UNIFIÉ (POST-IT, DATE, ÉTAPES & COMMENTAIRES) ================= //
const tasks = ref([]);
const steps = ref([]);
const comments = ref([]);
const taskSaving = ref(false);

const columns = [
  { id: 'sujet', label: 'Sujet / Idée', bgHeader: 'text-emerald-900 border-emerald-900' },
  { id: 'a_faire', label: 'À faire', bgHeader: 'text-emerald-900 border-emerald-900' },
  { id: 'en_cours', label: 'En cours', bgHeader: 'text-emerald-900 border-emerald-900' },
  { id: 'fait', label: 'Fait', bgHeader: 'text-emerald-900 border-emerald-900' }
];

const postItColorOptions = [
  { id: 'border-slate-200', label: 'Standard', colorClass: 'border-slate-300 bg-slate-100' },
  { id: 'border-emerald-500', label: 'Émeraude', colorClass: 'border-emerald-500 bg-emerald-100' },
  { id: 'border-amber-500', label: 'Ambre', colorClass: 'border-amber-500 bg-amber-100' },
  { id: 'border-rose-500', label: 'Rose / Rouge', colorClass: 'border-rose-500 bg-rose-100' },
  { id: 'border-blue-500', label: 'Bleu', colorClass: 'border-blue-500 bg-blue-100' },
  { id: 'border-purple-500', label: 'Violet', colorClass: 'border-purple-500 bg-purple-100' },
  { id: 'border-orange-500', label: 'Orange', colorClass: 'border-orange-500 bg-orange-100' }
];

const showTaskModal = ref(false);
const editingTask = ref(null);
const taskForm = ref({
  titre: '',
  description: '',
  assigne_a: '',
  due_date: '',
  status: 'sujet',
  border_color: 'border-slate-200'
});

const draftSteps = ref([]);
const draftComments = ref([]);
const newStepTitle = ref('');
const newComment = ref('');
const editingCommentId = ref(null);
const editingCommentText = ref('');

const tasksByStatus = (status) => {
  return tasks.value.filter(t => t.pole === selectedPole.value && t.status === status);
};

const getTaskProgress = (taskId) => {
  const taskSteps = steps.value.filter(s => s.task_id === taskId);
  if (taskSteps.length === 0) return null;
  const done = taskSteps.filter(s => s.completed).length;
  return {
    done,
    total: taskSteps.length,
    percent: Math.round((done / taskSteps.length) * 100)
  };
};

const formatDueDate = (dateStr) => {
  if (!dateStr) return '';
  const d = new Date(`${dateStr}T00:00:00`);
  return d.toLocaleDateString('fr-FR', { day: '2-digit', month: '2-digit', year: '2-digit' });
};

const isDueDateOverdue = (task) => {
  if (!task.due_date || task.status === 'fait') return false;
  const today = new Date().toISOString().slice(0, 10);
  return task.due_date < today;
};

const openCreateTask = (status = 'sujet') => {
  editingTask.value = null;
  taskForm.value = {
    titre: '',
    description: '',
    assigne_a: '',
    due_date: '',
    status,
    border_color: 'border-slate-200'
  };
  draftSteps.value = [];
  draftComments.value = [];
  newStepTitle.value = '';
  newComment.value = '';
  editingCommentId.value = null;
  showTaskModal.value = true;
};

const openTaskModal = (task) => {
  editingTask.value = task;
  taskForm.value = {
    titre: task.titre,
    description: task.description || '',
    assigne_a: task.assigne_a || '',
    due_date: task.due_date || '',
    status: task.status,
    border_color: task.border_color || 'border-slate-200'
  };
  newStepTitle.value = '';
  newComment.value = '';
  editingCommentId.value = null;
  showTaskModal.value = true;
};

const activeModalSteps = computed(() => {
  if (editingTask.value) {
    return steps.value.filter(s => s.task_id === editingTask.value.id);
  }
  return draftSteps.value;
});

const activeModalComments = computed(() => {
  if (editingTask.value) {
    return comments.value.filter(c => c.task_id === editingTask.value.id);
  }
  return draftComments.value;
});

const saveTask = async () => {
  if (!taskForm.value.titre || !taskForm.value.titre.trim()) {
    triggerToast('Le titre du post-it est requis.');
    return;
  }

  taskSaving.value = true;
  try {
    const payload = {
      titre: taskForm.value.titre.trim(),
      description: taskForm.value.description ? taskForm.value.description.trim() : null,
      assigne_a: taskForm.value.assigne_a ? taskForm.value.assigne_a.trim() : null,
      due_date: taskForm.value.due_date || null,
      status: taskForm.value.status,
      border_color: taskForm.value.border_color || 'border-slate-200'
    };

    if (editingTask.value) {
      const { data, error } = await supabase
        .from('pole_tasks')
        .update(payload)
        .eq('id', editingTask.value.id)
        .select();

      if (error) throw error;

      const idx = tasks.value.findIndex(t => t.id === editingTask.value.id);
      if (idx !== -1 && data?.[0]) {
        tasks.value[idx] = data[0];
      }
      showTaskModal.value = false;
      triggerToast('Post-it mis à jour.');
    } else {
      const { data, error } = await supabase
        .from('pole_tasks')
        .insert([{ ...payload, pole: selectedPole.value }])
        .select();

      if (error) throw error;

      if (data?.[0]) {
        const createdTask = data[0];
        tasks.value.push(createdTask);

        if (draftSteps.value.length > 0) {
          const stepsPayload = draftSteps.value.map(s => ({
            task_id: createdTask.id,
            titre: s.titre,
            completed: s.completed
          }));
          const { data: savedSteps } = await supabase.from('pole_task_steps').insert(stepsPayload).select();
          if (savedSteps) steps.value.push(...savedSteps);
        }

        if (draftComments.value.length > 0) {
          const commentsPayload = draftComments.value.map(c => ({
            task_id: createdTask.id,
            auteur: c.auteur,
            commentaire: c.commentaire
          }));
          const { data: savedComments } = await supabase.from('pole_task_comments').insert(commentsPayload).select();
          if (savedComments) comments.value.push(...savedComments);
        }
      }

      showTaskModal.value = false;
      triggerToast('Post-it épinglé avec succès !');
    }
  } catch (err) {
    console.error('Erreur saveTask :', err);
    triggerToast("Erreur lors de l'enregistrement du post-it (vérifiez la colonne due_date).");
  } finally {
    taskSaving.value = false;
  }
};

const deleteTask = async (taskId) => {
  if (!confirm('Supprimer ce post-it ?')) return;
  const { error } = await supabase.from('pole_tasks').delete().eq('id', taskId);
  if (!error) {
    tasks.value = tasks.value.filter(t => t.id !== taskId);
    steps.value = steps.value.filter(s => s.task_id !== taskId);
    comments.value = comments.value.filter(c => c.task_id !== taskId);
    if (editingTask.value?.id === taskId) showTaskModal.value = false;
    triggerToast('Post-it supprimé.');
  }
};

const onDragStart = (event, task) => {
  event.dataTransfer.setData('taskId', task.id.toString());
};

const onDrop = async (event, newStatus) => {
  const taskId = event.dataTransfer.getData('taskId');
  if (!taskId) return;

  const task = tasks.value.find(t => t.id == taskId);
  if (task && task.status !== newStatus) {
    task.status = newStatus;
    await supabase.from('pole_tasks').update({ status: newStatus }).eq('id', taskId);
    triggerToast(`Post-it déplacé vers "${columns.find(c => c.id === newStatus).label}"`);
  }
};

// ================= ÉTAPES DU POST-IT ================= //
const addStep = async () => {
  if (!newStepTitle.value.trim()) return;

  if (!editingTask.value) {
    draftSteps.value.push({
      id: `draft_${Date.now()}_${Math.random()}`,
      titre: newStepTitle.value.trim(),
      completed: false
    });
    newStepTitle.value = '';
    return;
  }

  const { data, error } = await supabase
    .from('pole_task_steps')
    .insert([{
      task_id: editingTask.value.id,
      titre: newStepTitle.value.trim(),
      completed: false
    }])
    .select();

  if (!error && data?.[0]) {
    steps.value.push(data[0]);
    newStepTitle.value = '';
    triggerToast('Étape ajoutée !');
  }
};

const toggleStep = async (step) => {
  step.completed = !step.completed;
  if (editingTask.value) {
    await supabase.from('pole_task_steps').update({ completed: step.completed }).eq('id', step.id);
  }
};

const deleteStep = async (stepId) => {
  if (!editingTask.value) {
    draftSteps.value = draftSteps.value.filter(s => s.id !== stepId);
    return;
  }
  await supabase.from('pole_task_steps').delete().eq('id', stepId);
  steps.value = steps.value.filter(s => s.id !== stepId);
};

// ================= COMMENTAIRES DU POST-IT (AJOUT, MODIFICATION, SUPPRESSION) ================= //
const addComment = async () => {
  if (!newComment.value.trim()) return;

  if (!editingTask.value) {
    draftComments.value.push({
      id: `draft_c_${Date.now()}_${Math.random()}`,
      auteur: userRoleTitle.value,
      commentaire: newComment.value.trim(),
      created_at: new Date().toISOString()
    });
    newComment.value = '';
    return;
  }

  const { data, error } = await supabase
    .from('pole_task_comments')
    .insert([{
      task_id: editingTask.value.id,
      auteur: userRoleTitle.value,
      commentaire: newComment.value.trim()
    }])
    .select();

  if (!error && data?.[0]) {
    comments.value.push(data[0]);
    newComment.value = '';
    triggerToast('Commentaire ajouté.');
  }
};

const startEditComment = (c) => {
  editingCommentId.value = c.id;
  editingCommentText.value = c.commentaire;
};

const cancelEditComment = () => {
  editingCommentId.value = null;
  editingCommentText.value = '';
};

const saveEditedComment = async (c) => {
  const trimmed = editingCommentText.value.trim();
  if (!trimmed) return;

  if (!editingTask.value) {
    c.commentaire = trimmed;
    cancelEditComment();
    return;
  }

  const { error } = await supabase
    .from('pole_task_comments')
    .update({ commentaire: trimmed })
    .eq('id', c.id);

  if (!error) {
    c.commentaire = trimmed;
    cancelEditComment();
    triggerToast('Commentaire modifié.');
  } else {
    triggerToast('Erreur lors de la modification.');
  }
};

const deleteComment = async (commentId) => {
  if (!confirm('Supprimer ce commentaire ?')) return;

  if (!editingTask.value) {
    draftComments.value = draftComments.value.filter(c => c.id !== commentId);
    return;
  }

  const { error } = await supabase.from('pole_task_comments').delete().eq('id', commentId);
  if (!error) {
    comments.value = comments.value.filter(c => c.id !== commentId);
    triggerToast('Commentaire supprimé.');
  } else {
    triggerToast('Erreur lors de la suppression.');
  }
};

// ================= MATÉRIEL, ARBITRAGE & FILTRES PAR COLONNE ================= //
const materialRequests = ref([]);
const showMaterialModal = ref(false);
const materialForm = ref({
  article: '',
  quantite: 1,
  estimated_price: null,
  details: '',
  pole: ''
});

const showEditMaterialModal = ref(false);
const editingMaterialId = ref(null);
const editMaterialForm = ref({
  article: '',
  quantite: 1,
  estimated_price: null,
  details: '',
  pole: ''
});

const showDecisionModal = ref(false);
const decisionTargetItem = ref(null);
const decisionType = ref('logistique');
const decisionForm = ref({
  status: 'valide',
  comment: ''
});

const decisionStatusList = [
  { id: 'en_attente', label: 'En attente', badge: 'bg-amber-100 text-amber-900 border-amber-200' },
  { id: 'valide', label: 'Validé', badge: 'bg-emerald-100 text-emerald-900 border-emerald-200' },
  { id: 'refuse', label: 'Refusé', badge: 'bg-rose-100 text-rose-900 border-rose-200' }
];

const matColFilters = ref({
  pole: '',
  article: '',
  prix: '',
  avis_logistique: '',
  avis_tresorerie: '',
  statut_sponsor: ''
});

const resetMatFilters = () => {
  matColFilters.value = { pole: '', article: '', prix: '', avis_logistique: '', avis_tresorerie: '', statut_sponsor: '' };
};

const filteredMaterialRequests = computed(() => {
  const base = isLogistiqueOrDirection.value
    ? materialRequests.value
    : materialRequests.value.filter(m => m.pole === currentRole.value);

  const f = matColFilters.value;
  return base.filter(item => {
    if (f.pole && !(item.pole || '').toLowerCase().includes(f.pole.toLowerCase())) return false;
    if (f.article) {
      const q = f.article.toLowerCase();
      const matchArt = (item.article || '').toLowerCase().includes(q) ||
                       (item.details || '').toLowerCase().includes(q) ||
                       (item.demandeur || '').toLowerCase().includes(q);
      if (!matchArt) return false;
    }
    if (f.prix) {
      const priceStr = item.statut_sponsor === 'sponsor_trouve' ? '0' : String(item.estimated_price ?? '');
      if (!priceStr.includes(f.prix)) return false;
    }
    if (f.avis_logistique) {
      const st = item.statut_sponsor === 'sponsor_trouve' ? 'sponsorise' : (item.avis_logistique || item.status || 'en_attente');
      if (st !== f.avis_logistique) return false;
    }
    if (f.avis_tresorerie) {
      const st = item.statut_sponsor === 'sponsor_trouve' ? 'sponsorise' : (item.avis_tresorerie || 'en_attente');
      if (st !== f.avis_tresorerie) return false;
    }
    if (f.statut_sponsor) {
      const st = item.demande_sponsor ? (item.statut_sponsor || 'en_attente') : 'non_delegue';
      if (st !== f.statut_sponsor) return false;
    }
    return true;
  });
});

const tresorColFilters = ref({
  pole: '',
  article: '',
  prix: '',
  avis_logistique: '',
  avis_tresorerie: '',
  statut_sponsor: ''
});

const resetTresorFilters = () => {
  tresorColFilters.value = { pole: '', article: '', prix: '', avis_logistique: '', avis_tresorerie: '', statut_sponsor: '' };
};

const filteredTresorerieRequests = computed(() => {
  const f = tresorColFilters.value;
  return materialRequests.value.filter(item => {
    if (f.pole && !(item.pole || '').toLowerCase().includes(f.pole.toLowerCase())) return false;
    if (f.article) {
      const q = f.article.toLowerCase();
      const matchArt = (item.article || '').toLowerCase().includes(q) ||
                       (item.details || '').toLowerCase().includes(q) ||
                       (item.demandeur || '').toLowerCase().includes(q);
      if (!matchArt) return false;
    }
    if (f.prix) {
      const priceStr = item.statut_sponsor === 'sponsor_trouve' ? '0' : String(item.estimated_price ?? '');
      if (!priceStr.includes(f.prix)) return false;
    }
    if (f.avis_logistique) {
      const st = item.statut_sponsor === 'sponsor_trouve' ? 'sponsorise' : (item.avis_logistique || item.status || 'en_attente');
      if (st !== f.avis_logistique) return false;
    }
    if (f.avis_tresorerie) {
      const st = item.statut_sponsor === 'sponsor_trouve' ? 'sponsorise' : (item.avis_tresorerie || 'en_attente');
      if (st !== f.avis_tresorerie) return false;
    }
    if (f.statut_sponsor) {
      const st = item.demande_sponsor ? (item.statut_sponsor || 'en_attente') : 'non_delegue';
      if (st !== f.statut_sponsor) return false;
    }
    return true;
  });
});

const sponsorMaterialRequests = computed(() => {
  return materialRequests.value.filter(m => m.demande_sponsor === true);
});

const sponsorReqColFilters = ref({
  pole: '',
  article: '',
  details: '',
  cout: '',
  statut: ''
});

const resetSponsorReqFilters = () => {
  sponsorReqColFilters.value = { pole: '', article: '', details: '', cout: '', statut: '' };
};

const filteredSponsorMaterialRequests = computed(() => {
  const f = sponsorReqColFilters.value;
  return sponsorMaterialRequests.value.filter(req => {
    if (f.pole && !(req.pole || '').toLowerCase().includes(f.pole.toLowerCase())) return false;
    if (f.article && !(req.article || '').toLowerCase().includes(f.article.toLowerCase())) return false;
    if (f.details && !(req.details || '').toLowerCase().includes(f.details.toLowerCase())) return false;
    if (f.cout) {
      const total = req.estimated_price ? (req.estimated_price * req.quantite).toFixed(2) : '';
      if (!total.includes(f.cout)) return false;
    }
    if (f.statut && req.statut_sponsor !== f.statut) return false;
    return true;
  });
});

const totalEstimatedBudget = computed(() => {
  return materialRequests.value.reduce((acc, item) => {
    if (item.statut_sponsor === 'sponsor_trouve') return acc;
    if (item.estimated_price !== null && item.estimated_price !== undefined) {
      return acc + (Number(item.estimated_price) * (item.quantite || 1));
    }
    return acc;
  }, 0);
});

const budgetSummaryByPole = computed(() => {
  const summary = {};
  allPoles.forEach(p => {
    summary[p.id] = { label: p.label, total: 0, count: 0, validatedTotal: 0 };
  });

  materialRequests.value.forEach(item => {
    const pId = item.pole || 'autre';
    if (!summary[pId]) {
      summary[pId] = { label: pId, total: 0, count: 0, validatedTotal: 0 };
    }
    const isTrouve = item.statut_sponsor === 'sponsor_trouve';
    const cost = (item.estimated_price && !isTrouve) ? Number(item.estimated_price) * (item.quantite || 1) : 0;
    summary[pId].total += cost;
    summary[pId].count += 1;
    if (item.avis_tresorerie === 'valide' && !isTrouve) {
      summary[pId].validatedTotal += cost;
    }
  });

  return Object.values(summary).filter(s => s.count > 0);
});

// ================= ANNUAIRE PROSPECTION SPONSORS & FILTRES PAR COLONNE ================= //
const sponsorProspects = ref([]);
const showProspectModal = ref(false);
const editingProspect = ref(null);

const prospectForm = ref({
  nom_entreprise: '',
  nom_contact: '',
  contact_asso: '',
  telephone: '',
  email: '',
  adresse_postale: '',
  responsable: '',
  statut: 'a_contacter',
  notes: ''
});

const prospectStatusList = [
  { id: 'a_contacter', label: 'À contacter', badge: 'bg-amber-100 text-amber-900 border-amber-200' },
  { id: 'contacte', label: 'Contactée', badge: 'bg-blue-100 text-blue-900 border-blue-200' },
  { id: 'en_negociation', label: 'En négociation', badge: 'bg-purple-100 text-purple-900 border-purple-200' },
  { id: 'signe', label: 'Partenaire confirmé', badge: 'bg-emerald-100 text-emerald-900 border-emerald-200' },
  { id: 'refuse', label: 'Refusé', badge: 'bg-rose-100 text-rose-900 border-rose-200' }
];

const prospectColFilters = ref({
  entreprise: '',
  contact: '',
  contact_asso: '',
  coordonnees: '',
  responsable: '',
  statut: ''
});

const resetProspectFilters = () => {
  prospectColFilters.value = { entreprise: '', contact: '', contact_asso: '', coordonnees: '', responsable: '', statut: '' };
};

const filteredProspects = computed(() => {
  const f = prospectColFilters.value;
  return sponsorProspects.value.filter(item => {
    if (f.entreprise) {
      const q = f.entreprise.toLowerCase();
      if (!(item.nom_entreprise || '').toLowerCase().includes(q) &&
          !(item.adresse_postale || '').toLowerCase().includes(q) &&
          !(item.notes || '').toLowerCase().includes(q)) return false;
    }
    if (f.contact && !(item.nom_contact || '').toLowerCase().includes(f.contact.toLowerCase())) return false;
    if (f.contact_asso && !(item.contact_asso || '').toLowerCase().includes(f.contact_asso.toLowerCase())) return false;
    if (f.coordonnees) {
      const q = f.coordonnees.toLowerCase();
      if (!(item.telephone || '').toLowerCase().includes(q) && !(item.email || '').toLowerCase().includes(q)) return false;
    }
    if (f.responsable && !(item.responsable || '').toLowerCase().includes(f.responsable.toLowerCase())) return false;
    if (f.statut && item.statut !== f.statut) return false;
    return true;
  });
});

// ================= MODALES FAQ & SPONSORS OFFICIELS ================= //
const showFaqModal = ref(false);
const faqForm = ref({ question: '', reponse: '' });

const showSponsorModal = ref(false);
const editingSponsor = ref(null);
const sponsorForm = ref({ nom: '', description: '', logo_url: '', website_url: '' });

const availabilityLabels = {
  jour_j: 'Le jour J (dimanche)',
  veille: 'La veille (samedi)',
  les_deux: 'Tout le week-end',
  avant: 'En amont / Préparation'
};

const poleLabels = {
  direction: 'Direction',
  communication: 'Communication',
  animation: 'Animation',
  parcours: 'Parcours',
  infrastructures: 'Infrastructures',
  dossards: 'Retrait dossards',
  sponsor: 'Sponsors',
  logistique: 'Logistique'
};

// ================= AUTHENTIFICATION & DONNÉES ================= //
const handleLogin = async () => {
  loginError.value = '';
  const { data, error } = await supabase.auth.signInWithPassword({
    email: loginEmail.value.trim(),
    password: loginPassword.value
  });

  if (error) {
    loginError.value = 'Identifiants incorrects ou compte inexistant.';
  } else {
    user.value = data.user;
    loginPassword.value = '';
    showSwitchAccountModal.value = false;
    await fetchProfileAndData();
    triggerToast(`Connecté sous : ${user.value.email}`);
  }
};

const handleLogout = async () => {
  await supabase.auth.signOut();
  user.value = null;
  userProfile.value = null;
  window.location.hash = '';
};

const openSwitchAccount = () => {
  loginEmail.value = '';
  loginPassword.value = '';
  loginError.value = '';
  showSwitchAccountModal.value = true;
};

const fetchProfileAndData = async () => {
  if (!user.value) return;

  if (!directionEmails.includes(user.value.email?.toLowerCase())) {
    const { data: prof } = await supabase
      .from('profiles')
      .select('role')
      .eq('id', user.value.id)
      .maybeSingle();

    if (prof) {
      userProfile.value = prof;
    } else {
      const em = user.value.email.toLowerCase();
      if (em.includes('com')) userProfile.value = { role: 'communication' };
      else if (em.includes('sponsor')) userProfile.value = { role: 'sponsor' };
      else if (em.includes('tresor')) userProfile.value = { role: 'tresorerie' };
      else if (em.includes('logist')) userProfile.value = { role: 'logistique' };
      else if (em.includes('anim')) userProfile.value = { role: 'animation' };
      else if (em.includes('parcours')) userProfile.value = { role: 'parcours' };
    }
  }

  if (accessiblePoles.value.length > 0) {
    selectedPole.value = accessiblePoles.value[0].id;
  }

  currentTab.value = 'poles';
  await loadPermittedData();
};

const loadPermittedData = async () => {
  loadPoleData();
  fetchMaterialRequests();
  fetchNotifications();
  fetchMaterialDiscussions();
  subscribeToNotifications();
  subscribeToMaterialDiscussions();
  if (canAccessTab('documents') || isDirection.value) {
    fetchEventDocuments();
  }
  if (canAccessTab('factures_docs') === true) {
    fetchFinancialDocuments();
  }
  if (isDirection.value) {
    fetchProgramAndSettings();
    fetchVillageItems();
    const { data: spData } = await supabase.from('sponsors').select('*').order('id', { ascending: true });
    if (spData) sponsors.value = spData;
  }
  if (canAccessTab('mur_messages')) {
  fetchWallMessages();
}
  if (canAccessTab('annuaire_sponsors') || canAccessTab('besoins_sponsors')) {
    fetchSponsorProspects();
  }
  if (canAccessTab('budget_tresorerie')) {
    fetchTreasuryBudgetLines();
  }
  if (canAccessTab('photos') || isDirection.value) {
    fetchEventPhotos();
  }

  if (canAccessTab('messages')) {
    const { data } = await supabase.from('messages').select('*').order('id', { ascending: false });
    if (data) messages.value = data;
  }

  if (canAccessTab('benevoles')) {
    const { data } = await supabase.from('volunteers').select('*').order('id', { ascending: false });
    if (data) volunteers.value = data;
  }

  if (canAccessTab('faq')) {
    const { data } = await supabase.from('faqs').select('*').order('id', { ascending: false });
    if (data) faqs.value = data;
  }

  if (canAccessTab('cagnotte')) {
    const { data } = await supabase.from('fundraising').select('*').eq('id', 1).maybeSingle();
    if (data) {
      fundraisingCurrent.value = data.current_amount;
      fundraisingGoal.value = data.goal_amount;
      fundraisingParticipants.value = data.participants_count || 0;
    }
  }
};

const loadPoleData = async () => {
  const { data: tasksData } = await supabase.from('pole_tasks').select('*').order('id', { ascending: true });
  if (tasksData) tasks.value = tasksData;

  const { data: stepsData } = await supabase.from('pole_task_steps').select('*').order('id', { ascending: true });
  if (stepsData) steps.value = stepsData;

  const { data: commentsData } = await supabase.from('pole_task_comments').select('*').order('created_at', { ascending: true });
  if (commentsData) comments.value = commentsData;
};
// ================= GESTION MUR DE MESSAGES (MODÉRATION) ================= //
const wallMessages = ref([]);
const audioUrls = ref({});
const pendingWallMessagesCount = computed(() =>
  wallMessages.value.filter(m => !m.approved).length
);
const recipientLabels = {
  participants: 'Aux participants',
  france_alzheimer: 'France Alzheimer 37',
  pas_doubli: "Pas d'Oubli"
};

const fetchWallMessages = async () => {
  const { data, error } = await supabase
    .from('support_messages')
    .select('*')
    .order('created_at', { ascending: false });

  if (error) {
    console.error('Erreur chargement mur de messages :', error);
    return;
  }

  wallMessages.value = data || [];

  // Génère les URLs pour les messages audio
  for (const msg of wallMessages.value) {
    if (msg.audio_path && !audioUrls.value[msg.id]) {
      const { data: signed } = await supabase.storage
        .from('audio-messages')
        .createSignedUrl(msg.audio_path, 3600);

      if (signed?.signedUrl) {
        audioUrls.value[msg.id] = signed.signedUrl;
      }
    }
  }
};

const deleteWallMessage = async (id, audioPath) => {
  if (!confirm('Supprimer ce message définitivement ?')) return;

  if (audioPath) {
    await supabase.storage.from('audio-messages').remove([audioPath]);
  }

  const { error } = await supabase
    .from('support_messages')
    .delete()
    .eq('id', id);

  if (error) {
    console.error('Erreur suppression message :', error);
    return;
  }

  wallMessages.value = wallMessages.value.filter((m) => m.id !== id);
};

// ================= GESTION DES DOCUMENTS OFFICIELS (RÈGLEMENT, DROIT IMAGE...) ================= //
const eventDocuments = ref([]);
const uploadingDocFile = ref(false);
const savingDocument = ref(false);

const docForm = ref({
  title: '',
  category: 'reglement',
  description: '',
  file_url: '',
  external_url: ''
});

const docCategories = [
  { id: 'reglement', label: 'Règlement de course' },
  { id: 'droit_image', label: 'Droit à l’image' },
  { id: 'autorisation', label: 'Autorisation / Certificat' },
  { id: 'autre', label: 'Autre document' }
];

const fetchEventDocuments = async () => {
  const { data } = await supabase
    .from('event_documents')
    .select('*')
    .order('sort_order', { ascending: true })
    .order('id', { ascending: true });
  if (data) eventDocuments.value = data;
};

const handleDocFileUpload = async (event) => {
  const file = event.target.files?.[0];
  if (!file) return;

  uploadingDocFile.value = true;
  try {
    const ext = file.name.split('.').pop();
    const fileName = `${Date.now()}_${Math.random().toString(36).substring(2, 8)}.${ext}`;

    const { error: uploadError } = await supabase.storage
      .from('event-documents')
      .upload(fileName, file);

    if (uploadError) throw uploadError;

    const { data: pubData } = supabase.storage
      .from('event-documents')
      .getPublicUrl(fileName);

    docForm.value.file_url = pubData.publicUrl;
    if (!docForm.value.title.trim()) {
      docForm.value.title = file.name.replace(/\.[^/.]+$/, '');
    }
    triggerToast('Fichier importé !');
  } catch (err) {
    console.error('Erreur upload document :', err);
    triggerToast("Erreur lors de l'import du fichier (vérifiez le bucket 'event-documents').");
  } finally {
    uploadingDocFile.value = false;
  }
};

const addEventDocument = async () => {
  if (!docForm.value.title.trim()) {
    triggerToast('Le titre du document est obligatoire.');
    return;
  }

  savingDocument.value = true;
  try {
    const payload = {
      title: docForm.value.title.trim(),
      category: docForm.value.category,
      description: docForm.value.description.trim() || null,
      file_url: docForm.value.file_url.trim() || null,
      external_url: docForm.value.external_url.trim() || null,
      sort_order: eventDocuments.value.length + 1
    };

    const { data, error } = await supabase
      .from('event_documents')
      .insert([payload])
      .select();

    if (error) throw error;

    if (data?.[0]) {
      eventDocuments.value.push(data[0]);
    }
    docForm.value = { title: '', category: 'reglement', description: '', file_url: '', external_url: '' };
    triggerToast('Document ajouté sur le site !');
  } catch (err) {
    console.error('Erreur ajout document :', err);
    triggerToast("Erreur lors de l'ajout du document.");
  } finally {
    savingDocument.value = false;
  }
};

const deleteEventDocument = async (doc) => {
  if (!confirm(`Supprimer le document « ${doc.title} » ?`)) return;

  const { error } = await supabase.from('event_documents').delete().eq('id', doc.id);
  if (!error) {
    const pathPart = doc.file_url?.split('/event-documents/')[1];
    if (pathPart) {
      await supabase.storage.from('event-documents').remove([pathPart]);
    }
    eventDocuments.value = eventDocuments.value.filter(d => d.id !== doc.id);
    triggerToast('Document supprimé.');
  }
};

// ================= GESTION MATÉRIEL, ARBITRAGE & DÉLÉGATION ================= //
const fetchMaterialRequests = async () => {
  const { data } = await supabase
    .from('material_requests')
    .select('*')
    .order('created_at', { ascending: false });
  if (data) materialRequests.value = data;
};

const openMaterialRequestModal = () => {
  materialForm.value = {
    article: '',
    quantite: 1,
    estimated_price: null,
    details: '',
    pole: isDirection.value ? selectedPole.value : currentRole.value
  };
  showMaterialModal.value = true;
};

const submitMaterialRequest = async () => {
  if (!materialForm.value.article || materialForm.value.quantite < 1) {
    triggerToast('Veuillez renseigner un article et une quantité valide.');
    return;
  }

  if (!materialForm.value.details || !materialForm.value.details.trim()) {
    triggerToast('La justification du besoin est obligatoire !');
    return;
  }

  const payload = {
    pole: materialForm.value.pole || currentRole.value,
    demandeur: userRoleTitle.value,
    article: materialForm.value.article.trim(),
    quantite: materialForm.value.quantite,
    estimated_price: (materialForm.value.estimated_price !== null && materialForm.value.estimated_price !== '') 
      ? Number(materialForm.value.estimated_price) 
      : null,
    details: materialForm.value.details.trim(),
    status: 'en_attente',
    avis_logistique: 'en_attente',
    avis_tresorerie: 'en_attente',
    demande_sponsor: false,
    statut_sponsor: 'non_demande'
  };

  const { data, error } = await supabase.from('material_requests').insert([payload]).select();
  if (!error && data) {
    materialRequests.value.unshift(data[0]);
    showMaterialModal.value = false;
    triggerToast('Demande enregistrée avec succès !');
  } else if (error) {
    triggerToast("Erreur lors de l'envoi de la demande.");
    console.error(error);
  }
};

const askSponsorsForMaterial = async (item) => {
  if (!canDelegateToSponsors.value) {
    triggerToast('Seule la logistique, la trésorerie ou la direction peuvent déléguer.');
    return;
  }

  if (item.demande_sponsor && item.statut_sponsor !== 'non_finance' && item.statut_sponsor !== 'refuse') {
    triggerToast('Déjà transmis au pôle sponsors.');
    return;
  }

  const { error } = await supabase
    .from('material_requests')
    .update({ demande_sponsor: true, statut_sponsor: 'en_attente' })
    .eq('id', item.id);

  if (!error) {
    item.demande_sponsor = true;
    item.statut_sponsor = 'en_attente';
    triggerToast('Besoin transmis au Pôle Sponsors !');
  } else {
    triggerToast('Erreur lors de la transmission.');
  }
};

const handleSponsorResponse = async (item, decision) => {
  if (decision === 'refuse') {
    const { error } = await supabase
      .from('material_requests')
      .update({ statut_sponsor: 'refuse' })
      .eq('id', item.id);

    if (!error) {
      item.statut_sponsor = 'refuse';
      triggerToast('Demande refusée par le pôle sponsors.');
    }
    return;
  }

  if (decision === 'accepte_recherche') {
    const taskTitle = `Recherche sponsor : ${item.article} (x${item.quantite})`;
    const taskDesc = `Matériel : ${item.article} (x${item.quantite}) demandé par ${item.pole}.\nJustification : ${item.details}\nPrix estimé : ${item.estimated_price ? `${item.estimated_price} €/u` : 'Inconnu'}`;

    const taskPayload = {
      pole: 'sponsor',
      titre: taskTitle,
      description: taskDesc,
      status: 'a_faire',
      assigne_a: 'Équipe Sponsors',
      border_color: 'border-amber-500'
    };

    const { data: createdTask, error: taskError } = await supabase
      .from('pole_tasks')
      .insert([taskPayload])
      .select();

    if (taskError) {
      triggerToast('Erreur lors de la création du post-it.');
      return;
    }

    const { error: reqError } = await supabase
      .from('material_requests')
      .update({ statut_sponsor: 'en_recherche' })
      .eq('id', item.id);

    if (!reqError) {
      item.statut_sponsor = 'en_recherche';
      if (createdTask && createdTask.length > 0) {
        tasks.value.push(createdTask[0]);
      }
      triggerToast('Recherche acceptée ! Post-it créé dans "À faire".');
    }
    return;
  }

  if (decision === 'trouve') {
    const { error } = await supabase
      .from('material_requests')
      .update({
        statut_sponsor: 'sponsor_trouve',
        avis_logistique: 'pris_en_charge',
        avis_tresorerie: 'pris_en_charge'
      })
      .eq('id', item.id);

    if (!error) {
      item.statut_sponsor = 'sponsor_trouve';
      item.avis_logistique = 'pris_en_charge';
      item.avis_tresorerie = 'pris_en_charge';
      triggerToast('Sponsor validé ! Matériel financé à 0 €.');
    } else {
      triggerToast('Erreur lors de la validation.');
    }
    return;
  }

  if (decision === 'abandon') {
    if (!confirm("Déclarer que ce matériel n'a pas pu être sponsorisé ? La logistique et la trésorerie devront reprendre la main et valider l'achat.")) {
      return;
    }

    const { error } = await supabase
      .from('material_requests')
      .update({
        statut_sponsor: 'non_finance',
        avis_logistique: 'en_attente',
        avis_tresorerie: 'en_attente'
      })
      .eq('id', item.id);

    if (!error) {
      item.statut_sponsor = 'non_finance';
      item.avis_logistique = 'en_attente';
      item.avis_tresorerie = 'en_attente';
      triggerToast('Marqué non sponsorisé. Renvoi à la logistique et trésorerie.');
    } else {
      triggerToast('Erreur lors de la mise à jour.');
    }
  }
};

const openEditMaterialModal = (item) => {
  editingMaterialId.value = item.id;
  editMaterialForm.value = {
    pole: item.pole,
    article: item.article,
    quantite: item.quantite || 1,
    estimated_price: item.estimated_price !== null && item.estimated_price !== undefined ? item.estimated_price : null,
    details: item.details || ''
  };
  showEditMaterialModal.value = true;
};

const saveEditedMaterial = async () => {
  if (!editMaterialForm.value.article || editMaterialForm.value.quantite < 1) {
    triggerToast('Article et quantité valides requis.');
    return;
  }

  if (!editMaterialForm.value.details || !editMaterialForm.value.details.trim()) {
    triggerToast('La justification du besoin est obligatoire !');
    return;
  }

  const payload = {
    pole: editMaterialForm.value.pole,
    article: editMaterialForm.value.article.trim(),
    quantite: Number(editMaterialForm.value.quantite),
    estimated_price: (editMaterialForm.value.estimated_price !== null && editMaterialForm.value.estimated_price !== '')
      ? Number(editMaterialForm.value.estimated_price)
      : null,
    details: editMaterialForm.value.details.trim()
  };

  const { error } = await supabase
    .from('material_requests')
    .update(payload)
    .eq('id', editingMaterialId.value);

  if (!error) {
    const idx = materialRequests.value.findIndex(m => m.id === editingMaterialId.value);
    if (idx !== -1) {
      materialRequests.value[idx] = { ...materialRequests.value[idx], ...payload };
    }
    showEditMaterialModal.value = false;
    triggerToast('Demande mise à jour avec succès !');
  } else {
    triggerToast('Erreur lors de la mise à jour.');
    console.error(error);
  }
};

const openDecisionModal = (item, type) => {
  if (item.statut_sponsor === 'sponsor_trouve') {
    triggerToast('Ce besoin est pris en charge par un sponsor (aucun arbitrage requis).');
    return;
  }

  decisionTargetItem.value = item;
  decisionType.value = type;

  if (type === 'logistique') {
    decisionForm.value = {
      status: item.avis_logistique || item.status || 'valide',
      comment: item.reponse_logistique || ''
    };
  } else {
    decisionForm.value = {
      status: item.avis_tresorerie || 'valide',
      comment: item.reponse_tresorerie || ''
    };
  }

  showDecisionModal.value = true;
};

const saveDecision = async () => {
  if (!decisionTargetItem.value) return;

  if (decisionForm.value.status === 'refuse' && (!decisionForm.value.comment || !decisionForm.value.comment.trim())) {
    triggerToast('Veuillez justifier obligatoirement le refus.');
    return;
  }

  const commentText = decisionForm.value.comment ? decisionForm.value.comment.trim() : '';
  const channel = decisionType.value; // 'logistique' ou 'tresorerie'
  const updatePayload = {};

  if (channel === 'logistique') {
    updatePayload.avis_logistique = decisionForm.value.status;
    updatePayload.status = decisionForm.value.status;
    updatePayload.reponse_logistique = commentText || null;
  } else {
    updatePayload.avis_tresorerie = decisionForm.value.status;
    updatePayload.reponse_tresorerie = commentText || null;
  }

  const { error } = await supabase
    .from('material_requests')
    .update(updatePayload)
    .eq('id', decisionTargetItem.value.id);

  if (!error) {
    Object.assign(decisionTargetItem.value, updatePayload);

    if (commentText) {
      const statusLabel = decisionStatusList.find(s => s.id === decisionForm.value.status)?.label || decisionForm.value.status;
      const formattedMsg = `[Avis ${statusLabel}] ${commentText}`;

      const { data: insertedMsg } = await supabase
        .from('material_request_discussions')
        .insert([{
          request_id: decisionTargetItem.value.id,
          channel,
          sender_role: currentRole.value || channel,
          sender_label: userRoleTitle.value,
          message: formattedMsg
        }])
        .select();

      if (insertedMsg?.[0] && !materialDiscussions.value.some(m => m.id === insertedMsg[0].id)) {
        materialDiscussions.value.push(insertedMsg[0]);
      }

      const targetPoles = [...new Set(['direction', decisionTargetItem.value.pole].filter(Boolean))];
      const notifRows = targetPoles.map(p => ({
        target_pole: p,
        title: `Commentaire ${channel === 'logistique' ? 'Logistique' : 'Trésorerie'} (${statusLabel}) — ${decisionTargetItem.value.article}`,
        message: `${userRoleTitle.value} : « ${commentText} »`,
        related_tab: 'materiel',
        read: false
      }));

      await supabase.from('notifications').insert(notifRows);
    }

    showDecisionModal.value = false;
    triggerToast(`Avis ${channel === 'logistique' ? 'logistique' : 'trésorerie'} enregistré !`);
  } else {
    triggerToast('Erreur lors de la mise à jour.');
    console.error(error);
  }
};

const deleteMaterialRequest = async (id) => {
  if (!confirm('Supprimer définitivement cette demande ?')) return;
  const { error } = await supabase
    .from('material_requests')
    .delete()
    .eq('id', id);

  if (!error) {
    materialRequests.value = materialRequests.value.filter(m => m.id !== id);
    triggerToast('Demande supprimée.');
  }
};

// ================= GESTION ANNUAIRE PROSPECTION ================= //
const fetchSponsorProspects = async () => {
  const { data, error } = await supabase
    .from('sponsor_prospects')
    .select('*')
    .order('created_at', { ascending: false });
  if (data && !error) sponsorProspects.value = data;
};

const openCreateProspect = () => {
  editingProspect.value = null;
  prospectForm.value = {
    nom_entreprise: '',
    nom_contact: '',
    contact_asso: '',
    telephone: '',
    email: '',
    adresse_postale: '',
    responsable: userRoleTitle.value,
    statut: 'a_contacter',
    notes: ''
  };
  showProspectModal.value = true;
};

const openEditProspect = (item) => {
  editingProspect.value = item;
  prospectForm.value = {
    nom_entreprise: item.nom_entreprise || '',
    nom_contact: item.nom_contact || '',
    contact_asso: item.contact_asso || '',
    telephone: item.telephone || '',
    email: item.email || '',
    adresse_postale: item.adresse_postale || '',
    responsable: item.responsable || '',
    statut: item.statut || 'a_contacter',
    notes: item.notes || ''
  };
  showProspectModal.value = true;
};

const saveProspect = async () => {
  if (!prospectForm.value.nom_entreprise || !prospectForm.value.nom_entreprise.trim()) {
    triggerToast("Le nom de l'entreprise est obligatoire.");
    return;
  }

  const payload = {
    nom_entreprise: prospectForm.value.nom_entreprise.trim(),
    nom_contact: prospectForm.value.nom_contact?.trim() || null,
    contact_asso: prospectForm.value.contact_asso?.trim() || null,
    telephone: prospectForm.value.telephone?.trim() || null,
    email: prospectForm.value.email?.trim() || null,
    adresse_postale: prospectForm.value.adresse_postale?.trim() || null,
    responsable: prospectForm.value.responsable?.trim() || null,
    statut: prospectForm.value.statut,
    notes: prospectForm.value.notes?.trim() || null
  };

  if (editingProspect.value) {
    const { error } = await supabase
      .from('sponsor_prospects')
      .update(payload)
      .eq('id', editingProspect.value.id);

    if (!error) {
      const idx = sponsorProspects.value.findIndex(p => p.id === editingProspect.value.id);
      if (idx !== -1) sponsorProspects.value[idx] = { ...sponsorProspects.value[idx], ...payload };
      showProspectModal.value = false;
      triggerToast('Entreprise mise à jour !');
    } else {
      triggerToast('Erreur lors de la mise à jour.');
    }
  } else {
    const { data, error } = await supabase
      .from('sponsor_prospects')
      .insert([payload])
      .select();

    if (!error && data) {
      sponsorProspects.value.unshift(data[0]);
      showProspectModal.value = false;
      triggerToast("Entreprise ajoutée à l'annuaire !");
    } else {
      triggerToast("Erreur lors de l'ajout.");
    }
  }
};

const deleteProspect = async (id) => {
  if (!confirm("Supprimer définitivement ce contact d'entreprise ?")) return;
  const { error } = await supabase.from('sponsor_prospects').delete().eq('id', id);
  if (!error) {
    sponsorProspects.value = sponsorProspects.value.filter(p => p.id !== id);
    triggerToast('Contact supprimé.');
  }
};

// ================= EXPORTS EXCEL ================= //
const exportToExcel = (type = 'logistique') => {
  let csvContent = '\uFEFF';
  let filename = '';

  if (type === 'logistique') {
    filename = `demandes_materiel_logistique_${new Date().toISOString().slice(0, 10)}.csv`;
    csvContent += 'Pôle;Article / Commande;Quantité;Justification du Besoin;Demandeur;Prix Estimé Unitaire (€);Total Estimé (€);Avis Logistique;Motif Logistique;Avis Trésorerie;Statut Sponsor;Date\n';

    filteredMaterialRequests.value.forEach(req => {
      const pole = `"${(req.pole || '').replace(/"/g, '""')}"`;
      const article = `"${(req.article || '').replace(/"/g, '""')}"`;
      const qte = req.quantite || 1;
      const details = `"${(req.details || '').replace(/"/g, '""')}"`;
      const demandeur = `"${(req.demandeur || '').replace(/"/g, '""')}"`;
      const prix = req.estimated_price ? Number(req.estimated_price).toFixed(2).replace('.', ',') : '';
      const total = req.estimated_price ? (Number(req.estimated_price) * qte).toFixed(2).replace('.', ',') : '';
      const avisLog = `"${(req.statut_sponsor === 'sponsor_trouve' ? 'Sponsorisé (0 €)' : (decisionStatusList.find(s => s.id === (req.avis_logistique || req.status))?.label || '')).replace(/"/g, '""')}"`;
      const motifLog = `"${(req.reponse_logistique || '').replace(/"/g, '""')}"`;
      const avisTresor = `"${(req.statut_sponsor === 'sponsor_trouve' ? 'Sponsorisé (0 €)' : (decisionStatusList.find(s => s.id === req.avis_tresorerie)?.label || 'En attente')).replace(/"/g, '""')}"`;
      const statutSponsor = req.demande_sponsor ? (req.statut_sponsor === 'sponsor_trouve' ? 'Sponsorisé (Validé)' : (req.statut_sponsor === 'en_recherche' ? 'Recherche en cours' : (req.statut_sponsor === 'non_finance' ? 'Non sponsorisé' : (req.statut_sponsor === 'refuse' ? 'Refusé Sponsor' : 'En attente')))) : 'Non délégué';
      const date = req.created_at ? new Date(req.created_at).toLocaleDateString('fr-FR') : '';

      csvContent += `${pole};${article};${qte};${details};${demandeur};${prix};${total};${avisLog};${motifLog};${avisTresor};${statutSponsor};${date}\n`;
    });
  } else if (type === 'tresorerie') {
    filename = `budget_materiel_tresorerie_${new Date().toISOString().slice(0, 10)}.csv`;
    csvContent += 'Pôle;Article;Quantité;Prix Unitaire (€);Montant Total Estimé (€);Avis Trésorerie;Justification Trésorerie;Avis Logistique;Statut Sponsor;Demandeur;Date\n';

    filteredTresorerieRequests.value.forEach(req => {
      const pole = `"${(req.pole || '').replace(/"/g, '""')}"`;
      const article = `"${(req.article || '').replace(/"/g, '""')}"`;
      const qte = req.quantite || 1;
      const isSponsored = req.statut_sponsor === 'sponsor_trouve';
      const prix = isSponsored ? '0,00' : (req.estimated_price ? Number(req.estimated_price).toFixed(2).replace('.', ',') : '0,00');
      const total = isSponsored ? '0,00' : (req.estimated_price ? (Number(req.estimated_price) * qte).toFixed(2).replace('.', ',') : '0,00');
      const avisTresor = `"${(isSponsored ? 'Sponsorisé (0 €)' : (decisionStatusList.find(s => s.id === req.avis_tresorerie)?.label || 'En attente')).replace(/"/g, '""')}"`;
      const motifTresor = `"${(req.reponse_tresorerie || '').replace(/"/g, '""')}"`;
      const avisLog = `"${(isSponsored ? 'Sponsorisé (0 €)' : (decisionStatusList.find(s => s.id === (req.avis_logistique || req.status))?.label || '')).replace(/"/g, '""')}"`;
      const statutSponsor = req.demande_sponsor ? (req.statut_sponsor === 'sponsor_trouve' ? 'Sponsorisé' : (req.statut_sponsor === 'en_recherche' ? 'En recherche' : (req.statut_sponsor === 'non_finance' ? 'Non sponsorisé' : req.statut_sponsor))) : 'Non';
      const demandeur = `"${(req.demandeur || '').replace(/"/g, '""')}"`;
      const date = req.created_at ? new Date(req.created_at).toLocaleDateString('fr-FR') : '';

      csvContent += `${pole};${article};${qte};${prix};${total};${avisTresor};${motifTresor};${avisLog};${statutSponsor};${demandeur};${date}\n`;
    });
  } else if (type === 'sponsor_besoins') {
    filename = `suivi_materiel_sponsoring_${new Date().toISOString().slice(0, 10)}.csv`;
    csvContent += 'Pôle Demandeur;Matériel;Quantité;Coût Indicatif Unitaire (€);Coût Total Économisé (€);Justification;Statut Sponsoring;Date Demande\n';

    filteredSponsorMaterialRequests.value.forEach(req => {
      const pole = `"${(req.pole || '').replace(/"/g, '""')}"`;
      const article = `"${(req.article || '').replace(/"/g, '""')}"`;
      const qte = req.quantite || 1;
      const prix = req.estimated_price ? Number(req.estimated_price).toFixed(2).replace('.', ',') : '';
      const total = req.estimated_price ? (Number(req.estimated_price) * qte).toFixed(2).replace('.', ',') : '';
      const details = `"${(req.details || '').replace(/"/g, '""')}"`;
      const statut = req.statut_sponsor === 'sponsor_trouve' ? 'Sponsor trouvé (Validé)' : (req.statut_sponsor === 'en_recherche' ? 'Recherche en cours' : (req.statut_sponsor === 'non_finance' ? 'Non sponsorisé (Abandonné)' : (req.statut_sponsor === 'refuse' ? 'Refusé' : 'Nouveau besoin')));
      const date = req.created_at ? new Date(req.created_at).toLocaleDateString('fr-FR') : '';

      csvContent += `${pole};${article};${qte};${prix};${total};${details};"${statut}";${date}\n`;
    });
  }

  const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.setAttribute('download', filename);
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  triggerToast('Export Excel téléchargé !');
};

// ================= ACTIONS MESSAGES / BÉNÉVOLES / FAQ / SPONSORS / CAGNOTTE ================= //
const selectMsg = async (msg) => {
  selectedMessage.value = msg;
  if (!msg.read) {
    msg.read = true;
    await supabase.from('messages').update({ read: true }).eq('id', msg.id);
  }
};

const deleteMsg = async (id) => {
  await supabase.from('messages').delete().eq('id', id);
  messages.value = messages.value.filter(m => m.id !== id);
  if (selectedMessage.value?.id === id) selectedMessage.value = null;
  triggerToast('Message supprimé.');
};

const openFaqModalFromMessage = (msg) => {
  faqForm.value = { question: msg.message, reponse: '' };
  showFaqModal.value = true;
};

const openManualFaqModal = () => {
  faqForm.value = { question: '', reponse: '' };
  showFaqModal.value = true;
};

const handleSaveFaq = async () => {
  if (!faqForm.value.question || !faqForm.value.reponse) return;
  const { data, error } = await supabase.from('faqs').insert([faqForm.value]).select();
  if (!error && data) {
    faqs.value.unshift(data[0]);
    showFaqModal.value = false;
    faqForm.value = { question: '', reponse: '' };
    triggerToast('Question publiée sur la FAQ !');
  }
};

const deleteFaq = async (id) => {
  await supabase.from('faqs').delete().eq('id', id);
  faqs.value = faqs.value.filter(f => f.id !== id);
  triggerToast('Question supprimée.');
};

const deleteVolunteer = async (id) => {
  await supabase.from('volunteers').delete().eq('id', id);
  volunteers.value = volunteers.value.filter(v => v.id !== id);
  triggerToast('Candidature retirée.');
};

const openCreateSponsor = () => {
  editingSponsor.value = null;
  sponsorForm.value = { nom: '', description: '', logo_url: '', website_url: '' };
  showSponsorModal.value = true;
};

const openEditSponsor = (s) => {
  editingSponsor.value = s;
  sponsorForm.value = {
    nom: s.nom,
    description: s.description || '',
    logo_url: s.logo_url || '',
    website_url: s.website_url || ''
  };
  showSponsorModal.value = true;
};

const handleSaveSponsor = async () => {
  if (!sponsorForm.value.nom || !sponsorForm.value.nom.trim()) {
    triggerToast('Le nom du partenaire est obligatoire.');
    return;
  }

  const payload = {
    nom: sponsorForm.value.nom.trim(),
    description: sponsorForm.value.description ? sponsorForm.value.description.trim() : null,
    logo_url: sponsorForm.value.logo_url ? sponsorForm.value.logo_url.trim() : null,
    website_url: sponsorForm.value.website_url ? sponsorForm.value.website_url.trim() : null
  };

  try {
    if (editingSponsor.value) {
      const { data, error } = await supabase
        .from('sponsors')
        .update(payload)
        .eq('id', editingSponsor.value.id)
        .select();

      if (error) throw error;

      const idx = sponsors.value.findIndex(s => s.id === editingSponsor.value.id);
      if (idx !== -1 && data && data.length > 0) {
        sponsors.value[idx] = data[0];
      }
      showSponsorModal.value = false;
      triggerToast('Sponsor mis à jour.');
    } else {
      const { data, error } = await supabase
        .from('sponsors')
        .insert([payload])
        .select();

      if (error) throw error;

      if (data && data.length > 0) {
        sponsors.value.push(data[0]);
      }
      showSponsorModal.value = false;
      triggerToast('Sponsor officiel ajouté.');
    }
  } catch (err) {
    console.error('Erreur Supabase sponsors :', err);
    triggerToast(`Erreur : ${err.message || "Impossible d'enregistrer le sponsor"}`);
  }
};

const deleteSponsor = async (id) => {
  const { error } = await supabase.from('sponsors').delete().eq('id', id);
  if (!error) {
    sponsors.value = sponsors.value.filter(s => s.id !== id);
    triggerToast('Sponsor supprimé.');
  }
};

const handleSaveFundraising = async () => {
  updatingFundraising.value = true;
  const { error } = await supabase
    .from('fundraising')
    .update({
      current_amount: Number(fundraisingCurrent.value) || 0,
      goal_amount: Number(fundraisingGoal.value) || 5000,
      participants_count: Number(fundraisingParticipants.value) || 0,
      updated_at: new Date().toISOString()
    })
    .eq('id', 1);

  updatingFundraising.value = false;
  if (!error) triggerToast('Cagnotte et inscrits mis à jour en direct !');
};

// ================= GESTION PROGRAMME & LIEN HELLOASSO (GESTION SITE) ================= //
const programItems = ref([]);
const programPeriodFilter = ref('matin');
const showProgramModal = ref(false);
const editingProgramItem = ref(null);
const helloAssoSetting = ref('https://www.helloasso.com/associations/pas-d-oubli');

const programForm = ref({
  periode: 'matin',
  time_label: '',
  tag: '',
  title: '',
  description: ''
});

const fetchProgramAndSettings = async () => {
  const { data: progData } = await supabase
    .from('program_schedule')
    .select('*')
    .order('sort_order', { ascending: true })
    .order('id', { ascending: true });
  if (progData) programItems.value = progData;

  const { data: settingData } = await supabase
    .from('site_settings')
    .select('value')
    .eq('key', 'helloasso_url')
    .maybeSingle();
  if (settingData?.value) helloAssoSetting.value = settingData.value;
};

const filteredProgramItems = computed(() => {
  return programItems.value
    .filter(p => p.periode === programPeriodFilter.value)
    .sort((a, b) => (a.sort_order ?? 0) - (b.sort_order ?? 0));
});

const saveHelloAssoUrl = async () => {
  const { error } = await supabase
    .from('site_settings')
    .upsert({ key: 'helloasso_url', value: helloAssoSetting.value.trim() });
  if (!error) triggerToast('Lien HelloAsso mis à jour sur le site !');
};

const openCreateProgram = () => {
  editingProgramItem.value = null;
  programForm.value = {
    periode: programPeriodFilter.value,
    time_label: '',
    tag: '',
    title: '',
    description: ''
  };
  showProgramModal.value = true;
};

const openEditProgram = (item) => {
  editingProgramItem.value = item;
  programForm.value = {
    periode: item.periode,
    time_label: item.time_label,
    tag: item.tag || '',
    title: item.title,
    description: item.description || ''
  };
  showProgramModal.value = true;
};

const saveProgramItem = async () => {
  if (!programForm.value.time_label.trim() || !programForm.value.title.trim()) {
    triggerToast("L'horaire et l'intitulé sont obligatoires.");
    return;
  }

  const payload = {
    periode: programForm.value.periode,
    time_label: programForm.value.time_label.trim(),
    tag: programForm.value.tag?.trim() || null,
    title: programForm.value.title.trim(),
    description: programForm.value.description?.trim() || null
  };

  if (editingProgramItem.value) {
    const { error } = await supabase
      .from('program_schedule')
      .update(payload)
      .eq('id', editingProgramItem.value.id);

    if (!error) {
      Object.assign(editingProgramItem.value, payload);
      showProgramModal.value = false;
      triggerToast('Horaire mis à jour.');
    }
  } else {
    const maxOrder = filteredProgramItems.value.reduce((max, i) => Math.max(max, i.sort_order || 0), 0);
    const { data, error } = await supabase
      .from('program_schedule')
      .insert([{ ...payload, sort_order: maxOrder + 1 }])
      .select();

    if (!error && data) {
      programItems.value.push(data[0]);
      showProgramModal.value = false;
      triggerToast('Moment ajouté au programme !');
    }
  }
};

const deleteProgramItem = async (id) => {
  if (!confirm('Supprimer cet horaire du programme ?')) return;
  const { error } = await supabase.from('program_schedule').delete().eq('id', id);
  if (!error) {
    programItems.value = programItems.value.filter(p => p.id !== id);
    triggerToast('Horaire supprimé.');
  }
};

const moveProgramItem = async (index, direction) => {
  const list = [...filteredProgramItems.value];
  const targetIndex = index + direction;
  if (targetIndex < 0 || targetIndex >= list.length) return;

  const temp = list[index];
  list[index] = list[targetIndex];
  list[targetIndex] = temp;

  for (let i = 0; i < list.length; i++) {
    list[i].sort_order = i;
    await supabase.from('program_schedule').update({ sort_order: i }).eq('id', list[i].id);
  }
  triggerToast('Ordre du programme mis à jour !');
};

// ================= TABLEAU PRÉVISIONNEL TRÉSORERIE (MODIFIABLE PAR CELLULE) ================= //
const defaultBudgetRows = [
  {
    row_order: 1,
    revenue_label: 'Inscriptions 10 km (80 coureurs × 10 €)',
    revenue_planned: 800,
    revenue_actual: 0,
    expense_label: 'Poste de Secours agréé (DPS Croix-Rouge / PC)',
    expense_planned: 500,
    expense_actual: 0
  },
  {
    row_order: 2,
    revenue_label: 'Inscriptions 6 km course (70 coureurs × 6 €)',
    revenue_planned: 420,
    revenue_actual: 0,
    expense_label: 'Assurance Responsabilité Civile Organisateur',
    expense_planned: 150,
    expense_actual: 0
  },
  {
    row_order: 3,
    revenue_label: 'Inscriptions 6 km marche (50 marcheurs × 6 €)',
    revenue_planned: 300,
    revenue_actual: 0,
    expense_label: 'Dossards indéchirables personnalisés + épingles',
    expense_planned: 100,
    expense_actual: 0
  },
  {
    row_order: 4,
    revenue_label: 'Inscriptions 3 km marche (20 marcheurs × 3 €)',
    revenue_planned: 60,
    revenue_actual: 0,
    expense_label: 'Location du matériel de chronométrie',
    expense_planned: 200,
    expense_actual: 0
  },
  {
    row_order: 5,
    revenue_label: 'Inscriptions 3 km course (30 coureurs × 3 €)',
    revenue_planned: 90,
    revenue_actual: 0,
    expense_label: 'Denrées ravitaillement (eau, fruits, biscuits)',
    expense_planned: 200,
    expense_actual: 0
  },
  {
    row_order: 6,
    revenue_label: 'Buvette solidaire (crêpes, café, gâteaux)',
    revenue_planned: 200,
    revenue_actual: 0,
    expense_label: 'Balisage biodégradable (craie/rubalise) & imprévus',
    expense_planned: 200,
    expense_actual: 0
  },
  {
    row_order: 7,
    revenue_label: 'Sponsoring & Mécénat commerçants locaux (ou équivalent en nature/matériel)',
    revenue_planned: 600,
    revenue_actual: 0,
    expense_label: 'Communication',
    expense_planned: 70,
    expense_actual: 0
  }
];

const budgetRows = ref([]);
const savingBudgetRowId = ref(null);

const fetchTreasuryBudgetLines = async () => {
  try {
    const { data, error } = await supabase
      .from('treasury_budget_lines')
      .select('*')
      .order('row_order', { ascending: true })
      .order('id', { ascending: true });

    if (!error && data && data.length > 0) {
      budgetRows.value = data.map(r => ({
        ...r,
        revenue_planned: Number(r.revenue_planned) || 0,
        revenue_actual: Number(r.revenue_actual) || 0,
        expense_planned: Number(r.expense_planned) || 0,
        expense_actual: Number(r.expense_actual) || 0
      }));
    } else {
      budgetRows.value = defaultBudgetRows.map((r, idx) => ({
        ...r,
        id: `local_${idx + 1}`
      }));
    }
  } catch (e) {
    budgetRows.value = defaultBudgetRows.map((r, idx) => ({
      ...r,
      id: `local_${idx + 1}`
    }));
  }
};

const addBudgetRow = async () => {
  const nextOrder = budgetRows.value.reduce((max, r) => Math.max(max, Number(r.row_order) || 0), 0) + 1;
  const newItem = {
    row_order: nextOrder,
    revenue_label: '',
    revenue_planned: 0,
    revenue_actual: 0,
    expense_label: '',
    expense_planned: 0,
    expense_actual: 0
  };

  const { data, error } = await supabase
    .from('treasury_budget_lines')
    .insert([newItem])
    .select();

  if (!error && data?.[0]) {
    budgetRows.value.push({
      ...data[0],
      revenue_planned: Number(data[0].revenue_planned) || 0,
      revenue_actual: Number(data[0].revenue_actual) || 0,
      expense_planned: Number(data[0].expense_planned) || 0,
      expense_actual: Number(data[0].expense_actual) || 0
    });
    triggerToast('Ligne ajoutée au budget.');
  } else {
    budgetRows.value.push({ ...newItem, id: `local_${Date.now()}` });
  }
};

const removeBudgetRow = async (row) => {
  if (!confirm('Supprimer cette ligne du budget ?')) return;
  if (typeof row.id === 'number') {
    await supabase.from('treasury_budget_lines').delete().eq('id', row.id);
  }
  budgetRows.value = budgetRows.value.filter(r => r.id !== row.id);
  triggerToast('Ligne supprimée.');
};

const saveBudgetCell = async (row) => {
  const payload = {
    revenue_label: row.revenue_label ?? '',
    revenue_planned: Number(row.revenue_planned) || 0,
    revenue_actual: Number(row.revenue_actual) || 0,
    expense_label: row.expense_label ?? '',
    expense_planned: Number(row.expense_planned) || 0,
    expense_actual: Number(row.expense_actual) || 0,
    updated_at: new Date().toISOString()
  };

  savingBudgetRowId.value = row.id;
  try {
    if (typeof row.id === 'number') {
      const { error } = await supabase
        .from('treasury_budget_lines')
        .update(payload)
        .eq('id', row.id);
      if (error) throw error;
    } else {
      const { data, error } = await supabase
        .from('treasury_budget_lines')
        .insert([{ ...payload, row_order: row.row_order || 0 }])
        .select();
      if (!error && data?.[0]) {
        row.id = data[0].id;
      }
    }
  } catch (err) {
    console.error('Erreur sauvegarde cellule budget :', err);
  } finally {
    savingBudgetRowId.value = null;
  }
};

const budgetTotals = computed(() => {
  const revPlanned = budgetRows.value.reduce((s, r) => s + (Number(r.revenue_planned) || 0), 0);
  const revActual = budgetRows.value.reduce((s, r) => s + (Number(r.revenue_actual) || 0), 0);
  const expPlanned = budgetRows.value.reduce((s, r) => s + (Number(r.expense_planned) || 0), 0);
  const expActual = budgetRows.value.reduce((s, r) => s + (Number(r.expense_actual) || 0), 0);

  return {
    revPlanned,
    revActual,
    expPlanned,
    expActual,
    netPlanned: revPlanned - expPlanned,
    netActual: revActual - expActual
  };
});

const exportPrevisionnelExcel = () => {
  let csv = '\uFEFF';
  csv += 'Poste de Recette;Montant prévu (€);Montant réel (€);Poste de Dépense;Dépense prévue (€);Dépense réelle (€)\n';

  budgetRows.value.forEach(r => {
    const revL = `"${(r.revenue_label || '').replace(/"/g, '""')}"`;
    const revP = (Number(r.revenue_planned) || 0).toFixed(2).replace('.', ',');
    const revA = (Number(r.revenue_actual) || 0).toFixed(2).replace('.', ',');
    const expL = `"${(r.expense_label || '').replace(/"/g, '""')}"`;
    const expP = (Number(r.expense_planned) || 0).toFixed(2).replace('.', ',');
    const expA = (Number(r.expense_actual) || 0).toFixed(2).replace('.', ',');
    csv += `${revL};${revP};${revA};${expL};${expP};${expA}\n`;
  });

  csv += `TOTAL RECETTES;${budgetTotals.value.revPlanned.toFixed(2).replace('.', ',')};${budgetTotals.value.revActual.toFixed(2).replace('.', ',')};TOTAL DÉPENSES;${budgetTotals.value.expPlanned.toFixed(2).replace('.', ',')};${budgetTotals.value.expActual.toFixed(2).replace('.', ',')}\n`;
  csv += `BÉNÉFICE NET PRÉVU;;${budgetTotals.value.netPlanned.toFixed(2).replace('.', ',')};BÉNÉFICE NET RÉEL;;${budgetTotals.value.netActual.toFixed(2).replace('.', ',')}\n`;

  const blob = new Blob([csv], { type: 'text/csv;charset=utf-8;' });
  const link = document.createElement('a');
  link.href = URL.createObjectURL(blob);
  link.setAttribute('download', `budget_previsionnel_${new Date().toISOString().slice(0, 10)}.csv`);
  document.body.appendChild(link);
  link.click();
  document.body.removeChild(link);
  triggerToast('Budget prévisionnel exporté !');
};

// ================= GESTION DES PHOTOS (PÔLE ANIMATION) & AFFICHAGE SITE ================= //
const eventPhotos = ref([]);
const showPhotoSection = ref(false);
const uploadingPhotos = ref(false);
const newPhotoCaption = ref('');
const newPhotoCategory = ref('course');
const newPhotoBibs = ref('');
const adminPhotoBibFilter = ref('');

const editingPhoto = ref(null);
const editPhotoForm = ref({ caption: '', category: 'course', bibsText: '' });

const photoCategories = [
  { id: 'course', label: 'Courses & Marches' },
  { id: 'village', label: 'Village Solidaire' },
  { id: 'podium', label: 'Podiums & Arrivées' },
  { id: 'benevoles', label: 'Bénévoles & Coulisses' }
];

const parseBibNumbers = (rawText) => {
  if (!rawText) return [];
  const items = rawText
    .split(/[\s,;/-]+/)
    .map(s => s.trim().replace(/^#/, ''))
    .filter(Boolean);
  return [...new Set(items)];
};

const filteredAdminPhotos = computed(() => {
  const q = adminPhotoBibFilter.value.trim().toLowerCase().replace(/^#/, '');
  if (!q) return eventPhotos.value;
  return eventPhotos.value.filter(p => {
    const bibs = Array.isArray(p.bib_numbers) ? p.bib_numbers : [];
    return bibs.some(b => String(b).toLowerCase().includes(q)) ||
           (p.caption || '').toLowerCase().includes(q);
  });
});

const fetchEventPhotos = async () => {
  const [{ data: photosData }, { data: settingData }] = await Promise.all([
    supabase.from('event_photos').select('*').order('created_at', { ascending: false }),
    supabase.from('site_settings').select('value').eq('key', 'show_photo_section').maybeSingle()
  ]);

  if (photosData) eventPhotos.value = photosData;
  if (settingData) showPhotoSection.value = settingData.value === 'true';
};

const togglePhotoSectionVisibility = async () => {
  const nextVal = !showPhotoSection.value;
  const { error } = await supabase
    .from('site_settings')
    .upsert({ key: 'show_photo_section', value: String(nextVal) });

  if (!error) {
    showPhotoSection.value = nextVal;
    triggerToast(nextVal ? 'Galerie photos affichée sur le site !' : 'Galerie photos masquée du site.');
  }
};

const handlePhotoFilesUpload = async (event) => {
  const files = Array.from(event.target.files || []);
  if (files.length === 0) return;

  uploadingPhotos.value = true;
  let uploadedCount = 0;
  const parsedBibs = parseBibNumbers(newPhotoBibs.value);

  try {
    for (const file of files) {
      const ext = file.name.split('.').pop();
      const fileName = `${Date.now()}_${Math.random().toString(36).substring(2, 8)}.${ext}`;

      const { error: uploadError } = await supabase.storage
        .from('event-photos')
        .upload(fileName, file);

      if (uploadError) throw uploadError;

      const { data: pubData } = supabase.storage
        .from('event-photos')
        .getPublicUrl(fileName);

      const { data: inserted, error: dbError } = await supabase
        .from('event_photos')
        .insert([{
          image_url: pubData.publicUrl,
          caption: newPhotoCaption.value.trim() || null,
          category: newPhotoCategory.value,
          bib_numbers: parsedBibs,
          uploaded_by: userRoleTitle.value
        }])
        .select();

      if (!dbError && inserted?.[0]) {
        eventPhotos.value.unshift(inserted[0]);
        uploadedCount++;
      }
    }

    newPhotoCaption.value = '';
    newPhotoBibs.value = '';
    event.target.value = '';
    if (uploadedCount > 0) {
      triggerToast(`${uploadedCount} photo(s) ajoutée(s) à la galerie !`);
    }
  } catch (err) {
    console.error('Erreur dépôt photo :', err);
    triggerToast("Erreur lors de l'envoi des photos.");
  } finally {
    uploadingPhotos.value = false;
  }
};

const openEditPhoto = (photo) => {
  editingPhoto.value = photo;
  editPhotoForm.value = {
    caption: photo.caption || '',
    category: photo.category || 'course',
    bibsText: Array.isArray(photo.bib_numbers) ? photo.bib_numbers.join(', ') : ''
  };
};

const saveEditedPhoto = async () => {
  if (!editingPhoto.value) return;

  const payload = {
    caption: editPhotoForm.value.caption.trim() || null,
    category: editPhotoForm.value.category,
    bib_numbers: parseBibNumbers(editPhotoForm.value.bibsText)
  };

  const { error } = await supabase
    .from('event_photos')
    .update(payload)
    .eq('id', editingPhoto.value.id);

  if (!error) {
    Object.assign(editingPhoto.value, payload);
    editingPhoto.value = null;
    triggerToast('Dossards et informations mis à jour !');
  } else {
    triggerToast('Erreur lors de la mise à jour.');
  }
};

const deleteEventPhoto = async (photo) => {
  if (!confirm('Supprimer définitivement cette photo de la galerie ?')) return;

  const { error } = await supabase.from('event_photos').delete().eq('id', photo.id);
  if (!error) {
    const pathPart = photo.image_url?.split('/event-photos/')[1];
    if (pathPart) {
      await supabase.storage.from('event-photos').remove([pathPart]);
    }
    eventPhotos.value = eventPhotos.value.filter(p => p.id !== photo.id);
    triggerToast('Photo supprimée.');
  }
};

// ================= GESTION VILLAGE SOLIDAIRE (GESTION SITE) ================= //
const villageItems = ref([]);
const showVillageModal = ref(false);
const editingVillageItem = ref(null);
const uploadingVillageImg = ref(false);

const villageLayoutConfig = ref({
  split: '50-50',
  rightCols: '2',
  spacing: 'normal',
  gapSize: 'normal',
  cardStyle: 'glass',
  theme: 'dark'
});

const villageForm = ref({
  title: '',
  tag: '',
  description: '',
  icon: 'fa-tent',
  image_url: '',
  logo_fit: 'original',
  logo_size: 'md',
  logo_bg: 'white',
  color_theme: 'amber',
  layout_zone: 'auto',
  is_wide: false
});

const villageIconOptions = [
  { id: 'fa-tent', label: 'Stand / Village' },
  { id: 'fa-hand-holding-heart', label: 'Association / Solidarité' },
  { id: 'fa-kit-medical', label: 'Poste de Secours' },
  { id: 'fa-mug-hot', label: 'Buvette / Café' },
  { id: 'fa-utensils', label: 'Restauration' },
  { id: 'fa-puzzle-piece', label: 'Atelier Mémoire / Jeux' },
  { id: 'fa-music', label: 'Animation Musicale' },
  { id: 'fa-ticket', label: 'Tombola / Billetterie' },
  { id: 'fa-camera', label: 'Photocall Souvenir' },
  { id: 'fa-medal', label: 'Podium / Récompenses' },
  { id: 'fa-child-reaching', label: 'Espace Enfants' }
];

const fetchVillageItems = async () => {
  const [{ data, error }, { data: cfgData }] = await Promise.all([
    supabase
      .from('village_activities')
      .select('*')
      .order('sort_order', { ascending: true })
      .order('id', { ascending: true }),
    supabase
      .from('site_settings')
      .select('value')
      .eq('key', 'village_layout_config')
      .maybeSingle()
  ]);

  if (!error && data) {
    villageItems.value = data;
  }
  if (cfgData?.value) {
    try {
      villageLayoutConfig.value = { ...villageLayoutConfig.value, ...JSON.parse(cfgData.value) };
    } catch (e) {}
  }
};

const saveVillageLayoutConfig = async () => {
  const { error } = await supabase
    .from('site_settings')
    .upsert({
      key: 'village_layout_config',
      value: JSON.stringify(villageLayoutConfig.value)
    });

  if (!error) {
    triggerToast('Paramètres visuels du Village Solidaire enregistrés !');
  }
};

const sortedVillageItems = computed(() => {
  return [...villageItems.value].sort((a, b) => (a.sort_order ?? 0) - (b.sort_order ?? 0));
});

const openCreateVillage = () => {
  editingVillageItem.value = null;
  villageForm.value = {
    title: '',
    tag: '',
    description: '',
    icon: 'fa-tent',
    image_url: '',
    logo_fit: 'original',
    logo_size: 'md',
    logo_bg: 'white',
    color_theme: 'amber',
    layout_zone: 'auto',
    is_wide: false
  };
  showVillageModal.value = true;
};

const openEditVillage = (item) => {
  editingVillageItem.value = item;
  villageForm.value = {
    title: item.title,
    tag: item.tag || '',
    description: item.description || '',
    icon: item.icon || 'fa-tent',
    image_url: item.image_url || '',
    logo_fit: item.logo_fit || 'original',
    logo_size: item.logo_size || 'md',
    logo_bg: item.logo_bg || 'white',
    color_theme: item.color_theme || 'amber',
    layout_zone: item.layout_zone || 'auto',
    is_wide: Boolean(item.is_wide)
  };
  showVillageModal.value = true;
};

const handleVillageImageUpload = async (event) => {
  const file = event.target.files?.[0];
  if (!file) return;

  uploadingVillageImg.value = true;
  try {
    const fileExt = file.name.split('.').pop();
    const fileName = `${Date.now()}_${Math.random().toString(36).substring(2, 8)}.${fileExt}`;

    const { error: uploadError } = await supabase.storage
      .from('village-icons')
      .upload(fileName, file);

    if (uploadError) throw uploadError;

    const { data: publicUrlData } = supabase.storage
      .from('village-icons')
      .getPublicUrl(fileName);

    villageForm.value.image_url = publicUrlData.publicUrl;
    triggerToast('Logo / image importé !');
  } catch (err) {
    console.error('Erreur upload image:', err);
    triggerToast("Impossible d'importer le fichier (vérifiez le bucket 'village-icons' ou collez une URL).");
  } finally {
    uploadingVillageImg.value = false;
  }
};

const saveVillageItem = async () => {
  if (!villageForm.value.title.trim()) {
    triggerToast("Le titre du stand ou de l'animation est obligatoire.");
    return;
  }

  const payload = {
    title: villageForm.value.title.trim(),
    tag: villageForm.value.tag?.trim() || null,
    description: villageForm.value.description?.trim() || null,
    icon: villageForm.value.icon || 'fa-tent',
    image_url: villageForm.value.image_url?.trim() || null,
    logo_fit: villageForm.value.logo_fit || 'original',
    logo_size: villageForm.value.logo_size || 'md',
    logo_bg: villageForm.value.logo_bg || 'white',
    color_theme: villageForm.value.color_theme || 'amber',
    layout_zone: villageForm.value.layout_zone || 'auto',
    is_wide: Boolean(villageForm.value.is_wide)
  };

  if (editingVillageItem.value) {
    const { data, error } = await supabase
      .from('village_activities')
      .update(payload)
      .eq('id', editingVillageItem.value.id)
      .select();

    if (error) {
      triggerToast(`Erreur : ${error.message}`);
      return;
    }

    if (data && data.length > 0) {
      Object.assign(editingVillageItem.value, data[0]);
    }
    showVillageModal.value = false;
    triggerToast('Stand / animation mis à jour !');
  } else {
    const maxOrder = sortedVillageItems.value.reduce((max, i) => Math.max(max, i.sort_order || 0), 0);
    const { data, error } = await supabase
      .from('village_activities')
      .insert([{ ...payload, sort_order: maxOrder + 1 }])
      .select();

    if (error) {
      triggerToast(`Erreur lors de l'enregistrement : ${error.message}`);
      return;
    }

    if (data && data.length > 0) {
      villageItems.value.push(data[0]);
      showVillageModal.value = false;
      triggerToast('Ajouté au Village Solidaire !');
    }
  }
};

const deleteVillageItem = async (id) => {
  if (!confirm('Supprimer cet élément du Village Solidaire ?')) return;
  const { error } = await supabase.from('village_activities').delete().eq('id', id);
  if (!error) {
    villageItems.value = villageItems.value.filter(v => v.id !== id);
    triggerToast('Élément supprimé.');
  }
};

const moveVillageItem = async (index, direction) => {
  const list = [...sortedVillageItems.value];
  const targetIndex = index + direction;
  if (targetIndex < 0 || targetIndex >= list.length) return;

  const temp = list[index];
  list[index] = list[targetIndex];
  list[targetIndex] = temp;

  for (let i = 0; i < list.length; i++) {
    list[i].sort_order = i;
    await supabase.from('village_activities').update({ sort_order: i }).eq('id', list[i].id);
  }
  triggerToast('Ordre du Village Solidaire mis à jour !');
};

onMounted(async () => {
  const timeout = setTimeout(() => {
    authLoading.value = false;
  }, 1500);

  try {
    const { data, error } = await supabase.auth.getSession();
    if (error) {
      user.value = null;
    } else {
      user.value = data?.session?.user || null;
    }

    if (user.value) {
      await fetchProfileAndData();
    }
  } catch (err) {
    console.error('Erreur session :', err);
    user.value = null;
  } finally {
    clearTimeout(timeout);
    authLoading.value = false;
  }
});

// ================= NOTIFICATIONS (DIRECTION + PÔLE DEMANDEUR) ================= //
const notifications = ref([]);
const showNotificationsPanel = ref(false);
let notificationsChannel = null;

const myNotifications = computed(() => {
  return notifications.value.filter(n => {
    if (isDirection.value) {
      return n.target_pole === 'direction' || n.target_pole === selectedPole.value;
    }
    return n.target_pole === currentRole.value;
  });
});

const unreadNotificationsCount = computed(() => {
  return myNotifications.value.filter(n => !n.read).length;
});

const requestBrowserNotificationPermission = async () => {
  if (!('Notification' in window)) {
    triggerToast('Votre navigateur ne supporte pas les notifications système.');
    return;
  }
  if (Notification.permission === 'granted') {
    triggerToast('Notifications navigateur déjà activées.');
    return;
  }
  const perm = await Notification.requestPermission();
  if (perm === 'granted') {
    triggerToast('Notifications navigateur activées !');
  } else {
    triggerToast('Autorisation refusée : les notifications restent visibles dans l’appli.');
  }
};

const triggerSystemNotification = (title, body) => {
  if ('Notification' in window && Notification.permission === 'granted') {
    new Notification(title, { body });
  }
};

const fetchNotifications = async () => {
  const { data } = await supabase
    .from('notifications')
    .select('*')
    .order('created_at', { ascending: false })
    .limit(50);
  if (data) notifications.value = data;
};

const subscribeToNotifications = () => {
  if (notificationsChannel) {
    supabase.removeChannel(notificationsChannel);
  }
  notificationsChannel = supabase
    .channel('public:notifications')
    .on(
      'postgres_changes',
      { event: 'INSERT', schema: 'public', table: 'notifications' },
      (payload) => {
        const created = payload.new;
        if (!created) return;
        notifications.value.unshift(created);

        const appliesToMe = isDirection.value
          ? (created.target_pole === 'direction' || created.target_pole === selectedPole.value)
          : created.target_pole === currentRole.value;

        if (appliesToMe) {
          triggerToast(`${created.title} : ${created.message}`);
          triggerSystemNotification(created.title, created.message);
        }
      }
    )
    .subscribe();
};

const markNotificationRead = async (notif) => {
  if (!notif.read) {
    notif.read = true;
    await supabase.from('notifications').update({ read: true }).eq('id', notif.id);
  }
  if (notif.related_tab && canAccessTab(notif.related_tab)) {
    currentTab.value = notif.related_tab;
    showNotificationsPanel.value = false;
  }
};

const markAllNotificationsRead = async () => {
  const unreadIds = myNotifications.value.filter(n => !n.read).map(n => n.id);
  if (unreadIds.length === 0) return;
  myNotifications.value.forEach(n => { n.read = true; });
  await supabase.from('notifications').update({ read: true }).in('id', unreadIds);
};

// ================= SUIVI DE DISCUSSION PAR BESOIN MATÉRIEL ================= //
const materialDiscussions = ref([]);
const showMaterialDiscussionModal = ref(false);
const discussionTargetItem = ref(null);
const activeDiscussionChannel = ref('logistique'); // 'logistique' | 'tresorerie'
const newDiscussionMessage = ref('');
const sendingDiscussionMessage = ref(false);
let materialDiscussionsChannel = null;

const canAccessDiscussionChannel = (item, channel) => {
  if (!item || !currentRole.value) return false;
  if (isDirection.value) return true;
  const isRequester = currentRole.value === item.pole;
  if (channel === 'logistique') return isRequester || currentRole.value === 'logistique';
  if (channel === 'tresorerie') return isRequester || currentRole.value === 'tresorerie';
  return false;
};

const getThreadForRequest = (requestId, channel) => {
  return materialDiscussions.value.filter(
    m => m.request_id === requestId && m.channel === channel
  );
};

const currentThreadMessages = computed(() => {
  if (!discussionTargetItem.value) return [];
  return getThreadForRequest(discussionTargetItem.value.id, activeDiscussionChannel.value);
});

const fetchMaterialDiscussions = async () => {
  const { data } = await supabase
    .from('material_request_discussions')
    .select('*')
    .order('created_at', { ascending: true })
    .order('id', { ascending: true });
  if (data) materialDiscussions.value = data;
};

const subscribeToMaterialDiscussions = () => {
  if (materialDiscussionsChannel) {
    supabase.removeChannel(materialDiscussionsChannel);
  }
  materialDiscussionsChannel = supabase
    .channel('public:material_request_discussions')
    .on(
      'postgres_changes',
      { event: 'INSERT', schema: 'public', table: 'material_request_discussions' },
      (payload) => {
        const created = payload.new;
        if (!created) return;
        if (!materialDiscussions.value.some(m => m.id === created.id)) {
          materialDiscussions.value.push(created);
        }
      }
    )
    .subscribe();
};

const openMaterialDiscussionModal = (item, channel = 'logistique') => {
  discussionTargetItem.value = item;
  activeDiscussionChannel.value = channel;
  newDiscussionMessage.value = '';
  showMaterialDiscussionModal.value = true;
};

const sendDiscussionMessage = async () => {
  const text = newDiscussionMessage.value.trim();
  if (!text || !discussionTargetItem.value) return;

  const channel = activeDiscussionChannel.value;
  if (!canAccessDiscussionChannel(discussionTargetItem.value, channel)) {
    triggerToast("Vous n'avez pas accès à cette discussion.");
    return;
  }

  sendingDiscussionMessage.value = true;
  try {
    const { data, error } = await supabase
      .from('material_request_discussions')
      .insert([{
        request_id: discussionTargetItem.value.id,
        channel,
        sender_role: currentRole.value || 'membre',
        sender_label: userRoleTitle.value,
        message: text
      }])
      .select();

    if (error) throw error;

    if (data?.[0] && !materialDiscussions.value.some(m => m.id === data[0].id)) {
      materialDiscussions.value.push(data[0]);
    }

    const recipients = [...new Set([
      'direction',
      discussionTargetItem.value.pole,
      channel
    ].filter(role => role && role !== currentRole.value))];

    if (recipients.length > 0) {
      const notifRows = recipients.map(role => ({
        target_pole: role,
        title: `Réponse matériel (${channel === 'logistique' ? 'Logistique' : 'Trésorerie'}) — ${discussionTargetItem.value.article}`,
        message: `${userRoleTitle.value} : « ${text} »`,
        related_tab: role === 'tresorerie' ? 'budget_tresorerie' : 'materiel',
        read: false
      }));
      await supabase.from('notifications').insert(notifRows);
    }

    newDiscussionMessage.value = '';
  } catch (err) {
    console.error('Erreur envoi réponse :', err);
    triggerToast("Erreur lors de l'envoi de la réponse.");
  } finally {
    sendingDiscussionMessage.value = false;
  }
};

const counterpartOptions = [
  {
    id: 'pack_supporter',
    label: 'Pack Supporter — À partir de 50 €',
    defaultAmount: 50,
    details:
      "Pack Supporter :\n" +
      "• Visibilité digitale : Intégration de votre logo sur le site officiel pasdoubli.fr avec un lien hypertexte redirigeant vers votre site internet.\n" +
      "• Réseaux sociaux : Publication de remerciements officiels sur les pages Instagram et Facebook de l'événement."
  },
  {
    id: 'pack_partenaire',
    label: 'Pack Partenaire — À partir de 100 €',
    defaultAmount: 100,
    details:
      "Pack Partenaire :\n" +
      "• L'ensemble des avantages du Pack Supporter.\n" +
      "• Affichage grand format : Présence de votre logo sur la banderole collective des partenaires installée dans la zone stratégique de départ/arrivée ainsi que sur les supports le long du parcours.\n" +
      "• Présence sur le village solidaire : Mise à disposition de vos flyers et cartes de visite sur le stand d'accueil des participants.\n" +
      "• Remerciement public : Citation nominative de votre entreprise au micro lors de la cérémonie officielle de remise des récompenses."
  },
  {
    id: 'pack_majeur',
    label: 'Pack Partenaire Majeur — À partir de 300 €',
    defaultAmount: 300,
    details:
      "Pack Partenaire Majeur :\n" +
      "• L'ensemble des avantages du Pack Partenaire.\n" +
      "• Prise de parole : Possibilité de parler de votre entreprise le jour de l'événement.\n" +
      "• Visibilité exclusive : Possibilité d'installer vos propres banderoles, oriflammes (beachflags) ou un stand promotionnel au cœur du village solidaire.\n" +
      "• Cohésion d'équipe : 5 dossards offerts pour permettre à vos collaborateurs de relever le défi ensemble sous les couleurs de votre entreprise."
  },
  {
    id: 'autre',
    label: 'Autre contrepartie (personnalisée)',
    defaultAmount: null,
    details: ''
  }
];

const getResolvedCounterpartsText = (formOrDoc) => {
  if (!formOrDoc) return '';
  if (formOrDoc.counterparts_text && formOrDoc.counterparts_text.trim()) {
    return formOrDoc.counterparts_text.trim();
  }
  const found = counterpartOptions.find(o => o.id === formOrDoc.counterpart_pack);
  return found?.details || '';
};

const onSelectCounterpartPack = (type) => {
  const form = financialForms.value[type];
  const found = counterpartOptions.find(o => o.id === form.counterpart_pack);
  if (!found) return;

  if (found.id === 'autre') {
    form.custom_counterpart = '';
  } else {
    if (!form.amount || Number(form.amount) === 0) {
      form.amount = found.defaultAmount;
    }
  }
};
</script>

<template>
  <div v-if="authLoading" class="min-h-screen flex items-center justify-center bg-slate-100">
    <i class="fa-solid fa-circle-notch fa-spin text-3xl text-emerald-600"></i>
  </div>

  <!-- CONNEXION INITIALE -->
  <div v-else-if="!user" class="min-h-screen bg-slate-900 flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-8 shadow-2xl">
      <div class="text-center mb-6">
        <div class="w-14 h-14 bg-emerald-100 text-emerald-800 rounded-2xl flex items-center justify-center mx-auto text-2xl mb-3 shadow-xs">
          <i class="fa-solid fa-shield-halved"></i>
        </div>
        <h2 class="text-2xl font-black text-slate-900">Espace Privé</h2>
        <p class="text-xs text-slate-500 mt-1">Connexion par rôle & pôle — Pas d'oubli 2027</p>
      </div>

      <form @submit.prevent="handleLogin" class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">E-mail</label>
          <input v-model="loginEmail" required type="email" placeholder="votre-pole@pasdoubli.fr" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:border-emerald-600 outline-none" />
        </div>
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Mot de passe</label>
          <input v-model="loginPassword" required type="password" placeholder="••••••••" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:border-emerald-600 outline-none" />
        </div>
        
        <p v-if="loginError" class="text-xs text-rose-600 font-semibold text-center">{{ loginError }}</p>

        <button type="submit" class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-sm transition cursor-pointer shadow-md">
          Se connecter
        </button>
      </form>

      <div class="mt-6 text-center">
        <a href="/" class="text-xs font-semibold text-slate-400 hover:text-slate-600">
          <i class="fa-solid fa-arrow-left mr-1"></i>Retour au site public
        </a>
      </div>
    </div>
  </div>

  <!-- TABLEAU DE BORD CONNECTÉ -->
  <div v-else class="min-h-screen bg-slate-100 p-4 sm:p-8">
    <div class="max-w-7xl mx-auto">
      
      <!-- EN-TÊTE -->
      <div class="flex items-center justify-between mb-6 pb-4 border-b border-slate-200 flex-wrap gap-4">
        <div class="flex items-center gap-3">
          <!-- BOUTON HAMBURGER UNIQUEMENT SUR MOBILE (md:hidden) -->
          <button
            @click="showMobileMenu = true"
            class="md:hidden w-10 h-10 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white flex items-center justify-center shadow-xs transition cursor-pointer flex-shrink-0"
            title="Ouvrir le menu"
          >
            <i class="fa-solid fa-bars text-base"></i>
          </button>

          <div>
            <div class="flex items-center gap-2.5">
              <h1 class="text-xl sm:text-2xl font-black text-slate-900">Espace {{ userRoleTitle }}</h1>
              <span 
                v-if="isDirection" 
                class="px-2.5 py-0.5 bg-gradient-to-r from-amber-500 to-amber-600 text-white font-black text-[10px] uppercase tracking-wider rounded-full shadow-xs flex items-center gap-1"
              >
                <i class="fa-solid fa-crown text-[9px]"></i> Direction
              </span>
            </div>
            <p class="text-xs text-slate-500 mt-0.5">Connecté sous {{ user.email }}</p>
          </div>
        </div>

        <div class="flex items-center gap-2 flex-wrap">
          <button 
            @click="openSwitchAccount" 
            class="text-xs font-bold text-slate-700 bg-white border border-slate-300 hover:bg-slate-50 px-3 py-2 rounded-xl transition cursor-pointer flex items-center gap-1.5 shadow-2xs"
            title="Changer de compte"
          >
            <i class="fa-solid fa-users-gear text-emerald-600"></i>
            <span class="hidden sm:inline">Changer de compte</span>
          </button>

          <a href="/" class="text-xs font-bold text-slate-700 bg-white border border-slate-300 hover:bg-slate-50 px-3 py-2 rounded-xl transition cursor-pointer flex items-center gap-1.5 shadow-2xs" title="Voir le site">
            <i class="fa-solid fa-globe text-emerald-600"></i>
            <span class="hidden sm:inline">Voir le site</span>
          </a>

          <button @click="handleLogout" class="text-xs font-bold text-slate-700 bg-white border border-slate-300 hover:bg-slate-50 px-3 py-2 rounded-xl transition cursor-pointer flex items-center gap-1.5 shadow-2xs" title="Déconnexion">
            <i class="fa-solid fa-right-from-bracket"></i>
            <span class="hidden sm:inline">Déconnexion</span>
          </button>

          <!-- BOUTON CLOCHE NOTIFICATIONS -->
          <button
            type="button"
            @click="showNotificationsPanel = !showNotificationsPanel"
            class="relative text-xs font-bold text-slate-700 bg-white border border-slate-300 hover:bg-slate-50 px-3 py-2 rounded-xl transition cursor-pointer flex items-center gap-1.5 shadow-2xs"
            title="Notifications"
          >
            <i class="fa-regular fa-bell text-emerald-700"></i>
            <span class="hidden sm:inline">Notifications</span>
            <span
              v-if="unreadNotificationsCount > 0"
              class="px-1.5 py-0.2 rounded-full bg-rose-600 text-white text-[10px] font-mono font-black"
            >
              {{ unreadNotificationsCount }}
            </span>
          </button>
        </div>
      </div>

      <!-- BARRE D'ONGLETS CLASSIQUE SUR ORDINATEUR UNIQUEMENT (hidden md:block) -->
      <nav class="hidden md:block border-b border-slate-300/80 mb-8">
        <div class="flex items-center gap-x-6 gap-y-2 -mb-px flex-wrap">
          <button
            v-if="canAccessTab('poles')"
            @click="currentTab = 'poles'"
            :class="currentTab === 'poles' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-table-columns text-xs"></i>
            <span>Tableau Kanban</span>
          </button>

          <button
            v-if="canAccessTab('materiel')"
            type="button"
            @click="selectAdminTab('materiel')"
            :class="currentTab === 'materiel' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-boxes-stacked text-xs"></i>
            <span>Besoins Matériel ({{ filteredMaterialRequests.length }})</span>
          </button>

          <button
            v-if="canAccessTab('budget_tresorerie')"
            @click="currentTab = 'budget_tresorerie'"
            :class="currentTab === 'budget_tresorerie' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-file-invoice-dollar text-xs"></i>
            <span>Budget & Pôles</span>
          </button>

          <button
            v-if="canAccessTab('annuaire_sponsors')"
            @click="currentTab = 'annuaire_sponsors'"
            :class="currentTab === 'annuaire_sponsors' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-address-book text-xs"></i>
            <span>Annuaire Sponsors ({{ sponsorProspects.length }})</span>
          </button>

          <button
            v-if="canAccessTab('besoins_sponsors')"
            @click="currentTab = 'besoins_sponsors'"
            :class="currentTab === 'besoins_sponsors' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-handshake text-xs"></i>
            <span>Besoins à sponsoriser ({{ sponsorMaterialRequests.length }})</span>
            <span v-if="sponsorMaterialRequests.filter(s => s.statut_sponsor === 'en_attente').length > 0" class="w-2 h-2 rounded-full bg-amber-500"></span>
          </button>
          
          <button
            v-if="canAccessTab('messages')"
            @click="currentTab = 'messages'"
            :class="currentTab === 'messages' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-regular fa-envelope text-xs"></i>
            <span>Messages ({{ messages.length }})</span>
          </button>
          <button
            v-if="canAccessTab('mur_messages')"
            @click="selectAdminTab('mur_messages')"
            :class="currentTab === 'mur_messages' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-heart text-xs"></i>
            <span>Mur de messages ({{ wallMessages.length }})</span>
            <span
              v-if="pendingWallMessagesCount > 0"
              class="w-2 h-2 rounded-full bg-amber-500"
              title="Messages en attente de validation"
            ></span>
          </button>
          <button
            v-if="canAccessTab('benevoles')"
            @click="currentTab = 'benevoles'"
            :class="currentTab === 'benevoles' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-users text-xs"></i>
            <span>Bénévoles ({{ volunteers.length }})</span>
          </button>

          <button
            v-if="canAccessTab('faq')"
            @click="currentTab = 'faq'"
            :class="currentTab === 'faq' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-regular fa-circle-question text-xs"></i>
            <span>FAQ ({{ faqs.length }})</span>
          </button>

          <button
            v-if="canAccessTab('cagnotte')"
            @click="currentTab = 'cagnotte'"
            :class="currentTab === 'cagnotte' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-hand-holding-dollar text-xs"></i>
            <span>Actualiser Cagnotte</span>
          </button>

          <button
            v-if="canAccessTab('factures_docs')"
            @click="selectAdminTab('factures_docs')"
            :class="currentTab === 'factures_docs' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-file-signature text-xs"></i>
            <span>Factures & Attestations ({{ financialDocuments.length }})</span>
          </button>

          <button
            v-if="canAccessTab('photos')"
            @click="currentTab = 'photos'"
            :class="currentTab === 'photos' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-camera text-xs"></i>
            <span>Photos ({{ eventPhotos.length }})</span>
          </button>

          <!-- ONGLET EXCLUSIF PRÉSIDENT / VICE-PRÉSIDENTE : GESTION SITE -->
          <button
            v-if="canAccessTab('gestion_site')"
            @click="currentTab = 'gestion_site'"
            :class="currentTab === 'gestion_site' ? 'text-amber-700 border-b-2 border-amber-500 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-sliders text-xs text-amber-500"></i>
            <span>Gestion Site</span>
          </button>

          <button
            v-if="canAccessTab('documents')"
            @click="currentTab = 'documents'"
            :class="currentTab === 'documents' ? 'text-emerald-700 border-b-2 border-emerald-600 font-extrabold' : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
            class="pb-3.5 text-sm transition-all cursor-pointer flex items-center gap-2 select-none"
          >
            <i class="fa-solid fa-file-lines text-xs"></i>
            <span>Documents ({{ eventDocuments.length }})</span>
          </button>
        </div>
      </nav>

      <!-- TIROIR HAMBURGER UNIQUEMENT SUR MOBILE (md:hidden) -->
      <div v-if="showMobileMenu" @click.self="showMobileMenu = false" class="fixed inset-0 z-50 md:hidden bg-black/50 backdrop-blur-xs flex">
        <div class="bg-white w-72 max-w-[85vw] h-full shadow-2xl p-6 flex flex-col justify-between overflow-y-auto">
          <div>
            <div class="flex items-center justify-between pb-4 mb-5 border-b border-slate-100">
              <div>
                <span class="text-[10px] font-black uppercase tracking-widest text-emerald-700">Pas d'oubli 2027</span>
                <h2 class="text-lg font-black text-slate-900">Menu</h2>
              </div>
              <button @click="showMobileMenu = false" class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center cursor-pointer">
                <i class="fa-solid fa-xmark"></i>
              </button>
            </div>

            <nav class="space-y-1.5">
              <button
                v-if="canAccessTab('poles')"
                @click="selectAdminTab('poles')"
                :class="currentTab === 'poles' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center gap-3 transition cursor-pointer text-left"
              >
                <i class="fa-solid fa-table-columns w-4 text-center"></i>
                <span>Tableau Kanban</span>
              </button>

              <button
                v-if="canAccessTab('materiel')"
                @click="selectAdminTab('materiel')"
                :class="currentTab === 'materiel' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center justify-between transition cursor-pointer text-left"
              >
                <span class="flex items-center gap-3">
                  <i class="fa-solid fa-boxes-stacked w-4 text-center"></i>
                  <span>Besoins Matériel</span>
                </span>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-mono" :class="currentTab === 'materiel' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'">
                  {{ filteredMaterialRequests.length }}
                </span>
              </button>

              <button
                v-if="canAccessTab('budget_tresorerie')"
                @click="selectAdminTab('budget_tresorerie')"
                :class="currentTab === 'budget_tresorerie' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center gap-3 transition cursor-pointer text-left"
              >
                <i class="fa-solid fa-file-invoice-dollar w-4 text-center"></i>
                <span>Budget & Pôles</span>
              </button>

              <button
                v-if="canAccessTab('annuaire_sponsors')"
                @click="selectAdminTab('annuaire_sponsors')"
                :class="currentTab === 'annuaire_sponsors' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center justify-between transition cursor-pointer text-left"
              >
                <span class="flex items-center gap-3">
                  <i class="fa-solid fa-address-book w-4 text-center"></i>
                  <span>Annuaire Sponsors</span>
                </span>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-mono" :class="currentTab === 'annuaire_sponsors' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'">
                  {{ sponsorProspects.length }}
                </span>
              </button>

              <button
                v-if="canAccessTab('besoins_sponsors')"
                @click="selectAdminTab('besoins_sponsors')"
                :class="currentTab === 'besoins_sponsors' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center justify-between transition cursor-pointer text-left"
              >
                <span class="flex items-center gap-3">
                  <i class="fa-solid fa-handshake w-4 text-center"></i>
                  <span>Besoins à sponsoriser</span>
                </span>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-mono" :class="currentTab === 'besoins_sponsors' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'">
                  {{ sponsorMaterialRequests.length }}
                </span>
              </button>

              <button
                v-if="canAccessTab('messages')"
                @click="selectAdminTab('messages')"
                :class="currentTab === 'messages' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center justify-between transition cursor-pointer text-left"
              >
                <span class="flex items-center gap-3">
                  <i class="fa-regular fa-envelope w-4 text-center"></i>
                  <span>Messages</span>
                </span>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-mono" :class="currentTab === 'messages' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'">
                  {{ messages.length }}
                </span>
              </button>
              <button
                v-if="canAccessTab('mur_messages')"
                @click="selectAdminTab('mur_messages')"
                :class="currentTab === 'mur_messages' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center justify-between transition cursor-pointer text-left"
              >
                <span class="flex items-center gap-3">
                  <i class="fa-solid fa-heart w-4 text-center"></i>
                  <span>Mur de messages</span>
                </span>
                <span
                  class="px-2 py-0.5 rounded-full text-[10px] font-mono"
                  :class="currentTab === 'mur_messages' ? 'bg-white/20 text-white' : (pendingWallMessagesCount > 0 ? 'bg-amber-100 text-amber-800 font-bold' : 'bg-slate-200 text-slate-700')"
                >
                  {{ pendingWallMessagesCount > 0 ? pendingWallMessagesCount + ' en att.' : wallMessages.length }}
                </span>
              </button>
              <button
                v-if="canAccessTab('benevoles')"
                @click="selectAdminTab('benevoles')"
                :class="currentTab === 'benevoles' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center justify-between transition cursor-pointer text-left"
              >
                <span class="flex items-center gap-3">
                  <i class="fa-solid fa-users w-4 text-center"></i>
                  <span>Bénévoles</span>
                </span>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-mono" :class="currentTab === 'benevoles' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'">
                  {{ volunteers.length }}
                </span>
              </button>

              <button
                v-if="canAccessTab('faq')"
                @click="selectAdminTab('faq')"
                :class="currentTab === 'faq' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center gap-3 transition cursor-pointer text-left"
              >
                <i class="fa-regular fa-circle-question w-4 text-center"></i>
                <span>FAQ ({{ faqs.length }})</span>
              </button>

              <button
                v-if="canAccessTab('cagnotte')"
                @click="selectAdminTab('cagnotte')"
                :class="currentTab === 'cagnotte' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center gap-3 transition cursor-pointer text-left"
              >
                <i class="fa-solid fa-hand-holding-dollar w-4 text-center"></i>
                <span>Actualiser Cagnotte</span>
              </button>

              <button
                v-if="canAccessTab('factures_docs')"
                @click="selectAdminTab('factures_docs')"
                :class="currentTab === 'factures_docs' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center justify-between transition cursor-pointer text-left"
              >
                <span class="flex items-center gap-3">
                  <i class="fa-solid fa-file-signature w-4 text-center"></i>
                  <span>Factures & Attestations</span>
                </span>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-mono" :class="currentTab === 'factures_docs' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'">
                  {{ financialDocuments.length }}
                </span>
              </button>

              <button
                v-if="canAccessTab('photos')"
                @click="selectAdminTab('photos')"
                :class="currentTab === 'photos' ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'text-slate-700 hover:bg-slate-100 font-medium'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center justify-between transition cursor-pointer text-left"
              >
                <span class="flex items-center gap-3">
                  <i class="fa-solid fa-camera w-4 text-center"></i>
                  <span>Photos</span>
                </span>
                <span class="px-2 py-0.5 rounded-full text-[10px] font-mono" :class="currentTab === 'photos' ? 'bg-white/20 text-white' : 'bg-slate-200 text-slate-700'">
                  {{ eventPhotos.length }}
                </span>
              </button>

              <!-- ONGLET EXCLUSIF PRÉSIDENT / VICE-PRÉSIDENTE : GESTION SITE -->
              <button
                v-if="canAccessTab('gestion_site')"
                @click="selectAdminTab('gestion_site')"
                :class="currentTab === 'gestion_site' ? 'bg-amber-600 text-white font-bold shadow-xs' : 'text-amber-900 bg-amber-50/70 hover:bg-amber-100 font-bold'"
                class="w-full px-4 py-3 rounded-xl text-xs flex items-center gap-3 transition cursor-pointer text-left mt-3 border border-amber-200"
              >
                <i class="fa-solid fa-sliders w-4 text-center"></i>
                <span>Gestion Site</span>
              </button>
            </nav>
          </div>

          <div class="pt-4 border-t border-slate-100 text-[11px] text-slate-400">
            Connecté en tant que <strong class="text-slate-700">{{ userRoleTitle }}</strong>
          </div>
        </div>
      </div>

      <!-- ================= VUE KANBAN ================= -->
      <div v-if="currentTab === 'poles'" class="space-y-6">
        <div v-if="accessiblePoles.length > 1" class="border-b border-slate-200 mb-6 overflow-hidden">
          <div class="flex items-center gap-6 -mb-px flex-wrap">
            <button 
              v-for="p in accessiblePoles" 
              :key="p.id"
              @click="selectedPole = p.id"
              :class="selectedPole === p.id 
                ? 'text-emerald-700 border-b-2 border-emerald-600 font-bold' 
                : 'text-slate-500 hover:text-slate-800 border-b-2 border-transparent font-medium'"
              class="pb-3 text-xs flex items-center gap-2 transition cursor-pointer select-none"
            >
              <i :class="['fa-solid', p.icon]"></i>
              <span>{{ p.label }}</span>
              <span class="text-[10px] px-1.5 py-0.2 rounded-full" :class="selectedPole === p.id ? 'bg-emerald-100 text-emerald-800' : 'bg-slate-200 text-slate-600'">
                {{ tasks.filter(t => t.pole === p.id).length }}
              </span>
            </button>
          </div>
        </div>

        <div class="flex items-center justify-between">
          <div>
            <h2 class="text-xl font-black text-slate-900 capitalize flex items-center gap-2">
              <span>Pôle {{ allPoles.find(p => p.id === selectedPole)?.label }}</span>
            </h2>
            <p class="text-xs text-slate-500">Cliquez sur un post-it pour modifier ses infos, étapes, date et commentaires.</p>
          </div>
          <button 
            @click="openCreateTask('sujet')"
            class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold rounded-xl shadow-xs transition cursor-pointer flex items-center gap-2"
          >
            <i class="fa-solid fa-plus"></i>
            <span>Nouveau Post-it</span>
          </button>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4 items-start">
          <div 
            v-for="col in columns" 
            :key="col.id"
            @dragover.prevent
            @drop="onDrop($event, col.id)"
            class="bg-slate-200/60 rounded-2xl p-3 border border-slate-300/80 min-h-[480px] flex flex-col"
          >
            <div :class="['px-3 py-2 rounded-xl font-black text-xs flex items-center justify-between mb-3 border shadow-2xs', col.bgHeader]">
              <span>{{ col.label }}</span>
              <span class="bg-white/80 px-2 py-0.5 rounded-full text-[10px] font-mono">
                {{ tasksByStatus(col.id).length }}
              </span>
            </div>

            <div class="space-y-3 flex-1">
              <div 
                v-for="task in tasksByStatus(col.id)" 
                :key="task.id"
                draggable="true"
                @dragstart="onDragStart($event, task)"
                @click="openTaskModal(task)"
                :class="['bg-white rounded-xl p-4 border-2 shadow-xs hover:shadow-md transition cursor-grab active:cursor-grabbing relative group', task.border_color || 'border-slate-200']"
              >
                <div class="flex items-start justify-between gap-2 mb-2">
                  <span 
                    v-if="task.assigne_a" 
                    class="text-[10px] font-bold px-2 py-0.5 bg-slate-100 text-slate-700 rounded-md border border-slate-200 truncate"
                  >
                    <i class="fa-solid fa-user text-[9px] text-emerald-600 mr-1"></i>{{ task.assigne_a }}
                  </span>
                  <span v-else class="text-[10px] italic text-slate-400">Non assigné</span>

                  <div class="flex items-center gap-1 opacity-80 group-hover:opacity-100">
                    <button @click.stop="openTaskModal(task)" class="p-1 text-slate-400 hover:text-emerald-700 cursor-pointer" title="Ouvrir / Modifier">
                      <i class="fa-solid fa-pen text-[11px]"></i>
                    </button>
                    <button @click.stop="deleteTask(task.id)" class="p-1 text-slate-400 hover:text-rose-600 cursor-pointer" title="Supprimer">
                      <i class="fa-solid fa-trash text-[11px]"></i>
                    </button>
                  </div>
                </div>

                <h4 class="font-extrabold text-slate-900 text-sm leading-snug mb-1">{{ task.titre }}</h4>
                <p v-if="task.description" class="text-xs text-slate-600 line-clamp-2 leading-relaxed mb-3">
                  {{ task.description }}
                </p>

                <div v-if="getTaskProgress(task.id)" class="mb-3 bg-slate-50 border border-slate-100 rounded-lg p-2">
                  <div class="flex justify-between items-center text-[10px] font-bold text-slate-600 mb-1">
                    <span class="flex items-center gap-1">
                      <i class="fa-solid fa-list-check text-emerald-600 text-[11px]"></i>
                      Étapes
                    </span>
                    <span>{{ getTaskProgress(task.id).done }} / {{ getTaskProgress(task.id).total }}</span>
                  </div>
                  <div class="w-full bg-slate-200 rounded-full h-1.5 overflow-hidden">
                    <div 
                      class="bg-emerald-600 h-full rounded-full transition-all duration-300"
                      :style="{ width: `${getTaskProgress(task.id).percent}%` }"
                    ></div>
                  </div>
                </div>

                <div class="pt-2 border-t border-slate-100 flex items-center justify-between text-[11px] text-slate-400 gap-2">
                  <span class="hover:text-emerald-700 font-semibold flex items-center gap-1">
                    <i class="fa-regular fa-comment-dots text-xs"></i>
                    <span>{{ comments.filter(c => c.task_id === task.id).length }} avis</span>
                  </span>

                  <span
                    v-if="task.due_date"
                    :class="isDueDateOverdue(task) ? 'bg-rose-50 text-rose-700 border-rose-200 font-bold' : 'bg-slate-100 text-slate-600 border-slate-200 font-semibold'"
                    class="px-2 py-0.5 rounded-md border text-[10px] font-mono flex items-center gap-1"
                    title="Échéance"
                  >
                    <i class="fa-regular fa-calendar text-[9px]"></i>
                    <span>{{ formatDueDate(task.due_date) }}</span>
                  </span>
                </div>
              </div>

              <button 
                @click="openCreateTask(col.id)"
                class="w-full py-2 border-2 border-dashed border-slate-300 hover:border-emerald-600 hover:text-emerald-700 text-slate-400 text-xs font-bold rounded-xl transition cursor-pointer flex items-center justify-center gap-1.5"
              >
                <i class="fa-solid fa-plus text-[10px]"></i>
                <span>Ajouter</span>
              </button>
            </div>
          </div>
        </div>
      </div>

      <!-- ================= VUE BESOINS EN MATÉRIEL (LOGISTIQUE) ================= -->
      <div v-if="currentTab === 'materiel' && canAccessTab('materiel')" class="space-y-6">
        <div class="flex items-center justify-between flex-wrap gap-4">
          <div>
            <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-boxes-packing text-emerald-600"></i>
              <span>{{ isLogistiqueOrDirection ? 'Tableau Central du Matériel (Pôle Logistique)' : 'Besoins Matériel de votre Pôle' }}</span>
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">
              Filtrez par colonne, modifiez vos demandes et suivez les arbitrages logistiques, financiers et sponsors.
            </p>
          </div>

          <div class="flex items-center gap-2.5 flex-wrap">
            <button 
              @click="exportToExcel('logistique')" 
              class="px-3.5 py-2.5 bg-emerald-800 hover:bg-emerald-900 text-white font-bold text-xs rounded-xl shadow-2xs transition cursor-pointer flex items-center gap-2"
            >
              <i class="fa-solid fa-file-excel text-sm"></i>
              <span>Exporter Excel (.csv)</span>
            </button>

            <button 
              @click="openMaterialRequestModal"
              class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl shadow-xs transition cursor-pointer flex items-center gap-2"
            >
              <i class="fa-solid fa-plus"></i>
              <span>Demander du matériel</span>
            </button>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs">
              <thead>
                <tr class="bg-slate-50 border-b border-slate-200 text-slate-500 uppercase tracking-wider font-extrabold text-[10px]">
                  <th class="p-3 w-32">
                    <div class="mb-1.5">Pôle</div>
                    <select v-model="matColFilters.pole" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                      <option value="">Tous</option>
                      <option v-for="p in allPoles" :key="p.id" :value="p.id">{{ p.label }}</option>
                    </select>
                  </th>
                  <th class="p-3">
                    <div class="mb-1.5">Commande & Détails</div>
                    <input v-model="matColFilters.article" type="text" placeholder="Rechercher article, justification..." class="w-full px-2.5 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                  </th>
                  <th class="p-3 w-32">
                    <div class="mb-1.5">Prix indicatif</div>
                    <input v-model="matColFilters.prix" type="text" placeholder="Montant..." class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                  </th>
                  <th class="p-3 w-40">
                    <div class="mb-1.5">Avis Logistique</div>
                    <select v-model="matColFilters.avis_logistique" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                      <option value="">Tous</option>
                      <option value="en_attente">En attente</option>
                      <option value="valide">Validé</option>
                      <option value="refuse">Refusé</option>
                      <option value="sponsorise">Sponsorisé</option>
                    </select>
                  </th>
                  <th class="p-3 w-40">
                    <div class="mb-1.5">Avis Trésorerie</div>
                    <select v-model="matColFilters.avis_tresorerie" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                      <option value="">Tous</option>
                      <option value="en_attente">En attente</option>
                      <option value="valide">Validé</option>
                      <option value="refuse">Refusé</option>
                      <option value="sponsorise">Sponsorisé</option>
                    </select>
                  </th>
                  <th class="p-3 w-44">
                    <div class="mb-1.5">Sponsors</div>
                    <select v-model="matColFilters.statut_sponsor" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                      <option value="">Tous</option>
                      <option value="non_delegue">Non délégué</option>
                      <option value="en_attente">En attente</option>
                      <option value="en_recherche">En recherche</option>
                      <option value="sponsor_trouve">Sponsor trouvé</option>
                      <option value="non_finance">Non sponsorisé</option>
                      <option value="refuse">Refusé</option>
                    </select>
                  </th>
                  <th class="p-3 text-right w-24 align-top">
                    <div class="mb-1.5">Actions</div>
                    <button type="button" @click="resetMatFilters" class="text-[10px] font-bold text-emerald-700 hover:underline normal-case cursor-pointer" title="Réinitialiser les filtres">
                      Réinitialiser
                    </button>
                  </th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
                <tr v-for="item in filteredMaterialRequests" :key="item.id" class="hover:bg-slate-50/70 transition">
                  <td class="p-4 whitespace-nowrap align-top">
                    <span class="inline-block px-2.5 py-1 rounded-md text-[10px] font-black uppercase tracking-wider bg-slate-100 text-slate-700 border border-slate-200">
                      {{ item.pole }}
                    </span>
                    <div class="text-[10px] text-slate-400 mt-1">Par {{ item.demandeur }}</div>
                  </td>

                  <td class="p-4 align-top">
                    <div class="flex items-center gap-2 mb-1.5">
                      <span class="font-black text-slate-900 text-sm">{{ item.article }}</span>
                      <span class="px-2 py-0.5 bg-emerald-100 text-emerald-800 text-xs font-mono font-bold rounded-full">
                        x{{ item.quantite }}
                      </span>
                    </div>

                    <div class="p-2.5 bg-slate-50 border border-slate-200/80 rounded-xl text-slate-700 text-xs">
                      <div class="flex items-center gap-1 text-[10px] font-bold uppercase text-slate-500 mb-0.5">
                        <i class="fa-solid fa-circle-info text-emerald-600"></i>
                        <span>Justification du besoin :</span>
                      </div>
                      <p class="leading-relaxed whitespace-pre-wrap">{{ item.details }}</p>
                    </div>
                  </td>

                  <td class="p-4 whitespace-nowrap align-top">
                    <div v-if="item.statut_sponsor === 'sponsor_trouve'">
                      <span class="px-2 py-0.5 bg-emerald-50 text-emerald-800 border border-emerald-200 rounded text-[11px] font-bold">
                        0.00 € (Sponsorisé)
                      </span>
                    </div>
                    <div v-else-if="item.estimated_price !== null && item.estimated_price !== undefined">
                      <span class="font-mono font-bold text-emerald-800 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-md text-[11px]">
                        {{ Number(item.estimated_price).toFixed(2) }} € <span class="text-[9px] font-sans font-normal text-slate-500">/u</span>
                      </span>
                      <div class="text-[10px] text-slate-500 font-semibold mt-1">
                        Total : <strong class="text-slate-800 font-mono">{{ (Number(item.estimated_price) * item.quantite).toFixed(2) }} €</strong>
                      </div>
                    </div>
                    <span v-else class="text-slate-400 italic text-[11px]">Non renseigné</span>
                  </td>

                  <!-- AVIS LOGISTIQUE + SUIVI DISCUSSION -->
                  <td class="p-4 align-top">
                    <div v-if="item.statut_sponsor === 'sponsor_trouve'" class="text-emerald-700 font-bold text-xs flex items-center gap-1.5">
                      <i class="fa-solid fa-circle-check"></i>
                      <span>Pris en charge par sponsor</span>
                    </div>
                    <div v-else class="space-y-1.5">
                      <span :class="[decisionStatusList.find(s => s.id === (item.avis_logistique || item.status))?.badge, 'px-2.5 py-1 rounded-md text-[10px] font-bold border inline-block']">
                        {{ decisionStatusList.find(s => s.id === (item.avis_logistique || item.status))?.label }}
                      </span>
                      <p v-if="item.reponse_logistique" class="text-xs text-slate-600 bg-slate-50 p-2 rounded-lg border border-slate-200/60 italic leading-snug">
                        « {{ item.reponse_logistique }} »
                      </p>

                      <button
                        v-if="canAccessDiscussionChannel(item, 'logistique')"
                        type="button"
                        @click="openMaterialDiscussionModal(item, 'logistique')"
                        class="px-2.5 py-1 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 text-[10px] font-extrabold cursor-pointer transition inline-flex items-center gap-1.5"
                      >
                        <i class="fa-solid fa-reply"></i>
                        <span>Discussion ({{ getThreadForRequest(item.id, 'logistique').length }})</span>
                      </button>

                      <button 
                        v-if="isLogistiqueOrDirection"
                        @click="openDecisionModal(item, 'logistique')"
                        class="text-[11px] font-bold text-emerald-700 hover:underline cursor-pointer flex items-center gap-1 mt-1"
                      >
                        <i class="fa-solid fa-stamp text-[10px]"></i>
                        <span>Arbitrer (Logistique)</span>
                      </button>
                    </div>
                  </td>

                  <!-- AVIS TRÉSORERIE + SUIVI DISCUSSION -->
                  <td class="p-4 align-top">
                    <div v-if="item.statut_sponsor === 'sponsor_trouve'" class="text-emerald-700 font-bold text-xs flex items-center gap-1.5">
                      <i class="fa-solid fa-circle-check"></i>
                      <span>Don sponsor (0 € asso)</span>
                    </div>
                    <div v-else class="space-y-1.5">
                      <span :class="[decisionStatusList.find(s => s.id === (item.avis_tresorerie || 'en_attente'))?.badge, 'px-2.5 py-1 rounded-md text-[10px] font-bold border inline-block']">
                        {{ decisionStatusList.find(s => s.id === (item.avis_tresorerie || 'en_attente'))?.label }}
                      </span>
                      <p v-if="item.reponse_tresorerie" class="text-xs text-slate-600 bg-slate-50 p-2 rounded-lg border border-slate-200/60 italic leading-snug">
                        « {{ item.reponse_tresorerie }} »
                      </p>

                      <button
                        v-if="canAccessDiscussionChannel(item, 'tresorerie')"
                        type="button"
                        @click="openMaterialDiscussionModal(item, 'tresorerie')"
                        class="px-2.5 py-1 rounded-lg bg-amber-50 hover:bg-amber-100 text-amber-900 border border-amber-200 text-[10px] font-extrabold cursor-pointer transition inline-flex items-center gap-1.5"
                      >
                        <i class="fa-solid fa-reply"></i>
                        <span>Discussion ({{ getThreadForRequest(item.id, 'tresorerie').length }})</span>
                      </button>

                      <span v-else-if="!item.reponse_tresorerie" class="text-[11px] text-slate-400 italic block">En attente</span>
                    </div>
                  </td>

                  <!-- STATUT SPONSOR -->
                  <td class="p-4 align-top">
                    <div v-if="item.demande_sponsor">
                      <span v-if="item.statut_sponsor === 'sponsor_trouve'" class="px-2.5 py-1 rounded-md text-[10px] font-black bg-emerald-100 text-emerald-900 border border-emerald-300 inline-flex items-center gap-1 shadow-2xs">
                        <i class="fa-solid fa-circle-check text-emerald-600"></i>
                        <span>Sponsor trouvé</span>
                      </span>

                      <span v-else-if="item.statut_sponsor === 'en_recherche'" class="px-2.5 py-1 rounded-md text-[10px] font-bold bg-amber-50 text-amber-900 border border-amber-300 inline-flex items-center gap-1">
                        <i class="fa-solid fa-magnifying-glass text-amber-600 animate-pulse"></i>
                        <span>Recherche en cours</span>
                      </span>

                      <span v-else-if="item.statut_sponsor === 'non_finance'" class="px-2.5 py-1 rounded-md text-[10px] font-bold bg-slate-100 text-slate-700 border border-slate-300 inline-flex items-center gap-1">
                        <i class="fa-solid fa-triangle-exclamation text-amber-600"></i>
                        <span>Non sponsorisé</span>
                      </span>

                      <span v-else-if="item.statut_sponsor === 'refuse'" class="px-2.5 py-1 rounded-md text-[10px] font-bold bg-rose-50 text-rose-800 border border-rose-200 inline-flex items-center gap-1">
                        <i class="fa-solid fa-ban text-rose-500"></i>
                        <span>Refusé Sponsors</span>
                      </span>

                      <span v-else class="px-2.5 py-1 rounded-md text-[10px] font-bold bg-blue-50 text-blue-800 border border-blue-200 inline-flex items-center gap-1">
                        <i class="fa-regular fa-clock text-blue-500"></i>
                        <span>En attente de prise en charge</span>
                      </span>
                    </div>

                    <button 
                      v-else-if="canDelegateToSponsors"
                      @click="askSponsorsForMaterial(item)"
                      class="px-2.5 py-1 text-[11px] font-bold text-amber-800 bg-amber-50 hover:bg-amber-100 border border-amber-300 rounded-lg transition cursor-pointer flex items-center gap-1.5 shadow-2xs"
                      title="Déléguer ce besoin aux sponsors"
                    >
                      <i class="fa-solid fa-handshake"></i>
                      <span>Déléguer</span>
                    </button>
                    <span v-else class="text-slate-400 italic text-[11px]">Non délégué</span>
                  </td>

                  <td class="p-4 text-right whitespace-nowrap align-top">
                    <div class="flex items-center justify-end gap-1.5">
                      <button 
                        @click="openEditMaterialModal(item)"
                        class="text-slate-400 hover:text-emerald-700 p-1.5 rounded-lg hover:bg-emerald-50 transition cursor-pointer"
                        title="Modifier cette ligne"
                      >
                        <i class="fa-solid fa-pen text-xs"></i>
                      </button>
                      <button 
                        @click="deleteMaterialRequest(item.id)" 
                        class="text-slate-400 hover:text-rose-600 p-1.5 rounded-lg hover:bg-rose-50 transition cursor-pointer"
                        title="Supprimer la demande"
                      >
                        <i class="fa-solid fa-trash text-xs"></i>
                      </button>
                    </div>
                  </td>
                </tr>

                <tr v-if="filteredMaterialRequests.length === 0">
                  <td colspan="7" class="p-10 text-center text-slate-400 italic text-xs">
                    Aucune demande de matériel ne correspond aux filtres sélectionnés.
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <!-- ================= VUE BUDGET & TRÉSORERIE (TABLEAU PRÉVISIONNEL MODIFIABLE) ================= -->
      <div v-if="currentTab === 'budget_tresorerie' && canAccessTab('budget_tresorerie')" class="space-y-6">
        <div class="flex items-center justify-between flex-wrap gap-4">
          <div>
            <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-file-invoice-dollar text-emerald-600"></i>
              <span>Budget Prévisionnel & Réel — Trésorerie</span>
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">
              Cliquez sur n'importe quelle cellule pour la modifier. Les totaux et le bénéfice net se mettent à jour automatiquement.
            </p>
          </div>

          <div class="flex items-center gap-2.5 flex-wrap">
            <button
              type="button"
              @click="addBudgetRow"
              class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl shadow-xs transition cursor-pointer flex items-center gap-1.5"
            >
              <i class="fa-solid fa-plus"></i>
              <span>Ajouter une ligne</span>
            </button>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs min-w-[980px]">
              <thead>
                <tr class="bg-emerald-950 text-white uppercase tracking-wider text-[10px] font-black">
                  <th colspan="3" class="p-3 border-r-2 border-emerald-700 text-emerald-200">
                    Recettes (Gauche)
                  </th>
                  <th colspan="4" class="p-3 text-amber-200">
                    Dépenses prévues & réelles (Droite)
                  </th>
                </tr>
                <tr class="bg-slate-100 border-b border-slate-300 text-slate-700 uppercase tracking-wider font-extrabold text-[10px]">
                  <th class="p-2.5 border-r border-slate-200">Poste de Recette</th>
                  <th class="p-2.5 w-28 text-right border-r border-slate-200">Montant prévu (€)</th>
                  <th class="p-2.5 w-28 text-right border-r-2 border-slate-300">Montant réel (€)</th>
                  <th class="p-2.5 border-r border-slate-200">Poste de Dépense</th>
                  <th class="p-2.5 w-28 text-right border-r border-slate-200">Dépense prévue (€)</th>
                  <th class="p-2.5 w-28 text-right border-r border-slate-200">Dépense réelle (€)</th>
                  <th class="p-2.5 w-12 text-center"></th>
                </tr>
              </thead>

              <tbody class="divide-y divide-slate-200">
                <tr v-for="row in budgetRows" :key="row.id" class="hover:bg-slate-50/80 transition">
                  <td class="p-1.5 border-r border-slate-200">
                    <input
                      v-model="row.revenue_label"
                      @change="saveBudgetCell(row)"
                      type="text"
                      placeholder="Poste de recette..."
                      class="w-full px-2.5 py-1.5 rounded-lg border border-transparent hover:border-slate-300 focus:border-emerald-600 focus:bg-white bg-transparent text-xs font-semibold text-slate-900 outline-none"
                    />
                  </td>
                  <td class="p-1.5 border-r border-slate-200">
                    <input
                      v-model.number="row.revenue_planned"
                      @change="saveBudgetCell(row)"
                      type="number"
                      step="0.01"
                      class="w-full px-2 py-1.5 rounded-lg border border-transparent hover:border-slate-300 focus:border-emerald-600 focus:bg-white bg-transparent text-xs font-mono font-bold text-right text-emerald-800 outline-none"
                    />
                  </td>
                  <td class="p-1.5 border-r-2 border-slate-300">
                    <input
                      v-model.number="row.revenue_actual"
                      @change="saveBudgetCell(row)"
                      type="number"
                      step="0.01"
                      class="w-full px-2 py-1.5 rounded-lg border border-transparent hover:border-slate-300 focus:border-emerald-600 focus:bg-white bg-transparent text-xs font-mono font-bold text-right text-slate-900 outline-none"
                    />
                  </td>

                  <td class="p-1.5 border-r border-slate-200">
                    <input
                      v-model="row.expense_label"
                      @change="saveBudgetCell(row)"
                      type="text"
                      placeholder="Poste de dépense..."
                      class="w-full px-2.5 py-1.5 rounded-lg border border-transparent hover:border-slate-300 focus:border-emerald-600 focus:bg-white bg-transparent text-xs font-semibold text-slate-900 outline-none"
                    />
                  </td>
                  <td class="p-1.5 border-r border-slate-200">
                    <input
                      v-model.number="row.expense_planned"
                      @change="saveBudgetCell(row)"
                      type="number"
                      step="0.01"
                      class="w-full px-2 py-1.5 rounded-lg border border-transparent hover:border-slate-300 focus:border-emerald-600 focus:bg-white bg-transparent text-xs font-mono font-bold text-right text-amber-800 outline-none"
                    />
                  </td>
                  <td class="p-1.5 border-r border-slate-200">
                    <input
                      v-model.number="row.expense_actual"
                      @change="saveBudgetCell(row)"
                      type="number"
                      step="0.01"
                      class="w-full px-2 py-1.5 rounded-lg border border-transparent hover:border-slate-300 focus:border-emerald-600 focus:bg-white bg-transparent text-xs font-mono font-bold text-right text-rose-800 outline-none"
                    />
                  </td>

                  <td class="p-1.5 text-center">
                    <button
                      type="button"
                      @click="removeBudgetRow(row)"
                      class="p-1.5 text-slate-400 hover:text-rose-600 rounded-lg hover:bg-rose-50 cursor-pointer transition"
                      title="Supprimer la ligne"
                    >
                      <i class="fa-solid fa-trash text-[11px]"></i>
                    </button>
                  </td>
                </tr>
              </tbody>

              <tfoot class="bg-slate-100 border-t-2 border-slate-300 font-black text-xs">
                <tr>
                  <td class="p-3 border-r border-slate-200 uppercase text-slate-900">TOTAL RECETTES</td>
                  <td class="p-3 border-r border-slate-200 text-right font-mono text-emerald-800">
                    {{ budgetTotals.revPlanned.toFixed(2) }} €
                  </td>
                  <td class="p-3 border-r-2 border-slate-300 text-right font-mono text-slate-900">
                    {{ budgetTotals.revActual.toFixed(2) }} €
                  </td>
                  <td class="p-3 border-r border-slate-200 uppercase text-slate-900">TOTAL DÉPENSES</td>
                  <td class="p-3 border-r border-slate-200 text-right font-mono text-amber-800">
                    {{ budgetTotals.expPlanned.toFixed(2) }} €
                  </td>
                  <td class="p-3 border-r border-slate-200 text-right font-mono text-rose-800">
                    {{ budgetTotals.expActual.toFixed(2) }} €
                  </td>
                  <td></td>
                </tr>
                <tr class="bg-emerald-50 border-t border-emerald-200">
                  <td colspan="2" class="p-3 border-r border-emerald-200 uppercase text-emerald-950">
                    BÉNÉFICE NET REVERSÉ À FRANCE ALZHEIMER 37 (PRÉVU)
                  </td>
                  <td class="p-3 border-r-2 border-emerald-300 text-right font-mono text-emerald-800">
                    {{ budgetTotals.netPlanned.toFixed(2) }} €
                  </td>
                  <td colspan="2" class="p-3 border-r border-emerald-200 uppercase text-emerald-950">
                    BÉNÉFICE NET RÉEL (RECETTES RÉELLES - DÉPENSES RÉELLES)
                  </td>
                  <td class="p-3 text-right font-mono text-emerald-900">
                    {{ budgetTotals.netActual.toFixed(2) }} €
                  </td>
                  <td></td>
                </tr>
              </tfoot>
            </table>
          </div>
        </div>
      </div>

      <div v-if="currentTab === 'budget_tresorerie' && canAccessTab('budget_tresorerie')" class="space-y-6 mt-6" >
        <div class="flex items-center justify-between flex-wrap gap-4">
          <div>
            <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-file-invoice-dollar text-emerald-600"></i>
              <span>Budget Matériel & Arbitrage Trésorerie</span>
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">
              Filtrez par colonne et arbitrez les dépenses demandées. Les matériels sponsorisés sont automatiquement exclus du coût.
            </p>
          </div>

          <div class="flex items-center gap-2.5">
            <button 
              @click="exportToExcel('tresorerie')" 
              class="px-4 py-2.5 bg-emerald-800 hover:bg-emerald-900 text-white font-bold text-xs rounded-xl shadow-2xs transition cursor-pointer flex items-center gap-2"
            >
              <i class="fa-solid fa-file-excel text-sm"></i>
              <span>Exporter Rapport Budgétaire (.csv)</span>
            </button>
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
          <div 
            v-for="b in budgetSummaryByPole" 
            :key="b.label"
            class="bg-white rounded-2xl border border-slate-200 p-5 shadow-xs flex flex-col justify-between"
          >
            <div>
              <div class="flex items-center justify-between mb-2">
                <span class="font-black text-sm uppercase tracking-wider text-slate-800">Pôle {{ b.label }}</span>
                <span class="text-xs bg-slate-100 px-2 py-0.5 rounded-full font-bold text-slate-600">
                  {{ b.count }} article(s)
                </span>
              </div>
              <div class="text-2xl font-black text-emerald-700 font-mono mt-1">
                {{ b.total.toFixed(2) }} €
              </div>
            </div>

            <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-500">
              <span>Budget validé (hors sponsors) :</span>
              <strong class="font-mono text-emerald-800 font-bold">{{ b.validatedTotal.toFixed(2) }} €</strong>
            </div>
          </div>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
          <div class="p-4 border-b border-slate-200 bg-slate-50 flex justify-between items-center flex-wrap gap-2">
            <span class="font-bold text-xs text-slate-700 uppercase tracking-wider">Demandes de dépenses et arbitrage financier ({{ filteredTresorerieRequests.length }})</span>
            <span class="text-xs font-semibold text-slate-500">Total estimé à payer : <strong class="text-emerald-700 font-mono">{{ totalEstimatedBudget.toFixed(2) }} €</strong></span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs">
              <thead>
                <tr class="bg-slate-50 border-b border-slate-200 text-slate-500 uppercase tracking-wider font-extrabold text-[10px]">
                  <th class="p-3 w-32">
                    <div class="mb-1.5">Pôle</div>
                    <select v-model="tresorColFilters.pole" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                      <option value="">Tous</option>
                      <option v-for="p in allPoles" :key="p.id" :value="p.id">{{ p.label }}</option>
                    </select>
                  </th>
                  <th class="p-3">
                    <div class="mb-1.5">Commande & Détails</div>
                    <input v-model="tresorColFilters.article" type="text" placeholder="Rechercher article, justification..." class="w-full px-2.5 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                  </th>
                  <th class="p-3 w-32">
                    <div class="mb-1.5">Prix indicatif</div>
                    <input v-model="tresorColFilters.prix" type="text" placeholder="Montant..." class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                  </th>
                  <th class="p-3 w-40">
                    <div class="mb-1.5">Avis Logistique</div>
                    <select v-model="tresorColFilters.avis_logistique" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                      <option value="">Tous</option>
                      <option value="en_attente">En attente</option>
                      <option value="valide">Validé</option>
                      <option value="refuse">Refusé</option>
                      <option value="sponsorise">Sponsorisé</option>
                    </select>
                  </th>
                  <th class="p-3 w-40">
                    <div class="mb-1.5">Avis Trésorerie</div>
                    <select v-model="tresorColFilters.avis_tresorerie" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                      <option value="">Tous</option>
                      <option value="en_attente">En attente</option>
                      <option value="valide">Validé</option>
                      <option value="refuse">Refusé</option>
                      <option value="sponsorise">Sponsorisé</option>
                    </select>
                  </th>
                  <th class="p-3 w-44">
                    <div class="mb-1.5">Sponsors</div>
                    <select v-model="tresorColFilters.statut_sponsor" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                      <option value="">Tous</option>
                      <option value="non_delegue">Non délégué</option>
                      <option value="en_attente">En attente</option>
                      <option value="en_recherche">En recherche</option>
                      <option value="sponsor_trouve">Sponsor trouvé</option>
                      <option value="non_finance">Non sponsorisé</option>
                      <option value="refuse">Refusé</option>
                    </select>
                  </th>
                  <th class="p-3 text-right w-24 align-top">
                    <div class="mb-1.5">Actions</div>
                    <button @click="resetTresorFilters" class="text-[10px] font-bold text-emerald-700 hover:underline normal-case cursor-pointer">
                      Réinitialiser
                    </button>
                  </th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
                <tr v-for="item in filteredTresorerieRequests" :key="item.id" class="hover:bg-slate-50/70 transition">
                  <td class="p-4 whitespace-nowrap align-top">
                    <span class="inline-block px-2.5 py-1 rounded-md text-[10px] font-black uppercase tracking-wider bg-slate-100 text-slate-700 border border-slate-200">
                      {{ item.pole }}
                    </span>
                    <div class="text-[10px] text-slate-400 mt-1">Par {{ item.demandeur }}</div>
                  </td>

                  <td class="p-4 align-top">
                    <div class="flex items-center gap-2 mb-1.5">
                      <span class="font-black text-slate-900 text-sm">{{ item.article }}</span>
                      <span class="px-2 py-0.5 bg-emerald-100 text-emerald-800 text-xs font-mono font-bold rounded-full">
                        x{{ item.quantite }}
                      </span>
                    </div>

                    <div class="p-2.5 bg-slate-50 border border-slate-200/80 rounded-xl text-slate-700 text-xs">
                      <div class="flex items-center gap-1 text-[10px] font-bold uppercase text-slate-500 mb-0.5">
                        <i class="fa-solid fa-circle-info text-emerald-600"></i>
                        <span>Justification du besoin :</span>
                      </div>
                      <p class="leading-relaxed whitespace-pre-wrap">{{ item.details }}</p>
                    </div>
                  </td>

                  <td class="p-4 whitespace-nowrap align-top">
                    <div v-if="item.statut_sponsor === 'sponsor_trouve'">
                      <span class="px-2 py-0.5 bg-emerald-50 text-emerald-800 border border-emerald-200 rounded text-[11px] font-bold">
                        0.00 € (Sponsorisé)
                      </span>
                    </div>
                    <div v-else-if="item.estimated_price !== null && item.estimated_price !== undefined">
                      <span class="font-mono font-bold text-emerald-800 bg-emerald-50 border border-emerald-200 px-2 py-0.5 rounded-md text-[11px]">
                        {{ Number(item.estimated_price).toFixed(2) }} € <span class="text-[9px] font-sans font-normal text-slate-500">/u</span>
                      </span>
                      <div class="text-[10px] text-slate-500 font-semibold mt-1">
                        Total : <strong class="text-slate-800 font-mono">{{ (Number(item.estimated_price) * item.quantite).toFixed(2) }} €</strong>
                      </div>
                    </div>
                    <span v-else class="text-slate-400 italic text-[11px]">Non renseigné</span>
                  </td>

                  <td class="p-4 align-top">
                    <div v-if="item.statut_sponsor === 'sponsor_trouve'" class="text-emerald-700 font-bold text-xs flex items-center gap-1.5">
                      <i class="fa-solid fa-circle-check"></i>
                      <span>Pris en charge sponsor</span>
                    </div>
                    <div v-else class="space-y-1.5">
                      <span :class="[decisionStatusList.find(s => s.id === (item.avis_logistique || item.status))?.badge, 'px-2.5 py-1 rounded-md text-[10px] font-bold border inline-block']">
                        {{ decisionStatusList.find(s => s.id === (item.avis_logistique || item.status))?.label }}
                      </span>
                      <p v-if="item.reponse_logistique" class="text-xs text-slate-600 bg-slate-50 p-2 rounded-lg border border-slate-200/60 italic leading-snug">
                        « {{ item.reponse_logistique }} »
                      </p>
                    </div>
                  </td>

                  <td class="p-4 align-top">
                    <div v-if="item.statut_sponsor === 'sponsor_trouve'" class="text-emerald-700 font-bold text-xs flex items-center gap-1.5">
                      <i class="fa-solid fa-circle-check"></i>
                      <span>0 € à décaisser</span>
                    </div>
                    <div v-else class="space-y-1.5">
                      <span :class="[decisionStatusList.find(s => s.id === (item.avis_tresorerie || 'en_attente'))?.badge, 'px-2.5 py-1 rounded-md text-[10px] font-bold border inline-block']">
                        {{ decisionStatusList.find(s => s.id === (item.avis_tresorerie || 'en_attente'))?.label }}
                      </span>
                      <p v-if="item.reponse_tresorerie" class="text-xs text-slate-600 bg-slate-50 p-2 rounded-lg border border-slate-200/60 italic leading-snug">
                        « {{ item.reponse_tresorerie }} »
                      </p>
                      <button 
                        @click="openDecisionModal(item, 'tresorerie')"
                        class="text-[11px] font-bold text-emerald-700 hover:underline cursor-pointer flex items-center gap-1 mt-1"
                      >
                        <i class="fa-solid fa-stamp text-[10px]"></i>
                        <span>Arbitrer (Trésorerie)</span>
                      </button>
                    </div>
                  </td>

                  <td class="p-4 align-top">
                    <div v-if="item.demande_sponsor">
                      <span v-if="item.statut_sponsor === 'sponsor_trouve'" class="px-2.5 py-1 rounded-md text-[10px] font-black bg-emerald-100 text-emerald-900 border border-emerald-300 inline-flex items-center gap-1 shadow-2xs">
                        <i class="fa-solid fa-circle-check text-emerald-600"></i>
                        <span>Sponsor trouvé</span>
                      </span>

                      <span v-else-if="item.statut_sponsor === 'en_recherche'" class="px-2.5 py-1 rounded-md text-[10px] font-bold bg-amber-50 text-amber-900 border border-amber-300 inline-flex items-center gap-1">
                        <i class="fa-solid fa-magnifying-glass text-amber-600 animate-pulse"></i>
                        <span>Recherche en cours</span>
                      </span>

                      <span v-else-if="item.statut_sponsor === 'non_finance'" class="px-2.5 py-1 rounded-md text-[10px] font-bold bg-slate-100 text-slate-700 border border-slate-300 inline-flex items-center gap-1">
                        <i class="fa-solid fa-triangle-exclamation text-amber-600"></i>
                        <span>Non sponsorisé</span>
                      </span>

                      <span v-else-if="item.statut_sponsor === 'refuse'" class="px-2.5 py-1 rounded-md text-[10px] font-bold bg-rose-50 text-rose-800 border border-rose-200 inline-flex items-center gap-1">
                        <i class="fa-solid fa-ban text-rose-500"></i>
                        <span>Refusé Sponsor</span>
                      </span>

                      <span v-else class="px-2.5 py-1 rounded-md text-[10px] font-bold bg-blue-50 text-blue-800 border border-blue-200 inline-flex items-center gap-1">
                        <i class="fa-regular fa-clock text-blue-500"></i>
                        <span>En attente</span>
                      </span>
                    </div>
                    <button 
                      v-else-if="canDelegateToSponsors"
                      @click="askSponsorsForMaterial(item)"
                      class="px-2.5 py-1 text-[11px] font-bold text-amber-800 bg-amber-50 hover:bg-amber-100 border border-amber-300 rounded-lg transition cursor-pointer flex items-center gap-1.5 shadow-2xs"
                      title="Déléguer ce besoin aux sponsors"
                    >
                      <i class="fa-solid fa-handshake"></i>
                      <span>Déléguer</span>
                    </button>
                    <span v-else class="text-slate-400 italic text-[11px]">Non délégué</span>
                  </td>

                  <td class="p-4 text-right whitespace-nowrap align-top">
                    <div class="flex items-center justify-end gap-1.5">
                      <button 
                        @click="openEditMaterialModal(item)"
                        class="text-slate-400 hover:text-emerald-700 p-1.5 rounded-lg hover:bg-emerald-50 transition cursor-pointer"
                        title="Modifier cette ligne"
                      >
                        <i class="fa-solid fa-pen text-xs"></i>
                      </button>
                      <button 
                        @click="deleteMaterialRequest(item.id)" 
                        class="text-slate-400 hover:text-rose-600 p-1.5 rounded-lg hover:bg-rose-50 transition cursor-pointer"
                        title="Supprimer la demande"
                      >
                        <i class="fa-solid fa-trash text-xs"></i>
                      </button>
                    </div>
                  </td>
                </tr>

                <tr v-if="filteredTresorerieRequests.length === 0">
                  <td colspan="7" class="p-10 text-center text-slate-400 italic text-xs">
                    Aucune ligne ne correspond aux filtres sélectionnés.
                  </td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <!-- ================= VUE ANNUAIRE PROSPECTION SPONSORS (ONGLET PRINCIPAL) ================= -->
      <div v-if="currentTab === 'annuaire_sponsors' && canAccessTab('annuaire_sponsors')" class="bg-white rounded-2xl border border-slate-200 shadow-xs p-6 space-y-4">
        <div class="flex items-center justify-between flex-wrap gap-4">
          <div>
            <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-address-book text-emerald-600"></i>
              <span>Annuaire Prospection Entreprises ({{ filteredProspects.length }})</span>
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">
              Suivi des démarches, contacts de l'association et statut des négociations.
            </p>
          </div>

          <div class="flex items-center gap-2.5 flex-wrap">
            <button
              @click="resetProspectFilters"
              class="px-3.5 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs rounded-xl transition cursor-pointer"
            >
              Réinitialiser les filtres
            </button>
            <button 
              @click="openCreateProspect" 
              class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl shadow-xs transition cursor-pointer flex items-center gap-2"
            >
              <i class="fa-solid fa-plus"></i>
              <span>Ajouter une entreprise</span>
            </button>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-slate-500 uppercase tracking-wider font-extrabold text-[10px]">
                <th class="p-3">
                  <div class="mb-1.5">Entreprise & Adresse</div>
                  <input v-model="prospectColFilters.entreprise" type="text" placeholder="Nom, ville, note..." class="w-full px-2.5 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                </th>
                <th class="p-3">
                  <div class="mb-1.5">Interlocuteur</div>
                  <input v-model="prospectColFilters.contact" type="text" placeholder="Filtrer nom..." class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                </th>
                <th class="p-3">
                  <div class="mb-1.5">Contact Asso</div>
                  <input v-model="prospectColFilters.contact_asso" type="text" placeholder="Membre asso..." class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                </th>
                <th class="p-3">
                  <div class="mb-1.5">Coordonnées</div>
                  <input v-model="prospectColFilters.coordonnees" type="text" placeholder="Tél ou email..." class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                </th>
                <th class="p-3">
                  <div class="mb-1.5">Responsable</div>
                  <input v-model="prospectColFilters.responsable" type="text" placeholder="Qui contacte..." class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                </th>
                <th class="p-3 w-36">
                  <div class="mb-1.5">Statut</div>
                  <select v-model="prospectColFilters.statut" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                    <option value="">Tous</option>
                    <option v-for="st in prospectStatusList" :key="st.id" :value="st.id">{{ st.label }}</option>
                  </select>
                </th>
                <th class="p-3 text-right w-20 align-top">Actions</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr v-for="item in filteredProspects" :key="item.id" class="hover:bg-slate-50/70 transition">
                <td class="p-3.5 align-top">
                  <div class="font-extrabold text-slate-900 text-sm">{{ item.nom_entreprise }}</div>
                  <div v-if="item.adresse_postale" class="text-[11px] text-slate-500 flex items-start gap-1 mt-0.5 max-w-xs">
                    <i class="fa-solid fa-location-dot text-slate-400 mt-0.5 text-[10px]"></i>
                    <span>{{ item.adresse_postale }}</span>
                  </div>
                  <p v-if="item.notes" class="text-[10px] text-slate-500 italic mt-1 bg-slate-50 p-1.5 rounded border border-slate-200/50">
                    Note : {{ item.notes }}
                  </p>
                </td>

                <td class="p-3.5 align-top">
                  <span v-if="item.nom_contact" class="font-bold text-slate-800">{{ item.nom_contact }}</span>
                  <span v-else class="text-slate-400 italic">Non spécifié</span>
                </td>

                <td class="p-3.5 align-top">
                  <span v-if="item.contact_asso" class="px-2 py-0.5 rounded-md bg-emerald-50 text-emerald-800 border border-emerald-200 font-bold text-[10px] inline-flex items-center gap-1">
                    <i class="fa-solid fa-user-tag text-[9px]"></i>
                    {{ item.contact_asso }}
                  </span>
                  <span v-else class="text-slate-400 italic">Aucun</span>
                </td>

                <td class="p-3.5 align-top space-y-1">
                  <div v-if="item.telephone">
                    <a :href="`tel:${item.telephone}`" class="text-slate-700 hover:text-emerald-700 font-medium flex items-center gap-1.5">
                      <i class="fa-solid fa-phone text-[10px] text-slate-400"></i>
                      <span>{{ item.telephone }}</span>
                    </a>
                  </div>
                  <div v-if="item.email">
                    <a :href="`mailto:${item.email}`" class="text-emerald-700 hover:underline font-medium flex items-center gap-1.5">
                      <i class="fa-regular fa-envelope text-[10px]"></i>
                      <span class="truncate max-w-[160px]">{{ item.email }}</span>
                    </a>
                  </div>
                  <div v-if="!item.telephone && !item.email" class="text-slate-400 italic">Non renseigné</div>
                </td>

                <td class="p-3.5 align-top">
                  <span v-if="item.responsable" class="font-semibold text-slate-800 text-[11px] bg-slate-100 px-2 py-0.5 rounded">
                    {{ item.responsable }}
                  </span>
                  <span v-else class="text-slate-400 italic">Non assigné</span>
                </td>

                <td class="p-3.5 align-top whitespace-nowrap">
                  <span :class="[prospectStatusList.find(s => s.id === item.statut)?.badge, 'px-2 py-0.5 rounded text-[10px] font-bold border inline-block']">
                    {{ prospectStatusList.find(s => s.id === item.statut)?.label || item.statut }}
                  </span>
                </td>

                <td class="p-3.5 text-right align-top whitespace-nowrap">
                  <div class="flex items-center justify-end gap-1.5">
                    <button @click="openEditProspect(item)" class="text-slate-400 hover:text-emerald-700 p-1.5 rounded-lg hover:bg-emerald-50 transition cursor-pointer" title="Modifier">
                      <i class="fa-solid fa-pen text-xs"></i>
                    </button>
                    <button @click="deleteProspect(item.id)" class="text-slate-400 hover:text-rose-600 p-1.5 rounded-lg hover:bg-rose-50 transition cursor-pointer" title="Supprimer">
                      <i class="fa-solid fa-trash text-xs"></i>
                    </button>
                  </div>
                </td>
              </tr>

              <tr v-if="filteredProspects.length === 0">
                <td colspan="7" class="p-8 text-center text-slate-400 italic text-xs">
                  Aucune entreprise ne correspond aux filtres sélectionnés.
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- ================= VUE BESOINS À SPONSORISER (ONGLET PRINCIPAL) ================= -->
      <div v-if="currentTab === 'besoins_sponsors' && canAccessTab('besoins_sponsors')" class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-4">
        <div class="flex items-center justify-between flex-wrap gap-4">
          <div>
            <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-handshake text-emerald-600"></i>
              <span>Besoins matériels à faire sponsoriser ({{ filteredSponsorMaterialRequests.length }})</span>
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">
              Acceptez la mission de prospection, puis confirmez dès qu'une entreprise finance le matériel.
            </p>
          </div>

          <div class="flex items-center gap-2.5 flex-wrap">
            <button
              @click="resetSponsorReqFilters"
              class="px-3.5 py-2.5 bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-xs rounded-xl transition cursor-pointer"
            >
              Réinitialiser les filtres
            </button>

            <button 
              @click="exportToExcel('sponsor_besoins')" 
              class="px-3.5 py-2.5 bg-emerald-800 hover:bg-emerald-900 text-white font-bold text-xs rounded-xl shadow-2xs transition cursor-pointer flex items-center gap-2"
            >
              <i class="fa-solid fa-file-excel text-sm"></i>
              <span>Exporter Suivi Sponsoring (.csv)</span>
            </button>
          </div>
        </div>

        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs">
            <thead>
              <tr class="bg-slate-50 border-b border-slate-200 text-slate-500 uppercase tracking-wider font-extrabold text-[10px]">
                <th class="p-3 w-32">
                  <div class="mb-1.5">Pôle</div>
                  <select v-model="sponsorReqColFilters.pole" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                    <option value="">Tous</option>
                    <option v-for="p in allPoles" :key="p.id" :value="p.id">{{ p.label }}</option>
                  </select>
                </th>
                <th class="p-3">
                  <div class="mb-1.5">Matériel</div>
                  <input v-model="sponsorReqColFilters.article" type="text" placeholder="Rechercher matériel..." class="w-full px-2.5 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                </th>
                <th class="p-3">
                  <div class="mb-1.5">Justification</div>
                  <input v-model="sponsorReqColFilters.details" type="text" placeholder="Filtrer détails..." class="w-full px-2.5 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                </th>
                <th class="p-3 w-32">
                  <div class="mb-1.5">Coût estimé</div>
                  <input v-model="sponsorReqColFilters.cout" type="text" placeholder="Montant..." class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-normal text-slate-700 normal-case" />
                </th>
                <th class="p-3 w-44">
                  <div class="mb-1.5">Étape Sponsoring</div>
                  <select v-model="sponsorReqColFilters.statut" class="w-full px-2 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-medium text-slate-700 normal-case">
                    <option value="">Toutes</option>
                    <option value="en_attente">Nouveau besoin</option>
                    <option value="en_recherche">Recherche en cours</option>
                    <option value="sponsor_trouve">Sponsor trouvé</option>
                    <option value="non_finance">Non sponsorisé</option>
                    <option value="refuse">Refusé</option>
                  </select>
                </th>
                <th class="p-3 text-right align-top">Actions Sponsors</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr v-for="req in filteredSponsorMaterialRequests" :key="req.id" class="hover:bg-slate-50/70 transition">
                <td class="p-3 font-bold uppercase text-[11px] text-slate-700">{{ req.pole }}</td>
                <td class="p-3 font-extrabold text-slate-900">
                  {{ req.article }} <span class="text-slate-500 font-mono">(x{{ req.quantite }})</span>
                </td>
                <td class="p-3 text-slate-600 max-w-xs leading-relaxed">{{ req.details }}</td>
                <td class="p-3 font-mono font-bold text-emerald-800">
                  {{ req.estimated_price ? `${(req.estimated_price * req.quantite).toFixed(2)} €` : '—' }}
                </td>

                <td class="p-3">
                  <span v-if="req.statut_sponsor === 'sponsor_trouve'" class="px-2 py-0.5 rounded text-[10px] font-black bg-emerald-100 text-emerald-900 border border-emerald-300 inline-flex items-center gap-1">
                    <i class="fa-solid fa-circle-check text-emerald-600"></i>
                    <span>Sponsor trouvé (Validé)</span>
                  </span>

                  <span v-else-if="req.statut_sponsor === 'en_recherche'" class="px-2 py-0.5 rounded text-[10px] font-bold bg-amber-50 text-amber-900 border border-amber-300 inline-flex items-center gap-1">
                    <i class="fa-solid fa-magnifying-glass text-amber-600"></i>
                    <span>Recherche en cours</span>
                  </span>

                  <span v-else-if="req.statut_sponsor === 'non_finance'" class="px-2 py-0.5 rounded text-[10px] font-bold bg-slate-100 text-slate-700 border border-slate-300 inline-flex items-center gap-1">
                    <i class="fa-solid fa-triangle-exclamation text-amber-600"></i>
                    <span>Non sponsorisé</span>
                  </span>

                  <span v-else-if="req.statut_sponsor === 'refuse'" class="px-2 py-0.5 rounded text-[10px] font-bold bg-rose-50 text-rose-800 border border-rose-200 inline-flex items-center gap-1">
                    <i class="fa-solid fa-ban text-rose-500"></i>
                    <span>Refusé</span>
                  </span>

                  <span v-else class="px-2 py-0.5 rounded text-[10px] font-bold bg-blue-50 text-blue-800 border border-blue-200">
                    Nouveau besoin
                  </span>
                </td>

                <td class="p-3 text-right whitespace-nowrap">
                  <div v-if="req.statut_sponsor === 'en_attente'" class="flex items-center justify-end gap-1.5">
                    <button 
                      @click="handleSponsorResponse(req, 'accepte_recherche')"
                      class="px-2.5 py-1 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-lg transition cursor-pointer flex items-center gap-1"
                    >
                      <i class="fa-solid fa-check"></i>
                      <span>Chercher un sponsor</span>
                    </button>
                    <button 
                      @click="handleSponsorResponse(req, 'refuse')"
                      class="px-2.5 py-1 bg-rose-600 hover:bg-rose-700 text-white font-bold rounded-lg transition cursor-pointer flex items-center gap-1"
                    >
                      <i class="fa-solid fa-xmark"></i>
                      <span>Refuser</span>
                    </button>
                  </div>

                  <div v-else-if="req.statut_sponsor === 'en_recherche'" class="flex items-center justify-end gap-1.5">
                    <button 
                      @click="handleSponsorResponse(req, 'trouve')"
                      class="px-2.5 py-1 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-lg transition cursor-pointer flex items-center gap-1 shadow-2xs"
                    >
                      <i class="fa-solid fa-award"></i>
                      <span>Sponsor trouvé !</span>
                    </button>
                    <button 
                      @click="handleSponsorResponse(req, 'abandon')"
                      class="px-2.5 py-1 text-[11px] font-bold text-slate-600 bg-slate-100 hover:bg-slate-200 rounded-lg transition cursor-pointer"
                    >
                      <span>Abandonner</span>
                    </button>
                  </div>

                  <div v-else-if="req.statut_sponsor === 'sponsor_trouve'" class="flex items-center justify-end gap-2">
                    <span class="text-[11px] font-black text-emerald-700">Validé</span>
                    <button 
                      @click="handleSponsorResponse(req, 'abandon')"
                      class="text-[10px] text-slate-400 hover:text-rose-600 hover:underline cursor-pointer"
                    >
                      Désistement ?
                    </button>
                  </div>

                  <div v-else class="flex items-center justify-end gap-1.5">
                    <button 
                      @click="handleSponsorResponse(req, 'accepte_recherche')"
                      class="px-2.5 py-1 text-[11px] font-bold text-emerald-700 bg-emerald-50 hover:bg-emerald-100 rounded-lg transition cursor-pointer"
                    >
                      Retenter la recherche
                    </button>
                  </div>
                </td>
              </tr>

              <tr v-if="filteredSponsorMaterialRequests.length === 0">
                <td colspan="6" class="p-10 text-center text-slate-400 italic text-xs">
                  Aucun besoin matériel ne correspond aux filtres sélectionnés.
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
      <!-- ================= VUE MUR DE MESSAGES ================= -->
<div
  v-if="currentTab === 'mur_messages' && canAccessTab('mur_messages')"
  class="bg-white rounded-2xl border border-slate-200 p-6 space-y-5"
>
  <div class="flex items-center justify-between flex-wrap gap-2">
    <div>
      <h3 class="text-xl font-black text-slate-900 flex items-center gap-2">
        <i class="fa-solid fa-heart text-rose-500"></i>
        <span>Mur de messages & Soutiens ({{ wallMessages.length }})</span>
      </h3>
      <p class="text-sm text-slate-500 mt-0.5">
        Messages écrits et audio reçus via le formulaire public (conservés uniquement en interne).
      </p>
    </div>
  </div>

  <div v-if="wallMessages.length === 0" class="text-sm text-slate-500 py-8 text-center">
    Aucun message reçu pour le moment.
  </div>

  <div v-else class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
    <div
      v-for="msg in wallMessages"
      :key="msg.id"
      class="rounded-2xl border border-slate-200 bg-slate-50 p-4 flex flex-col justify-between gap-3"
    >
      <div class="space-y-2">
        <div class="flex items-start justify-between gap-2">
          <div>
            <p class="font-black text-slate-900 text-sm">
              {{ msg.author_name || 'Anonyme' }}
            </p>
            <p class="text-[11px] text-slate-400">
              {{ new Date(msg.created_at).toLocaleString('fr-FR', { dateStyle: 'short', timeStyle: 'short' }) }}
            </p>
          </div>

          <span class="px-2 py-0.5 rounded-full text-[10px] font-bold bg-emerald-50 text-[#1f7a4c] border border-emerald-200 whitespace-nowrap">
            {{ recipientLabels[msg.recipient] || msg.recipient }}
          </span>
        </div>

        <!-- Message texte -->
        <p
          v-if="msg.message_type !== 'audio' && msg.content"
          class="bg-white rounded-xl border border-slate-200 p-3 text-sm text-slate-700 whitespace-pre-wrap"
        >
          {{ msg.content }}
        </p>

        <!-- Message audio -->
        <div
          v-else-if="msg.audio_path"
          class="bg-white rounded-xl border border-slate-200 p-3 space-y-1.5"
        >
          <p class="text-xs font-bold text-[#1e6091] truncate">
            <i class="fa-solid fa-microphone mr-1"></i>
            {{ msg.audio_filename || 'Message audio' }}
          </p>
          <audio
            v-if="audioUrls[msg.id]"
            :src="audioUrls[msg.id]"
            controls
            class="w-full h-9"
          ></audio>
          <p v-else class="text-[11px] text-slate-400">Chargement de l'audio...</p>
        </div>

        <p v-else class="text-xs italic text-slate-400">
          (Aucun contenu)
        </p>
      </div>

      <div class="flex justify-end pt-1">
        <button
          @click="deleteWallMessage(msg.id, msg.audio_path)"
          class="text-slate-400 hover:text-rose-600 transition cursor-pointer p-1.5"
          title="Supprimer le message"
        >
          <i class="fa-solid fa-trash text-sm"></i>
        </button>
      </div>
    </div>
  </div>
</div>
      <!-- ================= VUE GESTION SITE (PRÉSIDENT / VICE-PRÉSIDENTE UNIQUEMENT) ================= -->
      <div v-if="currentTab === 'gestion_site' && canAccessTab('gestion_site')" class="space-y-8">
        <!-- Bloc 0 : Visibilité de la Galerie Photos sur le site -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs flex items-center justify-between flex-wrap gap-4">
          <div>
            <h3 class="text-base font-black text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-camera-retro text-emerald-600"></i>
              <span>Affichage de la section Galerie Photos sur le site</span>
            </h3>
            <p class="text-xs text-slate-500 mt-0.5">
              Activez cette option après la course pour rendre visibles les photos déposées par le Pôle Animation ({{ eventPhotos.length }} photo(s) prête(s)).
            </p>
          </div>

          <button
            @click="togglePhotoSectionVisibility"
            :class="showPhotoSection ? 'bg-emerald-700 hover:bg-emerald-800 text-white' : 'bg-slate-200 hover:bg-slate-300 text-slate-700'"
            class="px-5 py-2.5 rounded-xl font-bold text-xs transition cursor-pointer flex items-center gap-2 shadow-2xs"
          >
            <i :class="showPhotoSection ? 'fa-solid fa-eye' : 'fa-solid fa-eye-slash'"></i>
            <span>{{ showPhotoSection ? 'Section visible sur le site' : 'Section masquée (cliquez pour activer)' }}</span>
          </button>
        </div>

        <!-- Bloc 1 : Lien HelloAsso -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs">
          <h3 class="text-base font-black text-slate-900 flex items-center gap-2 mb-1">
            <i class="fa-solid fa-link text-emerald-600"></i>
            <span>Lien d'inscription HelloAsso</span>
          </h3>
          <p class="text-xs text-slate-500 mb-4">Ce lien est utilisé par les boutons « S'inscrire » de la section Épreuves.</p>

          <div class="flex flex-col sm:flex-row gap-3">
            <input
              v-model="helloAssoSetting"
              type="url"
              placeholder="https://www.helloasso.com/..."
              class="flex-1 px-4 py-2.5 rounded-xl border border-slate-300 text-xs font-mono outline-none focus:border-emerald-600"
            />
            <button
              @click="saveHelloAssoUrl"
              class="px-5 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl transition cursor-pointer"
            >
              Enregistrer le lien
            </button>
          </div>
        </div>

        <!-- Bloc 2 : Organisation du Programme de la Journée -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
          <div class="flex items-center justify-between flex-wrap gap-4">
            <div>
              <h3 class="text-lg font-black text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-calendar-day text-amber-500"></i>
                <span>Organisation du Programme de la Journée</span>
              </h3>
              <p class="text-xs text-slate-500 mt-0.5">
                Modifiez les horaires, les intitulés et réorganisez l'ordre d'apparition sur le site.
              </p>
            </div>

            <div class="flex items-center gap-3 flex-wrap">
              <div class="inline-flex p-1 bg-slate-100 rounded-xl border border-slate-200">
                <button
                  @click="programPeriodFilter = 'matin'"
                  :class="programPeriodFilter === 'matin' ? 'bg-white text-emerald-700 font-bold shadow-2xs' : 'text-slate-600'"
                  class="px-3.5 py-1.5 rounded-lg text-xs transition cursor-pointer"
                >
                  Matinée
                </button>
                <button
                  @click="programPeriodFilter = 'aprem'"
                  :class="programPeriodFilter === 'aprem' ? 'bg-white text-emerald-700 font-bold shadow-2xs' : 'text-slate-600'"
                  class="px-3.5 py-1.5 rounded-lg text-xs transition cursor-pointer"
                >
                  Après-midi
                </button>
              </div>

              <button
                @click="openCreateProgram"
                class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl shadow-xs transition cursor-pointer flex items-center gap-1.5"
              >
                <i class="fa-solid fa-plus"></i>
                <span>Ajouter un moment</span>
              </button>
            </div>
          </div>

          <div class="space-y-2.5">
            <div
              v-for="(item, index) in filteredProgramItems"
              :key="item.id"
              class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-4 hover:bg-white transition"
            >
              <div class="flex items-center gap-3 sm:gap-4">
                <div class="flex flex-col gap-1">
                  <button
                    @click="moveProgramItem(index, -1)"
                    :disabled="index === 0"
                    class="w-6 h-6 rounded bg-white border border-slate-300 text-slate-600 hover:text-emerald-700 disabled:opacity-30 flex items-center justify-center cursor-pointer text-[10px]"
                    title="Monter"
                  >
                    <i class="fa-solid fa-chevron-up"></i>
                  </button>
                  <button
                    @click="moveProgramItem(index, 1)"
                    :disabled="index === filteredProgramItems.length - 1"
                    class="w-6 h-6 rounded bg-white border border-slate-300 text-slate-600 hover:text-emerald-700 disabled:opacity-30 flex items-center justify-center cursor-pointer text-[10px]"
                    title="Descendre"
                  >
                    <i class="fa-solid fa-chevron-down"></i>
                  </button>
                </div>

                <span class="font-mono font-black text-xs text-emerald-800 bg-emerald-100 px-2.5 py-1 rounded-lg w-20 sm:w-24 text-center flex-shrink-0">
                  {{ item.time_label }}
                </span>

                <div>
                  <div class="flex items-center gap-2 flex-wrap">
                    <span v-if="item.tag" class="text-[10px] uppercase font-bold bg-slate-700 text-white px-2 py-0.5 rounded">
                      {{ item.tag }}
                    </span>
                    <h4 class="font-bold text-slate-900 text-sm">{{ item.title }}</h4>
                  </div>
                  <p v-if="item.description" class="text-xs text-slate-500 mt-0.5">{{ item.description }}</p>
                </div>
              </div>

              <div class="flex items-center gap-1.5 flex-shrink-0">
                <button
                  @click="openEditProgram(item)"
                  class="p-2 text-slate-400 hover:text-emerald-700 rounded-lg hover:bg-emerald-50 cursor-pointer"
                  title="Modifier"
                >
                  <i class="fa-solid fa-pen text-xs"></i>
                </button>
                <button
                  @click="deleteProgramItem(item.id)"
                  class="p-2 text-slate-400 hover:text-rose-600 rounded-lg hover:bg-rose-50 cursor-pointer"
                  title="Supprimer"
                >
                  <i class="fa-solid fa-trash text-xs"></i>
                </button>
              </div>
            </div>

            <div v-if="filteredProgramItems.length === 0" class="text-center py-8 text-slate-400 text-xs italic">
              Aucun créneau enregistré dans la base pour cette période (les horaires par défaut s'affichent sur le site).
            </div>
          </div>
        </div>

        <!-- Bloc 3 : Organisation du Village Solidaire -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-6">
          <div class="flex items-center justify-between flex-wrap gap-4">
            <div>
              <h3 class="text-lg font-black text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-tent text-emerald-600"></i>
                <span>Organisation du Village Solidaire ({{ sortedVillageItems.length }})</span>
              </h3>
              <p class="text-xs text-slate-500 mt-0.5">
                Personnalisez la mise en page globale, ajoutez des logos en proportions réelles et réordonnez les stands.
              </p>
            </div>

            <button
              @click="openCreateVillage"
              class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl shadow-xs transition cursor-pointer flex items-center gap-1.5"
            >
              <i class="fa-solid fa-plus"></i>
              <span>Ajouter un stand / activité</span>
            </button>
          </div>

          <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
            <div class="flex items-center justify-between">
              <span class="text-xs font-black uppercase tracking-wider text-slate-700 flex items-center gap-1.5">
                <i class="fa-solid fa-sliders text-emerald-600"></i>
                <span>Paramètres d'espace & de mise en page</span>
              </span>
              <button
                @click="saveVillageLayoutConfig"
                class="px-3.5 py-1.5 bg-slate-900 hover:bg-slate-800 text-white font-bold text-[11px] rounded-lg transition cursor-pointer"
              >
                Appliquer le visuel
              </button>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-3">
              <div>
                <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Répartition des colonnes</label>
                <select v-model="villageLayoutConfig.split" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option value="50-50">50% Gauche / 50% Droite</option>
                  <option value="40-60">40% Gauche / 60% Droite</option>
                  <option value="stacked">Superposé (Pleine largeur)</option>
                </select>
              </div>

              <div>
                <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Colonnes grille droite</label>
                <select v-model="villageLayoutConfig.rightCols" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option value="2">2 colonnes (2×2)</option>
                  <option value="3">3 colonnes (3×2)</option>
                </select>
              </div>

              <div>
                <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Espacement vertical</label>
                <select v-model="villageLayoutConfig.spacing" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option value="compact">Compact</option>
                  <option value="normal">Équilibré (Défaut)</option>
                  <option value="relaxed">Aéré (Grand espace)</option>
                </select>
              </div>

              <div>
                <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Écart entre les cartes</label>
                <select v-model="villageLayoutConfig.gapSize" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option value="tight">Serré</option>
                  <option value="normal">Standard</option>
                  <option value="wide">Espacé</option>
                </select>
              </div>

              <div>
                <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Style des cartes</label>
                <select v-model="villageLayoutConfig.cardStyle" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option value="glass">Translucide (Verre)</option>
                  <option value="solid">Opaque contrasté</option>
                  <option value="bordered">Bordure émeraude marquée</option>
                </select>
              </div>

              <div>
                <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Ambiance couleur</label>
                <select v-model="villageLayoutConfig.theme" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option value="dark">Vert Nuit Sombre (#07291b)</option>
                  <option value="forest">Vert Forêt Dégradé</option>
                  <option value="light">Fond Clair Damier</option>
                </select>
              </div>
            </div>
          </div>

          <div class="space-y-2.5">
            <div
              v-for="(item, index) in sortedVillageItems"
              :key="item.id"
              class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-4 hover:bg-white transition"
            >
              <div class="flex items-center gap-3 sm:gap-4">
                <div class="flex flex-col gap-1">
                  <button
                    @click="moveVillageItem(index, -1)"
                    :disabled="index === 0"
                    class="w-6 h-6 rounded bg-white border border-slate-300 text-slate-600 hover:text-emerald-700 disabled:opacity-30 flex items-center justify-center cursor-pointer text-[10px]"
                    title="Monter"
                  >
                    <i class="fa-solid fa-chevron-up"></i>
                  </button>
                  <button
                    @click="moveVillageItem(index, 1)"
                    :disabled="index === sortedVillageItems.length - 1"
                    class="w-6 h-6 rounded bg-white border border-slate-300 text-slate-600 hover:text-emerald-700 disabled:opacity-30 flex items-center justify-center cursor-pointer text-[10px]"
                    title="Descendre"
                  >
                    <i class="fa-solid fa-chevron-down"></i>
                  </button>
                </div>

                <div class="h-12 min-w-[48px] max-w-[96px] px-1.5 rounded-xl bg-white text-emerald-800 flex items-center justify-center flex-shrink-0 overflow-hidden border border-slate-200 shadow-2xs">
                  <img
                    v-if="item.image_url"
                    :src="item.image_url"
                    :alt="item.title"
                    :class="item.logo_fit === 'cover' ? 'w-12 h-12 object-cover rounded-lg' : 'max-h-10 max-w-full w-auto h-auto object-contain'"
                  />
                  <i v-else :class="['fa-solid', item.icon || 'fa-tent', 'text-lg']"></i>
                </div>

                <div>
                  <div class="flex items-center gap-2 flex-wrap">
                    <h4 class="font-bold text-slate-900 text-sm">{{ item.title }}</h4>
                    <span
                      class="text-[10px] uppercase font-extrabold px-2 py-0.5 rounded border"
                      :class="item.layout_zone === 'left'
                        ? 'bg-amber-50 text-amber-800 border-amber-200'
                        : item.layout_zone === 'right'
                          ? 'bg-sky-50 text-sky-800 border-sky-200'
                          : 'bg-slate-200 text-slate-700 border-slate-300'"
                    >
                      {{ item.layout_zone === 'left' ? 'Bandeau Gauche' : item.layout_zone === 'right' ? 'Grille Droite' : 'Auto' }}
                    </span>
                    <span v-if="item.is_wide" class="text-[10px] uppercase font-bold px-2 py-0.5 rounded bg-purple-50 text-purple-800 border border-purple-200">
                      Carte Large (2 col.)
                    </span>
                  </div>
                  <p v-if="item.description" class="text-xs text-slate-500 mt-0.5 line-clamp-2">{{ item.description }}</p>
                </div>
              </div>

              <div class="flex items-center gap-1.5 flex-shrink-0">
                <button
                  @click="openEditVillage(item)"
                  class="p-2 text-slate-400 hover:text-emerald-700 rounded-lg hover:bg-emerald-50 cursor-pointer"
                  title="Modifier"
                >
                  <i class="fa-solid fa-pen text-xs"></i>
                </button>
                <button
                  @click="deleteVillageItem(item.id)"
                  class="p-2 text-slate-400 hover:text-rose-600 rounded-lg hover:bg-rose-50 cursor-pointer"
                  title="Supprimer"
                >
                  <i class="fa-solid fa-trash text-xs"></i>
                </button>
              </div>
            </div>

            <div v-if="sortedVillageItems.length === 0" class="text-center py-8 text-slate-400 text-xs italic">
              Aucune activité personnalisée enregistrée (les 4 cartes par défaut s'affichent sur le site).
            </div>
          </div>
        </div>

        <!-- Bloc 4 : Partenaires Officiels Affichés sur le Site -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs">
          <div class="flex items-center justify-between mb-6 flex-wrap gap-3">
            <div>
              <h3 class="text-lg font-black text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-star text-amber-500"></i>
                <span>Partenaires Officiels Affichés sur le Site ({{ sponsors.length }})</span>
              </h3>
              <p class="text-xs text-slate-500 mt-0.5">
                Visibles directement sur la page d'accueil publique pour les visiteurs et coureurs.
              </p>
            </div>
            <button 
              @click="openCreateSponsor" 
              class="px-4 py-2.5 bg-amber-500 hover:bg-amber-600 text-white text-xs font-bold rounded-xl shadow-xs transition cursor-pointer flex items-center gap-1.5"
            >
              <i class="fa-solid fa-plus"></i>
              <span>Ajouter au site public</span>
            </button>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <div v-for="s in sponsors" :key="s.id" class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-3">
              <div class="flex items-center gap-3 overflow-hidden">
                <img v-if="s.logo_url" :src="s.logo_url" class="w-10 h-10 object-contain rounded-lg bg-white p-1 border border-slate-200 flex-shrink-0" />
                <div class="w-10 h-10 rounded-lg bg-emerald-100 text-emerald-800 flex items-center justify-center font-bold text-sm flex-shrink-0" v-else>
                  {{ s.nom.substring(0, 2).toUpperCase() }}
                </div>
                <div class="truncate">
                  <h4 class="font-bold text-slate-900 text-xs truncate">{{ s.nom }}</h4>
                  <a v-if="s.website_url" :href="s.website_url" target="_blank" class="text-[11px] text-emerald-700 hover:underline truncate block">{{ s.website_url }}</a>
                </div>
              </div>
              <div class="flex items-center gap-1 flex-shrink-0">
                <button @click="openEditSponsor(s)" class="p-1.5 text-slate-400 hover:text-emerald-700 cursor-pointer"><i class="fa-solid fa-pen text-xs"></i></button>
                <button @click="deleteSponsor(s.id)" class="p-1.5 text-slate-400 hover:text-rose-600 cursor-pointer"><i class="fa-solid fa-trash text-xs"></i></button>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- ================= VUE PHOTOS (PÔLE ANIMATION) ================= -->
      <div v-if="currentTab === 'photos' && canAccessTab('photos')" class="space-y-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
          <div class="flex items-center justify-between flex-wrap gap-3">
            <div>
              <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-camera text-emerald-600"></i>
                <span>Galerie Photos de l'Événement ({{ eventPhotos.length }})</span>
              </h2>
              <p class="text-xs text-slate-500 mt-0.5">
                Déposez les photos et renseignez les numéros de dossards visibles pour permettre aux participants de se retrouver facilement.
              </p>
            </div>

            <span
              :class="showPhotoSection ? 'bg-emerald-100 text-emerald-900 border-emerald-200' : 'bg-slate-100 text-slate-600 border-slate-200'"
              class="px-3 py-1.5 rounded-xl border text-xs font-bold flex items-center gap-1.5"
            >
              <i :class="showPhotoSection ? 'fa-solid fa-eye text-emerald-600' : 'fa-solid fa-eye-slash text-slate-400'"></i>
              <span>{{ showPhotoSection ? 'Visible sur le site public' : 'En attente de publication (Direction)' }}</span>
            </span>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50 border-2 border-dashed border-emerald-300 space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Catégorie</label>
                <select v-model="newPhotoCategory" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600">
                  <option v-for="cat in photoCategories" :key="cat.id" :value="cat.id">{{ cat.label }}</option>
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Numéros de dossards (optionnel)</label>
                <input
                  v-model="newPhotoBibs"
                  type="text"
                  placeholder="Ex: 14, 108, 245 (séparés par virgule)"
                  class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-mono outline-none focus:border-emerald-600 bg-white"
                />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Légende commune (optionnel)</label>
                <input
                  v-model="newPhotoCaption"
                  type="text"
                  placeholder="Ex: Passage au km 5, Podium 10 km..."
                  class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600 bg-white"
                />
              </div>
            </div>

            <label class="w-full py-4 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl transition cursor-pointer flex items-center justify-center gap-2 shadow-xs">
              <i :class="uploadingPhotos ? 'fa-solid fa-circle-notch fa-spin' : 'fa-solid fa-cloud-arrow-up text-base'"></i>
              <span>{{ uploadingPhotos ? 'Envoi des photos en cours...' : 'Sélectionner et importer une ou plusieurs photos' }}</span>
              <input
                type="file"
                accept="image/*"
                multiple
                :disabled="uploadingPhotos"
                @change="handlePhotoFilesUpload"
                class="hidden"
              />
            </label>
          </div>

          <div class="flex items-center justify-between gap-3 pt-2 flex-wrap">
            <div class="relative w-full sm:w-72">
              <i class="fa-solid fa-hashtag absolute left-3 top-1/2 -translate-y-1/2 text-slate-400 text-xs"></i>
              <input
                v-model="adminPhotoBibFilter"
                type="text"
                placeholder="Filtrer par n° de dossard ou légende..."
                class="w-full pl-8 pr-3 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
              />
            </div>
            <span class="text-xs text-slate-500">{{ filteredAdminPhotos.length }} photo(s) affichée(s)</span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-4">
            <div
              v-for="photo in filteredAdminPhotos"
              :key="photo.id"
              class="rounded-2xl overflow-hidden border border-slate-200 bg-slate-50 flex flex-col justify-between group shadow-2xs"
            >
              <div class="aspect-square overflow-hidden bg-slate-200 relative">
                <img :src="photo.image_url" :alt="photo.caption || 'Photo événement'" class="w-full h-full object-cover group-hover:scale-105 transition duration-300" />
                <span class="absolute top-2 left-2 px-2 py-0.5 rounded-md bg-black/65 text-white text-[10px] font-bold">
                  {{ photoCategories.find(c => c.id === photo.category)?.label || photo.category }}
                </span>
              </div>

              <div class="p-3 space-y-2">
                <div class="flex flex-wrap gap-1">
                  <span
                    v-for="bib in (photo.bib_numbers || [])"
                    :key="bib"
                    class="px-1.5 py-0.5 rounded bg-emerald-100 text-emerald-900 border border-emerald-200 text-[10px] font-mono font-bold"
                  >
                    #{{ bib }}
                  </span>
                  <span v-if="!photo.bib_numbers || photo.bib_numbers.length === 0" class="text-[10px] italic text-slate-400">
                    Aucun dossard identifié
                  </span>
                </div>

                <div class="flex items-center justify-between gap-2 pt-1 border-t border-slate-200/60">
                  <p class="text-[11px] font-semibold text-slate-700 truncate">
                    {{ photo.caption || 'Sans légende' }}
                  </p>
                  <div class="flex items-center gap-1 flex-shrink-0">
                    <button
                      @click="openEditPhoto(photo)"
                      class="p-1.5 text-slate-500 hover:text-emerald-700 rounded-lg hover:bg-emerald-50 cursor-pointer"
                      title="Modifier les dossards / légende"
                    >
                      <i class="fa-solid fa-pen text-xs"></i>
                    </button>
                    <button
                      @click="deleteEventPhoto(photo)"
                      class="p-1.5 text-slate-400 hover:text-rose-600 rounded-lg hover:bg-rose-50 cursor-pointer"
                      title="Supprimer cette photo"
                    >
                      <i class="fa-solid fa-trash text-xs"></i>
                    </button>
                  </div>
                </div>
              </div>
            </div>

            <div v-if="filteredAdminPhotos.length === 0" class="col-span-full py-12 text-center text-slate-400 text-xs italic">
              Aucune photo trouvée.
            </div>
          </div>
        </div>
      </div>

      <!-- ================= VUE MESSAGES ================= -->
      <div v-if="currentTab === 'messages' && canAccessTab('messages')" class="grid md:grid-cols-12 gap-6">
        <div class="md:col-span-5 bg-white rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
          <div class="p-4 bg-slate-50 border-b border-slate-200 font-bold text-xs uppercase text-slate-500">Boîte de réception</div>
          <div class="divide-y divide-slate-100 max-h-[500px] overflow-y-auto">
            <div v-for="msg in messages" :key="msg.id" @click="selectMsg(msg)" class="p-4 hover:bg-slate-50 cursor-pointer transition flex items-start justify-between gap-2" :class="{ 'bg-emerald-50/40': !msg.read }">
              <div class="overflow-hidden">
                <span class="font-bold text-slate-900 text-sm block truncate">{{ msg.nom }}</span>
                <p class="text-xs text-slate-500 truncate mt-1">{{ msg.message }}</p>
              </div>
              <span v-if="!msg.read" class="w-2 h-2 rounded-full bg-emerald-600 flex-shrink-0 mt-1.5"></span>
            </div>
            <div v-if="messages.length === 0" class="p-8 text-center text-slate-400 text-xs">Aucun message reçu.</div>
          </div>
        </div>

        <div class="md:col-span-7 bg-white rounded-2xl border border-slate-200 p-6 shadow-xs">
          <div v-if="selectedMessage">
            <div class="flex justify-between items-start pb-4 border-b border-slate-100 mb-4 flex-wrap gap-2">
              <div>
                <h3 class="text-lg font-extrabold text-slate-900">{{ selectedMessage.nom }}</h3>
                <a :href="`mailto:${selectedMessage.email}`" class="text-xs text-emerald-700 font-semibold hover:underline">{{ selectedMessage.email }}</a>
              </div>
              <div class="flex gap-2">
                <button @click="openFaqModalFromMessage(selectedMessage)" class="px-3 py-1.5 bg-amber-50 text-amber-800 hover:bg-amber-100 text-xs font-bold rounded-lg transition cursor-pointer">
                  <i class="fa-solid fa-star mr-1"></i> Publier sur la FAQ
                </button>
                <button @click="deleteMsg(selectedMessage.id)" class="px-3 py-1.5 bg-rose-50 text-rose-700 hover:bg-rose-100 text-xs font-bold rounded-lg transition cursor-pointer">Supprimer</button>
              </div>
            </div>
            <p class="text-sm text-slate-700 whitespace-pre-wrap leading-relaxed bg-slate-50 p-4 rounded-xl border border-slate-100">{{ selectedMessage.message }}</p>
          </div>
          <div v-else class="h-full min-h-[250px] flex items-center justify-center text-slate-400 text-sm">Sélectionnez un message pour le lire</div>
        </div>
      </div>

      <!-- ================= VUE BÉNÉVOLES ================= -->
      <div v-if="currentTab === 'benevoles' && canAccessTab('benevoles')" class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs">
        <h3 class="font-bold text-slate-900 mb-4">Candidatures Bénévoles ({{ volunteers.length }})</h3>
        <div class="overflow-x-auto">
          <table class="w-full text-left border-collapse text-xs">
            <thead>
              <tr class="border-b border-slate-200 text-slate-400 uppercase">
                <th class="py-3 px-3">Identité</th>
                <th class="py-3 px-3">Contact</th>
                <th class="py-3 px-3">Disponibilité</th>
                <th class="py-3 px-3">Pôle souhaité</th>
                <th class="py-3 px-3">Message</th>
                <th class="py-3 px-3 text-right">Action</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-100">
              <tr v-for="vol in volunteers" :key="vol.id" class="hover:bg-slate-50">
                <td class="py-3 px-3 font-bold text-slate-900 whitespace-nowrap">{{ vol.prenom }} {{ vol.nom }}</td>
                <td class="py-3 px-3 text-slate-600">
                  <div>{{ vol.email }}</div>
                  <div class="text-slate-400">{{ vol.telephone }}</div>
                </td>
                <td class="py-3 px-3">
                  <span class="px-2 py-0.5 bg-emerald-50 text-emerald-800 rounded font-medium text-[11px]">
                    {{ availabilityLabels[vol.disponibilite] || vol.disponibilite }}
                  </span>
                </td>
                <td class="py-3 px-3 font-semibold text-slate-700">{{ poleLabels[vol.pole_prefere] || vol.pole_prefere }}</td>
                <td class="py-3 px-3 text-slate-500 max-w-xs truncate">{{ vol.message || '-' }}</td>
                <td class="py-3 px-3 text-right">
                  <button @click="deleteVolunteer(vol.id)" class="text-rose-600 hover:underline font-bold cursor-pointer">Retirer</button>
                </td>
              </tr>
              <tr v-if="volunteers.length === 0">
                <td colspan="6" class="py-8 text-center text-slate-400 italic">Aucune candidature de bénévole enregistrée.</td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>

      <!-- ================= VUE FAQ ================= -->
      <div v-if="currentTab === 'faq' && canAccessTab('faq')" class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs">
        <div class="flex items-center justify-between mb-6">
          <h3 class="font-bold text-slate-900">Questions / Réponses affichées sur le site</h3>
          <button @click="openManualFaqModal" class="px-4 py-2 bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold rounded-xl transition cursor-pointer">
            <i class="fa-solid fa-plus mr-1"></i> Créer une question FAQ
          </button>
        </div>

        <div class="space-y-4">
          <div v-for="faq in faqs" :key="faq.id" class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex justify-between items-start gap-4">
            <div>
              <h4 class="font-bold text-slate-900 text-sm mb-1">{{ faq.question }}</h4>
              <p class="text-xs text-slate-600">{{ faq.reponse }}</p>
            </div>
            <button @click="deleteFaq(faq.id)" class="text-rose-600 text-xs font-bold hover:underline flex-shrink-0 cursor-pointer">Supprimer</button>
          </div>
          <div v-if="faqs.length === 0" class="text-center py-8 text-slate-400 text-xs italic">Aucune question publiée sur la FAQ.</div>
        </div>
      </div>

      <!-- ================= VUE DOCUMENTS OFFICIELS (RÈGLEMENT, DROIT IMAGE...) ================= -->
      <div v-if="currentTab === 'documents' && canAccessTab('documents')" class="space-y-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
          <div>
            <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
              <i class="fa-solid fa-file-lines text-emerald-600"></i>
              <span>Documents & Règlements Officiels ({{ eventDocuments.length }})</span>
            </h2>
            <p class="text-xs text-slate-500 mt-0.5">
              Ajoutez ici le règlement de course, le formulaire de droit à l'image ou toute attestation téléchargeable sur le site.
            </p>
          </div>

          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Titre du document *</label>
                <input
                  v-model="docForm.title"
                  type="text"
                  placeholder="Ex: Règlement officiel des courses 2027"
                  class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600 bg-white"
                />
              </div>

              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Type de document</label>
                <select v-model="docForm.category" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600">
                  <option v-for="cat in docCategories" :key="cat.id" :value="cat.id">{{ cat.label }}</option>
                </select>
              </div>
            </div>

            <div>
              <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Description courte</label>
              <input
                v-model="docForm.description"
                type="text"
                placeholder="Ex: Conditions de participation, sécurité, certificats médicaux et modalités..."
                class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600 bg-white"
              />
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 items-end">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Importer un fichier (PDF, DOCX, JPG...)</label>
                <label class="w-full py-2.5 px-3 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-300 rounded-xl text-xs font-bold transition cursor-pointer flex items-center justify-center gap-2">
                  <i :class="uploadingDocFile ? 'fa-solid fa-circle-notch fa-spin' : 'fa-solid fa-upload'"></i>
                  <span>{{ uploadingDocFile ? 'Importation...' : (docForm.file_url ? 'Fichier prêt (remplacer)' : 'Choisir un fichier') }}</span>
                  <input type="file" accept=".pdf,.doc,.docx,.png,.jpg,.jpeg" :disabled="uploadingDocFile" @change="handleDocFileUpload" class="hidden" />
                </label>
              </div>

              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Ou lien externe (Google Drive, PDF en ligne...)</label>
                <input
                  v-model="docForm.external_url"
                  type="url"
                  placeholder="https://..."
                  class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-mono outline-none focus:border-emerald-600 bg-white"
                />
              </div>
            </div>

            <div class="flex justify-end">
              <button
                type="button"
                @click="addEventDocument"
                :disabled="savingDocument"
                class="px-5 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl shadow-xs transition cursor-pointer flex items-center gap-2 disabled:opacity-50"
              >
                <i class="fa-solid fa-plus"></i>
                <span>{{ savingDocument ? 'Enregistrement...' : 'Publier le document sur le site' }}</span>
              </button>
            </div>
          </div>

          <div class="space-y-2.5">
            <div
              v-for="doc in eventDocuments"
              :key="doc.id"
              class="p-4 rounded-xl bg-slate-50 border border-slate-200 flex items-center justify-between gap-4 hover:bg-white transition"
            >
              <div class="flex items-start gap-3">
                <div class="w-10 h-10 rounded-xl bg-emerald-100 text-emerald-800 flex items-center justify-center flex-shrink-0">
                  <i class="fa-solid fa-file-pdf text-base"></i>
                </div>
                <div>
                  <div class="flex items-center gap-2 flex-wrap">
                    <h4 class="font-bold text-slate-900 text-sm">{{ doc.title }}</h4>
                    <span class="px-2 py-0.5 rounded bg-slate-200 text-slate-700 text-[10px] font-bold uppercase">
                      {{ docCategories.find(c => c.id === doc.category)?.label || doc.category }}
                    </span>
                  </div>
                  <p v-if="doc.description" class="text-xs text-slate-500 mt-0.5">{{ doc.description }}</p>
                  <a
                    v-if="doc.file_url || doc.external_url"
                    :href="doc.file_url || doc.external_url"
                    target="_blank"
                    class="inline-flex items-center gap-1 text-[11px] font-bold text-emerald-700 hover:underline mt-1"
                  >
                    <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
                    <span>Consulter le fichier</span>
                  </a>
                </div>
              </div>

              <button
                @click="deleteEventDocument(doc)"
                class="p-2 text-slate-400 hover:text-rose-600 rounded-lg hover:bg-rose-50 cursor-pointer flex-shrink-0"
                title="Supprimer ce document"
              >
                <i class="fa-solid fa-trash text-xs"></i>
              </button>
            </div>

            <div v-if="eventDocuments.length === 0" class="text-center py-8 text-slate-400 text-xs italic">
              Aucun document publié pour le moment.
            </div>
          </div>
        </div>
      </div>

      <!-- ================= VUE FACTURES & ATTESTATIONS (SPONSORS / TRÉSORERIE / DIRECTION) ================= -->
      <div v-if="currentTab === 'factures_docs' && canAccessTab('factures_docs')" class="space-y-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-6">
          <div class="flex items-center justify-between flex-wrap gap-4">
            <div>
              <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-file-signature text-emerald-600"></i>
                <span>Factures & Attestations Partenaires</span>
              </h2>
              <p class="text-xs text-slate-500 mt-0.5">
                Rédigez le document, prévisualisez-le, puis envoyez-le pour signature officielle du Président / Vice-Présidente.
              </p>
            </div>

            <!-- 3 BOUTONS DE RUBRIQUES -->
            <div class="flex items-center gap-2 flex-wrap">
              <button
                v-for="sec in docSectionConfigs"
                :key="sec.id"
                type="button"
                @click="activeDocSection = sec.id"
                :class="activeDocSection === sec.id ? 'bg-emerald-700 text-white font-bold shadow-xs' : 'bg-slate-100 text-slate-700 hover:bg-slate-200 font-semibold'"
                class="px-3.5 py-2 rounded-xl text-xs transition cursor-pointer"
              >
                {{ sec.title }}
              </button>
            </div>
          </div>

          <!-- SECTION 1 : FACTURE SPONSORING FINANCIER -->
          <div v-if="activeDocSection === 'facture_sponsoring'" class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
            <h3 class="text-sm font-black text-slate-900">1. Facture — Sponsoring Financier</h3>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">N° Facture *</label>
                <input v-model="financialForms.facture_sponsoring.doc_number" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Date d'émission *</label>
                <input
                  v-model="financialForms.facture_sponsoring.issue_date"
                  @change="financialForms.facture_sponsoring.due_date = addDaysToDateStr(financialForms.facture_sponsoring.issue_date, 30)"
                  type="date"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white"
                />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Date limite paiement (30j)</label>
                <input v-model="financialForms.facture_sponsoring.due_date" type="date" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Date et lieu événement</label>
                <input v-model="financialForms.facture_sponsoring.event_date_location" type="text" placeholder="23/05/2027 — Athée-sur-Cher" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Prix unitaire (€) *</label>
                <input v-model.number="financialForms.facture_sponsoring.amount" type="number" step="0.01" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Quantité</label>
                <input v-model.number="financialForms.facture_sponsoring.quantity" type="number" min="1" step="1" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Entreprise partenaire *</label>
                <input v-model="financialForms.facture_sponsoring.partner_name" type="text" placeholder="Raison sociale" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Interlocuteur (Nom)</label>
                <input v-model="financialForms.facture_sponsoring.contact_name" type="text" placeholder="Jean Dupont" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Fonction</label>
                <input v-model="financialForms.facture_sponsoring.contact_role" type="text" placeholder="Gérant / Directeur" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Adresse postale du client</label>
                <input v-model="financialForms.facture_sponsoring.partner_address" type="text" placeholder="Rue, Code postal, Ville" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">N° SIRET / TVA client</label>
                <input v-model="financialForms.facture_sponsoring.partner_siret" type="text" placeholder="14 chiffres" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono bg-white" />
              </div>
            </div>

            <div class="space-y-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">
                  Contreparties accordées au partenaire
                </label>
                <select
                  v-model="financialForms.facture_sponsoring.counterpart_pack"
                  @change="onSelectCounterpartPack('facture_sponsoring')"
                  class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600"
                >
                  <option
                    v-for="opt in counterpartOptions"
                    :key="opt.id"
                    :value="opt.id"
                  >
                    {{ opt.label }}
                  </option>
                </select>
              </div>

              <div
                v-if="financialForms.facture_sponsoring.counterpart_pack !== 'autre'"
                class="p-3.5 rounded-xl bg-emerald-50/70 border border-emerald-200 text-xs text-slate-700 whitespace-pre-line leading-relaxed"
              >
                <div class="text-[10px] font-black uppercase text-emerald-800 mb-1">
                  Détail qui apparaîtra dans le tableau de la facture :
                </div>
                {{ getResolvedCounterpartsText(financialForms.facture_sponsoring) }}
              </div>

              <div v-else>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">
                  Rédiger la contrepartie personnalisée *
                </label>
                <textarea
                  v-model="financialForms.facture_sponsoring.custom_counterpart"
                  rows="3"
                  placeholder="Décrivez précisément les contreparties convenues avec le partenaire..."
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white outline-none focus:border-emerald-600"
                ></textarea>
              </div>
            </div>
            <div class="p-3.5 rounded-xl bg-slate-100 border border-slate-200 text-[11px] text-slate-600 space-y-1">
              <div class="font-black uppercase text-slate-700 text-[10px] flex items-center gap-1.5">
                <i class="fa-solid fa-scale-balanced text-emerald-700"></i>
                <span>Mentions légales & bancaires intégrées automatiquement sur la facture :</span>
              </div>
              <p>• <strong>Émetteur :</strong> {{ ASSO_LEGAL_INFO.name }} — {{ ASSO_LEGAL_INFO.address }} (SIRET : {{ ASSO_LEGAL_INFO.siret }} | RNA : {{ ASSO_LEGAL_INFO.rna }} | APE : {{ ASSO_LEGAL_INFO.ape }})</p>
              <p>• <strong>Fiscalité :</strong> TVA non applicable, article 293 B du CGI.</p>
              <p>• <strong>Règlement :</strong> Virement bancaire (IBAN : <span class="font-mono">{{ ASSO_LEGAL_INFO.iban }}</span> — BIC : <span class="font-mono">{{ ASSO_LEGAL_INFO.bic }}</span>), pénalités légales et indemnité forfaitaire de 40 €.</p>
            </div>
            <div class="flex justify-end gap-2.5 pt-2">
              <button type="button" @click="openPreviewBeforeSubmit('facture_sponsoring')" class="px-4 py-2 bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 font-bold text-xs rounded-xl cursor-pointer">
                <i class="fa-regular fa-eye mr-1"></i> Prévisualiser la facture
              </button>
              <button type="button" @click="submitFinancialDocumentForValidation('facture_sponsoring')" :disabled="savingFinancialDoc" class="px-4 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer">
                <i class="fa-solid fa-paper-plane mr-1"></i> {{ isDirection ? 'Valider & Signer' : 'Envoyer pour signature' }}
              </button>
            </div>
          </div>

          <!-- SECTION 2 : ATTESTATION DE DON / REÇU -->
          <div v-if="activeDocSection === 'attestation_don'" class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
            <h3 class="text-sm font-black text-slate-900">2. Attestation de Don / Reçu (Hors réduction d'impôt)</h3>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Réf. Document *</label>
                <input v-model="financialForms.attestation_don.doc_number" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Date du versement *</label>
                <input v-model="financialForms.attestation_don.issue_date" type="date" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Montant versé (€) *</label>
                <input v-model.number="financialForms.attestation_don.amount" type="number" step="0.01" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Nature du donateur</label>
                <select v-model="financialForms.attestation_don.partner_type" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option value="Entreprise">Entreprise</option>
                  <option value="Particulier">Particulier</option>
                </select>
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Nom / Raison sociale *</label>
                <input v-model="financialForms.attestation_don.partner_name" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Mode de règlement</label>
                <select v-model="financialForms.attestation_don.payment_mode" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option value="Virement bancaire">Virement bancaire</option>
                  <option value="Chèque">Chèque</option>
                  <option value="Espèces">Espèces</option>
                </select>
              </div>
            </div>

            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Montant en toutes lettres</label>
                <input v-model="financialForms.attestation_don.amount_words" type="text" placeholder="Ex: deux cents euros" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Adresse postale</label>
                <input v-model="financialForms.attestation_don.partner_address" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
              <div>
                <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">E-mail ou Téléphone</label>
                <input v-model="financialForms.attestation_don.partner_contact_info" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
              </div>
            </div>

            <div class="flex justify-end gap-2.5 pt-2">
              <button type="button" @click="openPreviewBeforeSubmit('attestation_don')" class="px-4 py-2 bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 font-bold text-xs rounded-xl cursor-pointer">
                <i class="fa-regular fa-eye mr-1"></i> Prévisualiser l'attestation
              </button>
              <button type="button" @click="submitFinancialDocumentForValidation('attestation_don')" :disabled="savingFinancialDoc" class="px-4 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer">
                <i class="fa-solid fa-paper-plane mr-1"></i> {{ isDirection ? 'Valider & Signer' : 'Envoyer pour signature' }}
              </button>
            </div>
          </div>

          <!-- SECTION 3 : FACTURE DOTATION / MATÉRIEL -->
<div v-if="activeDocSection === 'facture_materiel'" class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
  <h3 class="text-sm font-black text-slate-900">3. Facture — Dotation / Matériel (Échange Marchandise)</h3>

  <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
    <div>
      <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">N° Facture Matériel *</label>
      <input v-model="financialForms.facture_materiel.doc_number" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
    </div>
    <div>
      <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Date d'émission *</label>
      <input
        v-model="financialForms.facture_materiel.issue_date"
        @change="financialForms.facture_materiel.due_date = addDaysToDateStr(financialForms.facture_materiel.issue_date, 30)"
        type="date"
        class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white"
      />
    </div>
    <div>
      <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Date et lieu événement</label>
      <input v-model="financialForms.facture_materiel.event_date_location" type="text" placeholder="23/05/2027 — Athée-sur-Cher" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
    </div>
  </div>

  <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
    <div>
    <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Entreprise partenaire *</label>
    <input v-model="financialForms.facture_materiel.partner_name" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
  </div>
  <div>
    <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Interlocuteur (Nom)</label>
    <input v-model="financialForms.facture_materiel.contact_name" type="text" placeholder="Jean Dupont" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
  </div>
  <div>
    <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Fonction</label>
    <input v-model="financialForms.facture_materiel.contact_role" type="text" placeholder="Gérant / Directeur" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
  </div>
  </div>

  <div>
    <div>
    <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Adresse postale client</label>
    <input v-model="financialForms.facture_materiel.partner_address" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
  </div>
  <div>
    <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">N° SIRET client</label>
    <input v-model="financialForms.facture_materiel.partner_siret" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono bg-white" />
  </div>
  <div>
    <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">Date limite (30j)</label>
    <input v-model="financialForms.facture_materiel.due_date" type="date" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
  </div>
  </div>

  <!-- LIGNES DE MATÉRIEL / DOTATION -->
  <div class="p-4 rounded-xl bg-white border border-slate-200 space-y-3">
    <div class="flex items-center justify-between">
      <label class="text-[11px] font-black uppercase text-slate-700">
        Lignes de produits / matériels fournis *
      </label>
      <button
        type="button"
        @click="addMaterialLine"
        class="px-3 py-1.5 bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-300 rounded-lg text-[11px] font-bold cursor-pointer flex items-center gap-1"
      >
        <i class="fa-solid fa-plus"></i>
        <span>Ajouter une ligne</span>
      </button>
    </div>

    <div
      v-for="(line, idx) in financialForms.facture_materiel.items"
      :key="idx"
      class="grid grid-cols-1 sm:grid-cols-12 gap-2 items-center bg-slate-50 p-2.5 rounded-xl border border-slate-200"
    >
      <div class="sm:col-span-6">
        <label class="block text-[10px] font-bold uppercase text-slate-500 mb-0.5">Dénomination *</label>
        <input
          v-model="line.description"
          type="text"
          placeholder="Ex: Packs d'eau 50cl, Lots podium..."
          class="w-full px-3 py-1.5 rounded-lg border border-slate-300 text-xs bg-white"
        />
      </div>

      <div class="sm:col-span-3">
        <label class="block text-[10px] font-bold uppercase text-slate-500 mb-0.5">Prix unitaire (€) *</label>
        <input
          v-model.number="line.unit_price"
          type="number"
          step="0.01"
          min="0"
          class="w-full px-3 py-1.5 rounded-lg border border-slate-300 text-xs font-mono font-bold bg-white"
        />
      </div>

      <div class="sm:col-span-2">
        <label class="block text-[10px] font-bold uppercase text-slate-500 mb-0.5">Quantité *</label>
        <input
          v-model.number="line.quantity"
          type="number"
          min="1"
          step="1"
          class="w-full px-3 py-1.5 rounded-lg border border-slate-300 text-xs font-mono font-bold bg-white"
        />
      </div>

      <div class="sm:col-span-1 flex justify-end pt-3 sm:pt-4">
        <button
          type="button"
          @click="removeMaterialLine(idx)"
          :disabled="financialForms.facture_materiel.items.length === 1"
          class="p-1.5 text-slate-400 hover:text-rose-600 disabled:opacity-30 cursor-pointer"
          title="Supprimer cette ligne"
        >
          <i class="fa-solid fa-trash text-xs"></i>
        </button>
      </div>
    </div>

    <div class="text-right text-xs font-bold text-slate-700 pt-1">
      Valorisation totale :
      <span class="font-mono text-emerald-800 text-sm">
        {{ getMaterialDocTotal(financialForms.facture_materiel).toFixed(2).replace('.', ',') }} €
      </span>
    </div>
  </div>
  <!-- (Conservez ensuite le sélecteur de contreparties et les boutons Prévisualiser / Envoyer) -->
<!-- CONTREPARTIES ACCORDÉES -->
<div class="space-y-3">
    <div>
      <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">
        Contreparties accordées au partenaire
      </label>
      <select
        v-model="financialForms.facture_materiel.counterpart_pack"
        @change="onSelectCounterpartPack('facture_materiel')"
        class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600"
      >
        <option
          v-for="opt in counterpartOptions"
          :key="opt.id"
          :value="opt.id"
        >
          {{ opt.label }}
        </option>
      </select>
    </div>

    <div
      v-if="financialForms.facture_materiel.counterpart_pack !== 'autre'"
      class="p-3.5 rounded-xl bg-emerald-50/70 border border-emerald-200 text-xs text-slate-700 whitespace-pre-line leading-relaxed"
    >
      <div class="text-[10px] font-black uppercase text-emerald-800 mb-1">
        Détail qui apparaîtra dans le tableau de la facture :
      </div>
      {{ getResolvedCounterpartsText(financialForms.facture_materiel) }}
    </div>

    <div v-else>
      <label class="block text-[11px] font-bold uppercase text-slate-600 mb-1">
        Rédiger la contrepartie personnalisée *
      </label>
      <textarea
        v-model="financialForms.facture_materiel.custom_counterpart"
        rows="3"
        placeholder="Décrivez précisément les contreparties convenues avec le partenaire..."
        class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white outline-none focus:border-emerald-600"
      ></textarea>
    </div>
  </div>
  <div class="p-3.5 rounded-xl bg-slate-100 border border-slate-200 text-[11px] text-slate-600 space-y-1">
  <div class="font-black uppercase text-slate-700 text-[10px] flex items-center gap-1.5">
    <i class="fa-solid fa-scale-balanced text-emerald-700"></i>
    <span>Mentions légales & bancaires intégrées automatiquement sur la facture :</span>
  </div>
  <p>• <strong>Émetteur :</strong> {{ ASSO_LEGAL_INFO.name }} — {{ ASSO_LEGAL_INFO.address }} (SIRET : {{ ASSO_LEGAL_INFO.siret }} | RNA : {{ ASSO_LEGAL_INFO.rna }} | APE : {{ ASSO_LEGAL_INFO.ape }})</p>
  <p>• <strong>Fiscalité :</strong> TVA non applicable, article 293 B du CGI.</p>
  <p>• <strong>Règlement :</strong> Virement bancaire (IBAN : <span class="font-mono">{{ ASSO_LEGAL_INFO.iban }}</span> — BIC : <span class="font-mono">{{ ASSO_LEGAL_INFO.bic }}</span>), pénalités légales et indemnité forfaitaire de 40 €.</p>
</div>
  <!-- BOUTONS PRÉVISUALISER / ENVOYER -->
  <div class="flex justify-end gap-2.5 pt-2">
    <button type="button" @click="openPreviewBeforeSubmit('facture_materiel')" class="px-4 py-2 bg-white border border-slate-300 hover:bg-slate-100 text-slate-800 font-bold text-xs rounded-xl cursor-pointer">
      <i class="fa-regular fa-eye mr-1"></i> Prévisualiser la facture
    </button>
    <button type="button" @click="submitFinancialDocumentForValidation('facture_materiel')" :disabled="savingFinancialDoc" class="px-4 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer">
      <i class="fa-solid fa-paper-plane mr-1"></i> {{ isDirection ? 'Valider & Signer' : 'Envoyer pour signature' }}
    </button>
  </div>
</div>
          <!-- LISTE DES DOCUMENTS ENREGISTRÉS & VALIDATION PRÉSIDENCE -->
          <div class="space-y-3 pt-2">
            <h3 class="text-sm font-black uppercase tracking-wider text-slate-700">
              Suivi des documents générés ({{ financialDocuments.length }})
            </h3>

            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse text-xs">
                <thead>
                  <tr class="bg-slate-50 border-b border-slate-200 text-[10px] font-extrabold uppercase text-slate-500">
                    <th class="p-3">N° Document</th>
                    <th class="p-3">Type</th>
                    <th class="p-3">Partenaire / Donateur</th>
                    <th class="p-3">Montant</th>
                    <th class="p-3">Statut Signature</th>
                    <th class="p-3 text-right">Actions</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-slate-100">
                  <tr v-for="doc in financialDocuments" :key="doc.id" class="hover:bg-slate-50">
                    <td class="p-3 font-mono font-black text-slate-900">{{ doc.doc_number }}</td>
                    <td class="p-3">
                      <span :class="[docSectionConfigs.find(c => c.id === doc.doc_type)?.badge, 'px-2 py-0.5 rounded border text-[10px] font-bold']">
                        {{ docSectionConfigs.find(c => c.id === doc.doc_type)?.title }}
                      </span>
                    </td>
                    <td class="p-3 font-bold text-slate-800">{{ doc.partner_name }}</td>
                    <td class="p-3 font-mono font-bold text-emerald-800">{{ Number(doc.amount || 0).toFixed(2) }} €</td>
                    <td class="p-3">
                      <span v-if="doc.status === 'valide'" class="px-2.5 py-1 rounded-md bg-emerald-100 text-emerald-900 border border-emerald-300 text-[10px] font-black inline-flex items-center gap-1">
                        <i class="fa-solid fa-signature"></i>
                        <span>Validé & Signé ({{ doc.validated_by }})</span>
                      </span>
                      <span v-else class="px-2.5 py-1 rounded-md bg-amber-100 text-amber-900 border border-amber-300 text-[10px] font-bold inline-flex items-center gap-1">
                        <i class="fa-regular fa-clock"></i>
                        <span>En attente signature Président</span>
                      </span>
                    </td>
                    <td class="p-3 text-right whitespace-nowrap">
                      <div class="flex items-center justify-end gap-1.5">
                        <button
                          type="button"
                          @click="previewFinancialDoc = doc"
                          class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 font-bold text-[11px] cursor-pointer"
                        >
                          Aperçu
                        </button>

                        <button
                          v-if="isDirection && doc.status !== 'valide'"
                          type="button"
                          @click="validateAndSignFinancialDoc(doc)"
                          class="px-2.5 py-1 rounded-lg bg-amber-500 hover:bg-amber-600 text-white font-bold text-[11px] cursor-pointer"
                        >
                          <i class="fa-solid fa-pen-nib mr-1"></i> Valider & Signer
                        </button>

                        <button
                          v-if="doc.status === 'valide'"
                          type="button"
                          @click="downloadSignedPdf(doc)"
                          class="px-2.5 py-1 rounded-lg bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-[11px] cursor-pointer"
                        >
                          <i class="fa-solid fa-file-pdf mr-1"></i> Télécharger PDF
                        </button>

                        <button
                          type="button"
                          @click="deleteFinancialDoc(doc.id)"
                          class="p-1.5 text-slate-400 hover:text-rose-600 cursor-pointer"
                          title="Supprimer"
                        >
                          <i class="fa-solid fa-trash text-xs"></i>
                        </button>
                      </div>
                    </td>
                  </tr>
                  <tr v-if="financialDocuments.length === 0">
                    <td colspan="6" class="p-8 text-center text-slate-400 italic text-xs">Aucun document généré pour le moment.</td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>
        </div>
      </div>

      <!-- ================= VUE CAGNOTTE ================= -->
      <div v-if="currentTab === 'cagnotte' && canAccessTab('cagnotte')" class="max-w-lg mx-auto bg-white rounded-2xl border border-slate-200 p-8 shadow-xs">
        <div class="text-center mb-6">
          <div class="w-12 h-12 rounded-2xl bg-amber-100 text-amber-600 flex items-center justify-center mx-auto text-xl mb-3">
            <i class="fa-solid fa-hand-holding-dollar"></i>
          </div>
          <h3 class="font-extrabold text-slate-900 text-lg">Barre de collecte & Participants</h3>
          <p class="text-xs text-slate-500 mt-1">Actualisez le montant total récolté et le nombre total d'inscrits sur le site.</p>
        </div>

        <form @submit.prevent="handleSaveFundraising" class="space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Montant récolté (€)</label>
            <input v-model="fundraisingCurrent" type="number" step="0.01" class="w-full px-4 py-3 rounded-xl border border-slate-300 font-mono font-bold text-lg text-emerald-700" />
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Objectif financier (€)</label>
            <input v-model="fundraisingGoal" type="number" step="1" class="w-full px-4 py-3 rounded-xl border border-slate-300 font-mono text-sm" />
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nombre de participants inscrits</label>
            <input v-model="fundraisingParticipants" type="number" step="1" min="0" class="w-full px-4 py-3 rounded-xl border border-slate-300 font-mono font-bold text-lg text-slate-900" />
          </div>
          <button type="submit" :disabled="updatingFundraising" class="w-full py-3.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-sm transition cursor-pointer shadow-sm">
            {{ updatingFundraising ? 'Enregistrement...' : 'Mettre à jour en direct' }}
          </button>
        </form>
      </div>
    </div>

    <!-- ================= MODALE PRÉVISUALISATION DOCUMENT FINANCIER (FIDÈLE AU MODÈLE) ================= -->
    <div v-if="previewFinancialDoc" @click.self="previewFinancialDoc = null" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-2xl max-w-3xl w-full p-6 sm:p-8 shadow-2xl max-h-[92vh] overflow-y-auto space-y-5">
        <div class="flex items-center justify-between border-b border-slate-200 pb-3">
          <span class="text-xs font-black uppercase tracking-wider text-emerald-800">
            Aperçu officiel — {{ previewFinancialDoc.doc_number }}
          </span>
          <button @click="previewFinancialDoc = null" class="text-slate-400 hover:text-slate-700 cursor-pointer">
            <i class="fa-solid fa-xmark text-lg"></i>
          </button>
        </div>

        <!-- FEUILLE DOCUMENT -->
        <div class="p-6 sm:p-8 rounded-xl border border-slate-300 bg-white space-y-5 text-xs text-slate-800 shadow-inner">
          <!-- En-tête Association (Gauche) + Client Sponsor (Droite) -->
          <div class="flex flex-col sm:flex-row justify-between gap-6">
            <div class="space-y-0.5 leading-relaxed">
              <div class="font-black text-base text-green-700 tracking-tight">{{ ASSO_LEGAL_INFO.name }}</div>
              <div class="text-slate-700">{{ ASSO_LEGAL_INFO.legalStatus }}</div>
              <div class="italic text-slate-600">{{ ASSO_LEGAL_INFO.street }}</div>
              <div class="italic text-slate-600 pb-1.5">{{ ASSO_LEGAL_INFO.city }}</div>
              <div>SIRET : {{ ASSO_LEGAL_INFO.siret }}</div>
              <div>SIREN : {{ ASSO_LEGAL_INFO.siren }}</div>
              <div>RNA : {{ ASSO_LEGAL_INFO.rna }}</div>
              <div>Code APE : {{ ASSO_LEGAL_INFO.ape }}</div>
              <div>Contact : {{ ASSO_LEGAL_INFO.email }}</div>
            </div>

            <div class="sm:text-right sm:self-end space-y-0.5">
              <div class="text-[11px] uppercase tracking-wider text-slate-600">
                {{ previewFinancialDoc.doc_type === 'attestation_don' ? 'DONATEUR :' : 'CLIENT SPONSOR :' }}
              </div>
              <div class="font-black text-base text-green-700 uppercase">{{ previewFinancialDoc.partner_name }}</div>
              <div v-if="previewFinancialDoc.contact_name" class="text-slate-700">
                À l'attention de : {{ previewFinancialDoc.contact_name }} <span v-if="previewFinancialDoc.contact_role">({{ previewFinancialDoc.contact_role }})</span>
              </div>
              <div v-if="previewFinancialDoc.partner_address" class="text-slate-600">{{ previewFinancialDoc.partner_address }}</div>
              <div v-if="previewFinancialDoc.partner_siret" class="font-mono text-[11px] text-slate-600">SIRET : {{ previewFinancialDoc.partner_siret }}</div>
            </div>
          </div>

          <!-- CORPS FACTURE (SPONSORING OU MATÉRIEL) -->
<!-- CORPS FACTURE (SPONSORING OU MATÉRIEL) -->
<template v-if="previewFinancialDoc.doc_type === 'facture_sponsoring' || previewFinancialDoc.doc_type === 'facture_materiel'">
  <!-- Titre encadré -->
  <div class="border border-slate-500 py-2.5 text-center text-lg font-normal tracking-wide text-slate-900">
    {{ previewFinancialDoc.doc_type === 'facture_materiel' ? 'FACTURE DE DOTATION' : 'FACTURE' }}
  </div>

  <!-- Bandeau vert clair métadonnées -->
  <div class="bg-[#dcedc8] p-3 space-y-1 text-slate-900">
    <div class="font-bold">n° {{ previewFinancialDoc.doc_number }}</div>
    <div>Date d'émission : {{ formatDateFr(previewFinancialDoc.issue_date) }}</div>
    <div>Date et lieu de la prestation / de l'événement : {{ previewFinancialDoc.event_date_location || '23/05/2027 — Athée-sur-Cher' }}</div>
  </div>

  <!-- Tableau prestation -->
  <div class="border border-slate-300 overflow-hidden">
    <div class="grid grid-cols-12 bg-[#2e7d11] text-white font-bold text-[11px]">
      <div class="col-span-6 p-2.5">Dénomination de la prestation ou du produit fourni</div>
      <div class="col-span-3 p-2.5 border-l border-white/20">Prix</div>
      <div class="col-span-3 p-2.5 border-l border-white/20">Quantité</div>
    </div>

    <!-- Lignes si Facture Matériel -->
    <template v-if="previewFinancialDoc.doc_type === 'facture_materiel' && previewFinancialDoc.items?.length">
      <div
        v-for="(item, i) in previewFinancialDoc.items"
        :key="i"
        class="grid grid-cols-12 border-t border-slate-200"
      >
        <div class="col-span-6 bg-[#55ac1c] text-white p-3 font-bold leading-relaxed">
          {{ item.description }}
        </div>
        <div class="col-span-3 p-3 font-bold text-slate-900 border-r border-slate-200">
          {{ Number(item.unit_price || 0).toFixed(2).replace('.', ',') }} €
        </div>
        <div class="col-span-3 p-3 font-bold text-slate-900">
          {{ Number(item.quantity || 1) }}
        </div>
      </div>

      <div v-if="getResolvedCounterpartsText(previewFinancialDoc)" class="grid grid-cols-12 border-t border-slate-200">
        <div class="col-span-6 bg-[#55ac1c] text-white p-3 whitespace-pre-line font-semibold text-[11px]">
          Contreparties accordées :
          {{ getResolvedCounterpartsText(previewFinancialDoc) }}
        </div>
        <div class="col-span-3 p-3 font-bold text-slate-600 border-r border-slate-200">Inclus</div>
        <div class="col-span-3 p-3 font-bold text-slate-600">1</div>
      </div>
    </template>

    <!-- Ligne si Facture Sponsoring Financier -->
    <template v-else>
      <div class="grid grid-cols-12 border-t border-slate-200">
        <div class="col-span-6 bg-[#55ac1c] text-white p-3 font-bold leading-relaxed whitespace-pre-line">
          Prestation publicitaire (visibilité, logo sur maillot, stand, message promotionnel)
          <template v-if="getResolvedCounterpartsText(previewFinancialDoc)">
            {{ '\n\n' + getResolvedCounterpartsText(previewFinancialDoc) }}
          </template>
        </div>
        <div class="col-span-3 p-3 font-bold text-slate-900 border-r border-slate-200">
          {{ Number(previewFinancialDoc.unit_price ?? previewFinancialDoc.amount ?? 0).toFixed(2).replace('.', ',') }} €
        </div>
        <div class="col-span-3 p-3 font-bold text-slate-900">
          {{ Number(previewFinancialDoc.quantity || 1) }}
        </div>
      </div>
    </template>
  </div>

  <!-- Totaux & TVA -->
  <div class="space-y-1 pt-1 text-slate-900">
    <div class="font-bold">
      Total HT :
      {{
        (previewFinancialDoc.doc_type === 'facture_materiel'
          ? Number(previewFinancialDoc.amount || 0)
          : (Number(previewFinancialDoc.unit_price ?? previewFinancialDoc.amount ?? 0) * (Number(previewFinancialDoc.quantity) || 1))
        ).toFixed(2).replace('.', ',')
      }} €
    </div>
    <div>
      <strong>TVA :</strong>
      <span class="italic"> non applicable car l'Association est soumise à l'application de l'article 293 B du CGI.</span>
    </div>
    <div class="font-bold">
      <template v-if="previewFinancialDoc.doc_type === 'facture_materiel'">
        Total TTC à payer : 0,00 € (Réglé par compensation en nature de {{ Number(previewFinancialDoc.amount || 0).toFixed(2).replace('.', ',') }} €)
      </template>
      <template v-else>
        Total TTC à payer : {{ (Number(previewFinancialDoc.unit_price ?? previewFinancialDoc.amount ?? 0) * (Number(previewFinancialDoc.quantity) || 1)).toFixed(2).replace('.', ',') }} €
      </template>
    </div>
  </div>

  <!-- Conditions de paiement -->
  <div class="space-y-1 pt-2 text-[11px] text-slate-800">
    <div class="font-bold text-xs">Conditions de paiement :</div>
    <ul class="list-disc pl-5 space-y-0.5">
      <li><strong>Date limite de paiement :</strong> {{ formatDateFr(previewFinancialDoc.due_date || addDaysToDateStr(previewFinancialDoc.issue_date, 30)) }} (à 30 jours)</li>
      <li><strong>Mode de règlement :</strong> Virement bancaire (IBAN : <span class="font-mono">{{ ASSO_LEGAL_INFO.iban }}</span> — BIC : <span class="font-mono">{{ ASSO_LEGAL_INFO.bic }}</span>)</li>
      <li><strong>Pénalités de retard :</strong> En cas de retard de paiement, application d'une pénalité calculée au taux d'intérêt légal majoré, ainsi qu'une indemnité forfaitaire de 40 € pour frais de recouvrement.</li>
    </ul>
  </div>
</template>

          <!-- CORPS ATTESTATION DE DON -->
          <template v-else>
            <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 space-y-1">
              <div class="font-bold text-slate-900">Attestation de Don / Reçu — Réf. {{ previewFinancialDoc.doc_number }}</div>
              <div>Date du versement : {{ formatDateFr(previewFinancialDoc.issue_date) }} — Mode : {{ previewFinancialDoc.payment_mode }}</div>
              <div class="font-bold text-emerald-800">
                Montant versé : {{ Number(previewFinancialDoc.amount || 0).toFixed(2).replace('.', ',') }} €
                <span v-if="previewFinancialDoc.amount_words" class="font-normal">({{ previewFinancialDoc.amount_words }})</span>
              </div>
            </div>
            <div class="text-[11px] text-slate-600 leading-relaxed">
              Ce reçu tient lieu de pièce justificative comptable (hors dispositif Cerfa n° 11580, sans contrepartie publicitaire).
            </div>
          </template>

          <!-- Signature Présidence -->
          <div class="pt-4 border-t border-slate-200 flex justify-end">
            <div class="text-right space-y-1">
              <div class="font-bold">Fait à Athée-sur-Cher, le {{ formatDateFr(previewFinancialDoc.issue_date) }}</div>
              <div>Pour l'Association Pas d'Oubli — {{ previewFinancialDoc.validated_by || 'Présidence' }}</div>
              <img
                v-if="previewFinancialDoc.status === 'valide'"
                src="/signature-presidence.png"
                alt="Signature Présidence"
                class="h-14 ml-auto object-contain mt-1"
              />
              <div v-else class="text-[11px] italic text-amber-700 font-bold pt-2">
                [En attente de la signature électronique du Président / Vice-Présidente]
              </div>
            </div>
          </div>
        </div>

        <div class="flex justify-end gap-2">
          <button
            v-if="previewFinancialDoc.status === 'aperçu'"
            type="button"
            @click="submitFinancialDocumentForValidation(previewFinancialDoc.doc_type)"
            class="px-5 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer"
          >
            {{ isDirection ? 'Valider, signer et enregistrer' : 'Confirmer et envoyer pour signature' }}
          </button>
          <button
            v-if="previewFinancialDoc.status === 'valide'"
            type="button"
            @click="downloadSignedPdf(previewFinancialDoc)"
            class="px-5 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer"
          >
            <i class="fa-solid fa-file-pdf mr-1"></i> Télécharger le PDF signé
          </button>
          <button type="button" @click="previewFinancialDoc = null" class="px-4 py-2.5 bg-slate-200 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">
            Fermer
          </button>
        </div>
      </div>
    </div>

    <!-- ================= PANNEAU LATÉRAL NOTIFICATIONS ================= -->
    <div
      v-if="showNotificationsPanel"
      @click.self="showNotificationsPanel = false"
      class="fixed inset-0 z-50 bg-black/40 backdrop-blur-xs flex justify-end"
    >
      <div class="bg-white w-full max-w-md h-full shadow-2xl p-6 flex flex-col justify-between overflow-y-auto">
        <div>
          <div class="flex items-center justify-between pb-4 mb-4 border-b border-slate-200">
            <div>
              <h3 class="text-base font-black text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-bell text-emerald-700"></i>
                <span>Notifications ({{ unreadNotificationsCount }} non lue(s))</span>
              </h3>
              <p class="text-[11px] text-slate-500">Alertes en temps réel pour votre pôle</p>
            </div>
            <button
              type="button"
              @click="showNotificationsPanel = false"
              class="w-8 h-8 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-600 flex items-center justify-center cursor-pointer"
            >
              <i class="fa-solid fa-xmark"></i>
            </button>
          </div>

          <div class="flex items-center justify-between gap-2 mb-4 flex-wrap">
            <button
              type="button"
              @click="requestBrowserNotificationPermission"
              class="px-3 py-1.5 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 text-[11px] font-bold cursor-pointer transition"
            >
              <i class="fa-solid fa-desktop mr-1"></i> Activer alertes navigateur
            </button>
            <button
              v-if="unreadNotificationsCount > 0"
              type="button"
              @click="markAllNotificationsRead"
              class="text-[11px] font-bold text-slate-500 hover:text-emerald-700 cursor-pointer"
            >
              Tout marquer comme lu
            </button>
          </div>

          <div class="space-y-2.5">
            <div
              v-for="n in myNotifications"
              :key="n.id"
              @click="markNotificationRead(n)"
              :class="n.read ? 'bg-slate-50 border-slate-200 opacity-75' : 'bg-emerald-50/70 border-emerald-300 shadow-2xs'"
              class="p-3.5 rounded-xl border cursor-pointer hover:bg-white transition space-y-1"
            >
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-black text-slate-900">{{ n.title }}</span>
                <span v-if="!n.read" class="w-2 h-2 rounded-full bg-rose-600 flex-shrink-0"></span>
              </div>
              <p class="text-xs text-slate-700 leading-relaxed">{{ n.message }}</p>
              <div class="text-[10px] text-slate-400">
                {{ new Date(n.created_at).toLocaleString('fr-FR', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' }) }}
              </div>
            </div>

            <div v-if="myNotifications.length === 0" class="text-center py-12 text-xs text-slate-400 italic">
              Aucune notification pour le moment.
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- ================= MODALE DISCUSSION BESOIN MATÉRIEL (LOGISTIQUE / TRÉSORERIE) ================= -->
    <div
      v-if="showMaterialDiscussionModal && discussionTargetItem"
      @click.self="showMaterialDiscussionModal = false"
      class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4"
    >
      <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl space-y-4">
        <div class="flex items-start justify-between gap-3 border-b border-slate-100 pb-3">
          <div>
            <span class="text-[10px] font-black uppercase tracking-wider text-emerald-700">
              Suivi de discussion — Pôle {{ discussionTargetItem.pole }}
            </span>
            <h3 class="text-base font-black text-slate-900">
              {{ discussionTargetItem.article }} (x{{ discussionTargetItem.quantite }})
            </h3>
          </div>
          <button
            type="button"
            @click="showMaterialDiscussionModal = false"
            class="text-slate-400 hover:text-slate-700 cursor-pointer"
          >
            <i class="fa-solid fa-xmark text-lg"></i>
          </button>
        </div>

        <div class="flex gap-2">
          <button
            v-if="canAccessDiscussionChannel(discussionTargetItem, 'logistique')"
            type="button"
            @click="activeDiscussionChannel = 'logistique'"
            :class="activeDiscussionChannel === 'logistique' ? 'bg-emerald-700 text-white font-bold' : 'bg-slate-100 text-slate-600 font-semibold'"
            class="flex-1 py-2 px-3 rounded-xl text-xs transition cursor-pointer"
          >
            Fil Logistique ({{ getThreadForRequest(discussionTargetItem.id, 'logistique').length }})
          </button>
          <button
            v-if="canAccessDiscussionChannel(discussionTargetItem, 'tresorerie')"
            type="button"
            @click="activeDiscussionChannel = 'tresorerie'"
            :class="activeDiscussionChannel === 'tresorerie' ? 'bg-amber-600 text-white font-bold' : 'bg-slate-100 text-slate-600 font-semibold'"
            class="flex-1 py-2 px-3 rounded-xl text-xs transition cursor-pointer"
          >
            Fil Trésorerie ({{ getThreadForRequest(discussionTargetItem.id, 'tresorerie').length }})
          </button>
        </div>

        <div class="bg-slate-50 border border-slate-200 rounded-2xl p-3.5 max-h-64 overflow-y-auto space-y-2.5">
          <div
            v-for="msg in currentThreadMessages"
            :key="msg.id"
            class="p-3 rounded-xl bg-white border border-slate-200/80 shadow-2xs space-y-1"
          >
            <div class="flex items-center justify-between text-[10px]">
              <span class="font-black text-emerald-800">{{ msg.sender_label }}</span>
              <span class="text-slate-400">
                {{ new Date(msg.created_at).toLocaleString('fr-FR', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' }) }}
              </span>
            </div>
            <p class="text-xs text-slate-800 whitespace-pre-wrap leading-relaxed">{{ msg.message }}</p>
          </div>

          <div v-if="currentThreadMessages.length === 0" class="text-center py-8 text-xs text-slate-400 italic">
            Aucun message dans ce fil pour l'instant. Écrivez ci-dessous pour démarrer l'échange.
          </div>
        </div>

        <form @submit.prevent="sendDiscussionMessage" class="flex gap-2">
          <input
            v-model="newDiscussionMessage"
            type="text"
            placeholder="Répondre au commentaire..."
            class="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
          />
          <button
            type="submit"
            :disabled="sendingDiscussionMessage || !newDiscussionMessage.trim()"
            class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer transition disabled:opacity-50"
          >
            Envoyer
          </button>
        </form>
      </div>
    </div>

    <!-- ================= MODALE MODIFICATION D'UNE PHOTO (DOSSARDS & LÉGENDE) ================= -->
    <div v-if="editingPhoto" @click.self="editingPhoto = null" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl space-y-4">
        <div class="flex justify-between items-center border-b border-slate-100 pb-3">
          <h3 class="text-base font-black text-slate-900">Dossards & Infos de la photo</h3>
          <button @click="editingPhoto = null" class="text-slate-400 hover:text-slate-700 cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <div class="h-44 rounded-xl overflow-hidden bg-slate-100 border border-slate-200">
          <img :src="editingPhoto.image_url" class="w-full h-full object-contain" />
        </div>

        <form @submit.prevent="saveEditedPhoto" class="space-y-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Numéros de dossards visibles</label>
            <input
              v-model="editPhotoForm.bibsText"
              type="text"
              placeholder="Ex: 12, 48, 302"
              class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-mono outline-none focus:border-emerald-600"
            />
            <p class="text-[10px] text-slate-400 mt-1">Séparez les numéros par une virgule ou un espace.</p>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Catégorie</label>
            <select v-model="editPhotoForm.category" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option v-for="cat in photoCategories" :key="cat.id" :value="cat.id">{{ cat.label }}</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Légende</label>
            <input
              v-model="editPhotoForm.caption"
              type="text"
              placeholder="Ex: Arrivée 6 km..."
              class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
            />
          </div>

          <div class="flex justify-end gap-2 pt-2">
            <button type="button" @click="editingPhoto = null" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer">Enregistrer</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE AJOUT / MODIFICATION VILLAGE SOLIDAIRE ================= -->
    <div v-if="showVillageModal" @click.self="showVillageModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
        <div class="flex justify-between items-center border-b border-slate-100 pb-3 mb-4">
          <h3 class="text-base font-black text-slate-900">
            {{ editingVillageItem ? 'Modifier le stand / activité' : 'Ajouter au Village Solidaire' }}
          </h3>
          <button @click="showVillageModal = false" class="text-slate-400 hover:text-slate-700 cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <form @submit.prevent="saveVillageItem" class="space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nom du stand ou de l'animation *</label>
            <input v-model="villageForm.title" required type="text" placeholder="Ex: Stand France Alzheimer 37" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 bg-slate-50 p-3.5 rounded-2xl border border-slate-200">
            <div>
              <label class="block text-[10px] font-black uppercase text-slate-600 mb-1">Zone d'emplacement</label>
              <select v-model="villageForm.layout_zone" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                <option value="auto">Automatique (1ère carte à gauche, reste à droite)</option>
                <option value="left">Bandeau de présentation (Gauche)</option>
                <option value="right">Grille des cartes (Droite)</option>
              </select>
            </div>

            <div class="flex items-center pt-4 sm:pt-5">
              <label class="inline-flex items-center gap-2 cursor-pointer text-xs font-bold text-slate-700">
                <input v-model="villageForm.is_wide" type="checkbox" class="rounded text-emerald-600 w-4 h-4" />
                <span>Carte large (2 colonnes dans la grille)</span>
              </label>
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Description</label>
            <textarea v-model="villageForm.description" rows="3" placeholder="Détails de l'animation ou du stand..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"></textarea>
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Icône (si pas d'image)</label>
              <select v-model="villageForm.icon" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                <option v-for="ic in villageIconOptions" :key="ic.id" :value="ic.id">{{ ic.label }}</option>
              </select>
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Couleur de badge</label>
              <select v-model="villageForm.color_theme" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                <option value="amber">Or / Ambre</option>
                <option value="emerald">Vert Émeraude</option>
                <option value="rose">Rose / Santé</option>
                <option value="sky">Bleu Ciel</option>
              </select>
            </div>
          </div>

          <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">
            <label class="block text-xs font-bold uppercase text-slate-600">Logo / Image (optionnel — remplace l'icône)</label>

            <div class="flex items-center gap-3">
              <label class="px-3.5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white text-xs font-bold rounded-xl cursor-pointer transition flex items-center gap-1.5 shadow-2xs">
                <i class="fa-solid fa-upload"></i>
                <span>{{ uploadingVillageImg ? 'Importation...' : 'Importer un fichier' }}</span>
                <input type="file" accept="image/*" @change="handleVillageImageUpload" class="hidden" />
              </label>

              <button
                v-if="villageForm.image_url"
                type="button"
                @click="villageForm.image_url = ''"
                class="text-xs text-rose-600 font-bold hover:underline cursor-pointer"
              >
                Retirer le logo
              </button>
            </div>

            <input v-model="villageForm.image_url" type="url" placeholder="Ou collez une URL d'image (https://...)" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono outline-none focus:border-emerald-600 bg-white" />

            <div v-if="villageForm.image_url" class="space-y-3 pt-2 border-t border-slate-200">
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
                <div>
                  <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Format du logo</label>
                  <select v-model="villageForm.logo_fit" class="w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-bold bg-white">
                    <option value="original">Proportions originales (sans déformation)</option>
                    <option value="cover">Carré recadré (photo)</option>
                  </select>
                </div>

                <div>
                  <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Hauteur d'affichage</label>
                  <select v-model="villageForm.logo_size" class="w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-bold bg-white">
                    <option value="sm">Petit (36 px)</option>
                    <option value="md">Moyen (48 px)</option>
                    <option value="lg">Grand (64 px)</option>
                    <option value="xl">Très grand (80 px)</option>
                  </select>
                </div>

                <div>
                  <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Fond du logo</label>
                  <select v-model="villageForm.logo_bg" class="w-full px-2.5 py-1.5 rounded-lg border border-slate-300 text-xs font-bold bg-white">
                    <option value="white">Cartouche blanc (recommandé)</option>
                    <option value="transparent">Transparent (sans fond)</option>
                  </select>
                </div>
              </div>

              <div class="flex items-center gap-3 p-3 rounded-xl bg-emerald-950/90">
                <div
                  :class="[
                    villageForm.logo_bg === 'white' ? 'bg-white px-2.5 py-1.5 rounded-xl shadow-xs' : '',
                    'inline-flex items-center justify-center overflow-hidden'
                  ]"
                >
                  <img
                    :src="villageForm.image_url"
                    :class="[
                      villageForm.logo_fit === 'cover' ? 'w-12 h-12 object-cover rounded-lg' : 'w-auto object-contain',
                      villageForm.logo_fit !== 'cover' && villageForm.logo_size === 'sm' ? 'h-9' : '',
                      villageForm.logo_fit !== 'cover' && villageForm.logo_size === 'md' ? 'h-12' : '',
                      villageForm.logo_fit !== 'cover' && villageForm.logo_size === 'lg' ? 'h-16' : '',
                      villageForm.logo_fit !== 'cover' && villageForm.logo_size === 'xl' ? 'h-20' : ''
                    ]"
                  />
                </div>
                <span class="text-[11px] text-emerald-100">Aperçu réel sur le bandeau du site</span>
              </div>
            </div>
          </div>

          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button type="button" @click="showVillageModal = false" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer">Enregistrer</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE AJOUT / MODIFICATION PROGRAMME ================= -->
    <div v-if="showProgramModal" @click.self="showProgramModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl">
        <div class="flex justify-between items-center border-b border-slate-100 pb-3 mb-4">
          <h3 class="text-base font-black text-slate-900">
            {{ editingProgramItem ? "Modifier l'horaire" : 'Ajouter un moment au programme' }}
          </h3>
          <button @click="showProgramModal = false" class="text-slate-400 hover:text-slate-700 cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <form @submit.prevent="saveProgramItem" class="space-y-4">
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Période</label>
              <select v-model="programForm.periode" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                <option value="matin">Matinée</option>
                <option value="aprem">Après-midi</option>
              </select>
            </div>
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Horaire affiché *</label>
              <input v-model="programForm.time_label" required type="text" placeholder="Ex: 09h30" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold outline-none focus:border-emerald-600" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Badge / Étiquette (optionnel)</label>
            <input v-model="programForm.tag" type="text" placeholder="Ex: Course • 10 km" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Intitulé *</label>
            <input v-model="programForm.title" required type="text" placeholder="Ex: Départ du 10 km" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Description</label>
            <textarea v-model="programForm.description" rows="2" placeholder="Précisions complémentaires..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"></textarea>
          </div>

          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button type="button" @click="showProgramModal = false" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer">Enregistrer</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE CHANGEMENT DE COMPTE ================= -->
    <div v-if="showSwitchAccountModal" @click.self="showSwitchAccountModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-md w-full p-8 shadow-2xl">
        <div class="flex justify-between items-center mb-5 pb-3 border-b border-slate-100">
          <h3 class="text-lg font-extrabold text-slate-900">Changer de compte</h3>
          <button @click="showSwitchAccountModal = false" class="text-slate-400 hover:text-slate-700 cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <form @submit.prevent="handleLogin" class="space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">E-mail du pôle</label>
            <input v-model="loginEmail" required type="email" placeholder="sponsor@pasdoubli.fr" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:border-emerald-600 outline-none" />
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Mot de passe</label>
            <input v-model="loginPassword" required type="password" placeholder="••••••••" class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:border-emerald-600 outline-none" />
          </div>

          <p v-if="loginError" class="text-xs text-rose-600 font-semibold text-center">{{ loginError }}</p>

          <div class="flex justify-end gap-2 pt-2">
            <button type="button" @click="showSwitchAccountModal = false" class="px-4 py-2.5 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer shadow-sm">Basculer</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE AJOUT / MODIFICATION PROSPECT ENTREPRISE ================= -->
    <div v-if="showProspectModal" @click.self="showProspectModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl max-h-[90vh] overflow-y-auto">
        <div class="flex justify-between items-center pb-3 mb-4 border-b border-slate-100">
          <h3 class="text-base font-black text-slate-900">
            {{ editingProspect ? 'Modifier la fiche entreprise' : 'Ajouter une entreprise à prospecter' }}
          </h3>
          <button @click="showProspectModal = false" class="text-slate-400 hover:text-slate-700 cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <form @submit.prevent="saveProspect" class="space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nom de l'entreprise *</label>
              <input v-model="prospectForm.nom_entreprise" required type="text" placeholder="Ex: Boulangerie du Centre" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Statut prospection</label>
              <select v-model="prospectForm.statut" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600">
                <option v-for="st in prospectStatusList" :key="st.id" :value="st.id">{{ st.label }}</option>
              </select>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Interlocuteur (Entreprise)</label>
              <input v-model="prospectForm.nom_contact" type="text" placeholder="M. Dupont (Gérant)" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Contact dans l'asso</label>
              <input v-model="prospectForm.contact_asso" type="text" placeholder="Ex: Papa de Thomas, Julie..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Téléphone</label>
              <input v-model="prospectForm.telephone" type="tel" placeholder="02 47 ..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">E-mail</label>
              <input v-model="prospectForm.email" type="email" placeholder="contact@entreprise.fr" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Adresse postale</label>
              <input v-model="prospectForm.adresse_postale" type="text" placeholder="Rue, Code postal, Ville" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Responsable du suivi</label>
              <input v-model="prospectForm.responsable" type="text" placeholder="Membre qui gère le dossier" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Notes / Détails de négociation</label>
            <textarea v-model="prospectForm.notes" rows="2" placeholder="Promesse de don matériel, montant envisagé..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"></textarea>
          </div>

          <div class="flex justify-end gap-2 pt-3 border-t border-slate-100">
            <button type="button" @click="showProspectModal = false" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer shadow-xs">
              {{ editingProspect ? 'Enregistrer les modifications' : "Ajouter à l'annuaire" }}
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE AJOUT DEMANDE MATÉRIEL ================= -->
    <div v-if="showMaterialModal" @click.self="showMaterialModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl">
        <div class="flex justify-between items-center pb-3 mb-4 border-b border-slate-100">
          <h3 class="text-base font-black text-slate-900">Demander du matériel</h3>
          <button @click="showMaterialModal = false" class="text-slate-400 hover:text-slate-700 cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <form @submit.prevent="submitMaterialRequest" class="space-y-4">
          <div v-if="isDirection">
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Pôle demandeur</label>
            <select v-model="materialForm.pole" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option v-for="p in allPoles" :key="p.id" :value="p.id">{{ p.label }}</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Article / Matériel souhaité *</label>
            <input v-model="materialForm.article" required type="text" placeholder="Ex: Tables pliantes, gobelets, rubalise..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Quantité *</label>
              <input v-model.number="materialForm.quantite" required type="number" min="1" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Prix indicatif unitaire (€)</label>
              <input v-model.number="materialForm.estimated_price" type="number" step="0.01" min="0" placeholder="Optionnel" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">
              Justification du besoin <span class="text-rose-600">* (Obligatoire)</span>
            </label>
            <textarea v-model="materialForm.details" required rows="3" placeholder="Expliquez à quoi servira ce matériel, où il sera installé..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"></textarea>
          </div>

          <div class="flex justify-end gap-2 pt-2">
            <button type="button" @click="showMaterialModal = false" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer">Envoyer la demande</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE MODIFICATION DEMANDE MATÉRIEL ================= -->
    <div v-if="showEditMaterialModal" @click.self="showEditMaterialModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl">
        <div class="flex justify-between items-center pb-3 mb-4 border-b border-slate-100">
          <h3 class="text-base font-black text-slate-900">Modifier la demande matériel</h3>
          <button @click="showEditMaterialModal = false" class="text-slate-400 hover:text-slate-700 cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <form @submit.prevent="saveEditedMaterial" class="space-y-4">
          <div v-if="isDirection || isLogistiqueOrDirection || isTresorerieOrDirection">
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Pôle</label>
            <select v-model="editMaterialForm.pole" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option v-for="p in allPoles" :key="p.id" :value="p.id">{{ p.label }}</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Article / Matériel *</label>
            <input v-model="editMaterialForm.article" required type="text" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
          </div>

          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Quantité *</label>
              <input v-model.number="editMaterialForm.quantite" required type="number" min="1" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Prix indicatif unitaire (€)</label>
              <input v-model.number="editMaterialForm.estimated_price" type="number" step="0.01" min="0" placeholder="Optionnel" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">
              Justification du besoin <span class="text-rose-600">* (Obligatoire)</span>
            </label>
            <textarea v-model="editMaterialForm.details" required rows="3" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"></textarea>
          </div>

          <div class="flex justify-end gap-2 pt-2">
            <button type="button" @click="showEditMaterialModal = false" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer">Enregistrer</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE ARBITRAGE LOGISTIQUE / TRÉSORERIE ================= -->
    <div v-if="showDecisionModal && decisionTargetItem" @click.self="showDecisionModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl">
        <div class="flex justify-between items-center pb-3 mb-4 border-b border-slate-100">
          <div>
            <span class="text-[10px] font-black uppercase tracking-wider text-emerald-700">
              Arbitrage {{ decisionType === 'logistique' ? 'Pôle Logistique' : 'Trésorerie' }}
            </span>
            <h3 class="text-base font-black text-slate-900">{{ decisionTargetItem.article }} (x{{ decisionTargetItem.quantite }})</h3>
          </div>
          <button @click="showDecisionModal = false" class="text-slate-400 hover:text-slate-700 cursor-pointer"><i class="fa-solid fa-xmark"></i></button>
        </div>

        <form @submit.prevent="saveDecision" class="space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Décision</label>
            <select v-model="decisionForm.status" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600">
              <option value="valide">Validé (Accordé)</option>
              <option value="en_attente">En attente d'étude</option>
              <option value="refuse">Refusé (Justification requise)</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">
              Commentaire / Justification
              <span v-if="decisionForm.status === 'refuse'" class="text-rose-600">* (Obligatoire)</span>
            </label>
            <textarea v-model="decisionForm.comment" rows="3" placeholder="Ex: Matériel déjà en stock chez la mairie, budget validé jusqu'à 50 €..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"></textarea>
          </div>

          <div class="flex justify-end gap-2 pt-2">
            <button type="button" @click="showDecisionModal = false" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer shadow-xs">Valider la décision</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE UNIFIÉE POST-IT (INFOS, DATE, ÉTAPES & COMMENTAIRES) ================= -->
    <div v-if="showTaskModal" @click.self="showTaskModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-2xl w-full p-6 sm:p-8 shadow-2xl max-h-[90vh] overflow-y-auto space-y-6">
        <div class="flex items-start justify-between gap-4 pb-4 border-b border-slate-100">
          <div>
            <span class="text-[11px] font-bold uppercase tracking-wider text-emerald-700">
              {{ editingTask ? 'Édition du Post-it' : 'Nouveau Post-it' }} — Pôle {{ allPoles.find(p => p.id === selectedPole)?.label }}
            </span>
            <h3 class="text-xl font-black text-slate-900 mt-0.5">
              {{ taskForm.titre || 'Titre du post-it...' }}
            </h3>
          </div>
          <button @click="showTaskModal = false" class="text-slate-400 hover:text-slate-700 cursor-pointer p-1">
            <i class="fa-solid fa-xmark text-lg"></i>
          </button>
        </div>

        <form @submit.prevent="saveTask" class="space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Titre de la tâche *</label>
              <input v-model="taskForm.titre" required type="text" placeholder="Ex: Contacter la mairie pour les barrières" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs focus:border-emerald-600 outline-none font-semibold" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Colonne Kanban</label>
              <select v-model="taskForm.status" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none">
                <option v-for="c in columns" :key="c.id" :value="c.id">{{ c.label }}</option>
              </select>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Responsable / Assigné à</label>
              <input v-model="taskForm.assigne_a" type="text" placeholder="Ex: Thomas, Lucie, Trésorerie..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs focus:border-emerald-600 outline-none" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Date limite / Échéance</label>
              <input v-model="taskForm.due_date" type="date" class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs font-mono focus:border-emerald-600 outline-none bg-white" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1.5">Couleur du contour</label>
            <div class="flex flex-wrap gap-2">
              <button 
                type="button" 
                v-for="opt in postItColorOptions" 
                :key="opt.id" 
                @click="taskForm.border_color = opt.id"
                :class="[
                  opt.colorClass,
                  taskForm.border_color === opt.id ? 'ring-2 ring-offset-2 ring-emerald-700 font-bold scale-105' : 'opacity-75 hover:opacity-100'
                ]"
                class="px-2.5 py-1 rounded-lg border-2 text-[11px] transition cursor-pointer"
              >
                {{ opt.label }}
              </button>
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Description / Détails</label>
            <textarea v-model="taskForm.description" rows="2" placeholder="Détails complémentaires..." class="w-full px-3.5 py-2 rounded-xl border border-slate-300 text-xs focus:border-emerald-600 outline-none"></textarea>
          </div>

          <div class="flex justify-end gap-2 pt-2">
            <button type="submit" :disabled="taskSaving" class="px-5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer shadow-xs disabled:opacity-50">
              {{ taskSaving ? 'Enregistrement...' : (editingTask ? 'Enregistrer les modifications' : 'Créer le post-it') }}
            </button>
          </div>
        </form>

        <!-- SECTION ÉTAPES -->
        <div class="bg-slate-50 rounded-2xl p-4 border border-slate-200 space-y-3">
          <div class="flex items-center justify-between">
            <h4 class="text-xs font-black uppercase tracking-wider text-slate-700 flex items-center gap-1.5">
              <i class="fa-solid fa-list-check text-emerald-600"></i>
              <span>Étapes à valider ({{ activeModalSteps.filter(s => s.completed).length }}/{{ activeModalSteps.length }})</span>
            </h4>
          </div>

          <div class="space-y-2 max-h-40 overflow-y-auto">
            <div 
              v-for="step in activeModalSteps" 
              :key="step.id"
              class="flex items-center justify-between gap-2 p-2.5 bg-white rounded-xl border border-slate-200"
            >
              <label class="flex items-center gap-2.5 cursor-pointer flex-1 text-xs">
                <input type="checkbox" :checked="step.completed" @change="toggleStep(step)" class="rounded text-emerald-600 w-4 h-4 cursor-pointer" />
                <span :class="step.completed ? 'line-through text-slate-400' : 'text-slate-800 font-semibold'">{{ step.titre }}</span>
              </label>
              <button type="button" @click="deleteStep(step.id)" class="text-slate-400 hover:text-rose-600 cursor-pointer p-1">
                <i class="fa-solid fa-xmark text-xs"></i>
              </button>
            </div>
            <p v-if="activeModalSteps.length === 0" class="text-[11px] text-slate-400 italic text-center py-1">
              Aucune étape ajoutée.
            </p>
          </div>

          <div class="flex gap-2">
            <input 
              v-model="newStepTitle" 
              @keyup.enter.prevent="addStep"
              type="text" 
              placeholder="Ajouter une étape..." 
              class="flex-1 px-3 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600 bg-white" 
            />
            <button type="button" @click="addStep" class="px-3.5 py-2 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl cursor-pointer transition">
              Ajouter
            </button>
          </div>
        </div>

        <!-- SECTION COMMENTAIRES (AVEC MODIFICATION & SUPPRESSION) -->
        <div class="space-y-3 pt-2 border-t border-slate-100">
          <h4 class="text-xs font-black uppercase tracking-wider text-slate-700 flex items-center gap-1.5">
            <i class="fa-regular fa-comment-dots text-emerald-600"></i>
            <span>Commentaires & Échanges ({{ activeModalComments.length }})</span>
          </h4>

          <div class="space-y-2 max-h-48 overflow-y-auto">
            <div 
              v-for="c in activeModalComments" 
              :key="c.id"
              class="p-3 rounded-xl bg-slate-50 border border-slate-200/70 space-y-1.5"
            >
              <div class="flex items-center justify-between text-[11px]">
                <span class="font-bold text-emerald-800">{{ c.auteur }}</span>
                <div class="flex items-center gap-2">
                  <span v-if="c.created_at" class="text-slate-400 text-[10px]">
                    {{ new Date(c.created_at).toLocaleDateString('fr-FR', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' }) }}
                  </span>
                  <button
                    type="button"
                    @click="startEditComment(c)"
                    class="text-slate-400 hover:text-emerald-700 cursor-pointer p-0.5"
                    title="Modifier le commentaire"
                  >
                    <i class="fa-solid fa-pen text-[10px]"></i>
                  </button>
                  <button
                    type="button"
                    @click="deleteComment(c.id)"
                    class="text-slate-400 hover:text-rose-600 cursor-pointer p-0.5"
                    title="Supprimer le commentaire"
                  >
                    <i class="fa-solid fa-trash text-[10px]"></i>
                  </button>
                </div>
              </div>

              <div v-if="editingCommentId === c.id" class="space-y-2 pt-1">
                <textarea
                  v-model="editingCommentText"
                  rows="2"
                  class="w-full px-3 py-1.5 rounded-lg border border-emerald-400 text-xs bg-white outline-none"
                ></textarea>
                <div class="flex justify-end gap-1.5">
                  <button
                    type="button"
                    @click="cancelEditComment"
                    class="px-2.5 py-1 bg-slate-200 text-slate-700 rounded-lg text-[11px] font-bold cursor-pointer"
                  >
                    Annuler
                  </button>
                  <button
                    type="button"
                    @click="saveEditedComment(c)"
                    class="px-2.5 py-1 bg-emerald-700 text-white rounded-lg text-[11px] font-bold cursor-pointer"
                  >
                    Enregistrer
                  </button>
                </div>
              </div>

              <p v-else class="text-xs text-slate-700 whitespace-pre-wrap">{{ c.commentaire }}</p>
            </div>
            <p v-if="activeModalComments.length === 0" class="text-center text-xs text-slate-400 italic py-2">
              Aucun commentaire sur ce post-it.
            </p>
          </div>

          <div class="flex gap-2">
            <input 
              v-model="newComment" 
              @keyup.enter.prevent="addComment"
              type="text" 
              placeholder="Écrire un commentaire..." 
              class="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs focus:border-emerald-600 outline-none" 
            />
            <button type="button" @click="addComment" class="px-4 py-2.5 bg-slate-900 hover:bg-slate-800 text-white font-bold text-xs rounded-xl cursor-pointer transition">
              Envoyer
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- ================= MODALE AJOUT FAQ ================= -->
    <div v-if="showFaqModal" @click.self="showFaqModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-lg w-full p-8 shadow-2xl">
        <h3 class="text-lg font-extrabold text-slate-900 mb-4">Publier sur la Foire Aux Questions</h3>
        <form @submit.prevent="handleSaveFaq" class="space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Question</label>
            <textarea v-model="faqForm.question" required rows="2" class="w-full p-3 rounded-xl border border-slate-300 text-xs"></textarea>
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Réponse officielle</label>
            <textarea v-model="faqForm.reponse" required rows="4" class="w-full p-3 rounded-xl border border-slate-300 text-xs"></textarea>
          </div>
          <div class="flex justify-end gap-2">
            <button type="button" @click="showFaqModal = false" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-emerald-700 text-white font-bold text-xs rounded-xl cursor-pointer">Publier</button>
          </div>
        </form>
      </div>
    </div>

    <!-- ================= MODALE SPONSOR OFFICIEL SITE ================= -->
    <div v-if="showSponsorModal" @click.self="showSponsorModal = false" class="fixed inset-0 z-50 bg-black/50 backdrop-blur-xs flex items-center justify-center p-4">
      <div class="bg-white rounded-3xl max-w-lg w-full p-8 shadow-2xl">
        <h3 class="text-lg font-extrabold text-slate-900 mb-4">{{ editingSponsor ? 'Modifier le sponsor' : 'Ajouter un sponsor officiel' }}</h3>
        <form @submit.prevent="handleSaveSponsor" class="space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nom de l'entreprise / partenaire *</label>
            <input v-model="sponsorForm.nom" required type="text" class="w-full p-3 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Lien du logo (URL image)</label>
            <input v-model="sponsorForm.logo_url" type="url" placeholder="https://..." class="w-full p-3 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Site internet (URL)</label>
            <input v-model="sponsorForm.website_url" type="url" placeholder="https://..." class="w-full p-3 rounded-xl border border-slate-300 text-xs" />
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Présentation courte</label>
            <textarea v-model="sponsorForm.description" rows="2" class="w-full p-3 rounded-xl border border-slate-300 text-xs"></textarea>
          </div>
          <div class="flex justify-end gap-2">
            <button type="button" @click="showSponsorModal = false" class="px-4 py-2 bg-slate-100 text-slate-700 font-bold text-xs rounded-xl cursor-pointer">Annuler</button>
            <button type="submit" class="px-5 py-2 bg-amber-500 text-white font-bold text-xs rounded-xl cursor-pointer">Enregistrer</button>
          </div>
        </form>
      </div>
    </div>

  </div>
</template>