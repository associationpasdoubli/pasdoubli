<script setup>
import { ref, computed, onMounted } from 'vue';
import { supabase } from '../../services/supabase';
import { useToast } from '../../composables/useToast';
import { jsPDF } from 'jspdf';
const { triggerToast } = useToast();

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
  if (tab === 'poles') return accessiblePoles.value.length > 0;
  if (tab === 'materiel') return r !== 'tresorerie';
  if (tab === 'budget_tresorerie') return r === 'tresorerie';
  if (tab === 'photos') return r === 'animation';
  if (tab === 'messages') return r === 'communication';
  if (tab === 'benevoles') return r === 'communication';
  if (tab === 'faq') return r === 'communication';
  if (tab === 'annuaire_sponsors') return r === 'sponsor';
  if (tab === 'besoins_sponsors') return r === 'sponsor';
  if (tab === 'cagnotte') return r === 'tresorerie';
  if (tab === 'factures_docs') return r === 'sponsor' || r === 'tresorerie';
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
const ASSO_LEGAL_INFO = {
  name: "ASSOCIATION PAS D'OUBLI",
  address: 'Place, 37270 Athée-sur-Cher',
  siren: '131136814',
  siret: '13113681400012',
  rna: 'W372021480',
  ape: '94.99Z',
  email: 'contact@pasdoubli.fr',
  website: 'https://pasdoubli.fr',
  eventLabel: 'Dimanche 23 mai 2027'
};

const financialDocuments = ref([]);
const activeDocSection = ref('facture_sponsoring'); // 'facture_sponsoring' | 'attestation_don' | 'facture_materiel'
const previewFinancialDoc = ref(null);
const savingFinancialDoc = ref(false);

const docSectionConfigs = [
  {
    id: 'facture_sponsoring',
    title: '1. Facture — Sponsoring Financier',
    prefix: 'FACT-2027-',
    badge: 'bg-emerald-100 text-emerald-800 border-emerald-200'
  },
  {
    id: 'attestation_don',
    title: '2. Attestation de Don / Reçu',
    prefix: 'DON-2027-',
    badge: 'bg-sky-100 text-sky-800 border-sky-200'
  },
  {
    id: 'facture_materiel',
    title: '3. Facture — Dotation / Matériel',
    prefix: 'PART-2027-',
    badge: 'bg-amber-100 text-amber-800 border-amber-200'
  }
];

const getNextDocNumber = (type) => {
  const prefix = docSectionConfigs.find(c => c.id === type)?.prefix || 'DOC-2027-';
  const maxNum = financialDocuments.value
    .filter(d => d.doc_type === type)
    .reduce((max, d) => {
      const match = String(d.doc_number || '').match(/(\d+)\s*$/);
      const num = match ? parseInt(match[1], 10) : 0;
      return Math.max(max, num);
    }, 0);

  return `${prefix}${String(maxNum + 1).padStart(3, '0')}`;
};

const financialForms = ref({
  facture_sponsoring: {
    doc_number: 'FACT-2027-001',
    issue_date: new Date().toISOString().slice(0, 10),
    partner_name: '',
    contact_name: '',
    contact_role: '',
    partner_address: '',
    partner_siret: '',
    amount: 0,
    counterpart_pack: 'pack_supporter',
    custom_counterpart: ''
  },
  attestation_don: {
    doc_number: 'DON-2027-001',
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
    doc_number: 'PART-2027-001',
    issue_date: new Date().toISOString().slice(0, 10),
    partner_name: '',
    contact_name: '',
    contact_role: '',
    partner_address: '',
    partner_siret: '',
    amount: 0,
    material_details: '',
    counterpart_pack: 'pack_supporter',
    custom_counterpart: ''
  }
});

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

  previewFinancialDoc.value = {
    ...f,
    doc_type: type,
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

  const resolvedCounterparts =
    type === 'attestation_don'
      ? null
      : f.counterpart_pack === 'autre'
        ? (f.custom_counterpart?.trim() || null)
        : (counterpartOptions.find(o => o.id === f.counterpart_pack)?.details || null);

  savingFinancialDoc.value = true;
  try {
    const payload = {
      doc_type: type,
      doc_number: f.doc_number.trim(),
      issue_date: f.issue_date || new Date().toISOString().slice(0, 10),
      partner_type: f.partner_type || 'Entreprise',
      partner_name: f.partner_name.trim(),
      contact_name: f.contact_name?.trim() || null,
      contact_role: f.contact_role?.trim() || null,
      partner_address: f.partner_address?.trim() || null,
      partner_siret: f.partner_siret?.trim() || null,
      partner_contact_info: f.partner_contact_info?.trim() || null,
      amount: Number(f.amount) || 0,
      amount_words: f.amount_words?.trim() || null,
      payment_mode: f.payment_mode?.trim() || null,
      material_details: f.material_details?.trim() || null,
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
    financialForms.value[type] = {
      ...financialForms.value[type],
      doc_number: getNextDocNumber(type),
      partner_name: '',
      contact_name: '',
      contact_role: '',
      partner_address: '',
      partner_siret: '',
      partner_contact_info: '',
      amount: 0,
      amount_words: '',
      material_details: '',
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

const loadSignatureDataUrl = () => {
  return new Promise((resolve) => {
    const img = new Image();
    img.crossOrigin = 'anonymous';
    img.onload = () => {
      const canvas = document.createElement('canvas');
      canvas.width = img.width;
      canvas.height = img.height;
      const ctx = canvas.getContext('2d');
      ctx.drawImage(img, 0, 0);
      resolve(canvas.toDataURL('image/png'));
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
  const dateFr = new Date(`${doc.issue_date}T00:00:00`).toLocaleDateString('fr-FR');
  const amountFmt = `${Number(doc.amount || 0).toFixed(2).replace('.', ',')} €`;
  const sigDataUrl = await loadSignatureDataUrl();

  pdf.setFont('helvetica', 'bold');
  pdf.setFontSize(13);
  pdf.setTextColor(7, 41, 27);
  pdf.text(ASSO_LEGAL_INFO.name, 15, 18);

  pdf.setFont('helvetica', 'normal');
  pdf.setFontSize(9);
  pdf.setTextColor(60, 60, 60);
  pdf.text('Association régie par la loi du 1er juillet 1901', 15, 23);
  pdf.text(`Siège social : ${ASSO_LEGAL_INFO.address}`, 15, 28);
  pdf.text(`N° RNA : ${ASSO_LEGAL_INFO.rna}  |  N° SIREN : ${ASSO_LEGAL_INFO.siren}  |  N° SIRET : ${ASSO_LEGAL_INFO.siret}  |  Code APE : ${ASSO_LEGAL_INFO.ape}`, 15, 33);
  pdf.text(`E-mail : ${ASSO_LEGAL_INFO.email}  |  Site web : ${ASSO_LEGAL_INFO.website}`, 15, 38);

  pdf.setDrawColor(31, 122, 76);
  pdf.setLineWidth(0.6);
  pdf.line(15, 42, 195, 42);

  let y = 52;

  if (doc.doc_type === 'facture_sponsoring') {
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(18);
    pdf.setTextColor(31, 122, 76);
    pdf.text('FACTURE', 15, y);

    pdf.setFontSize(11);
    pdf.setTextColor(20, 20, 20);
    pdf.text(`FACTURE N° ${doc.doc_number}`, 15, y + 7);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(9.5);
    pdf.text(`Date d'émission : ${dateFr}`, 15, y + 13);
    pdf.text(`Date de l'événement : ${ASSO_LEGAL_INFO.eventLabel}`, 15, y + 18);

    pdf.setFillColor(248, 250, 252);
    pdf.rect(110, y - 4, 85, 32, 'F');
    pdf.setFont('helvetica', 'bold');
    pdf.text('Destinataire :', 114, y + 2);
    pdf.setFont('helvetica', 'normal');
    pdf.text(`Facturé à : ${doc.partner_name}`, 114, y + 8);
    if (doc.contact_name) pdf.text(`À l'attention de : ${doc.contact_name}${doc.contact_role ? ` (${doc.contact_role})` : ''}`, 114, y + 13);
    if (doc.partner_address) pdf.text(`Adresse : ${doc.partner_address}`, 114, y + 18, { maxWidth: 78 });
    if (doc.partner_siret) pdf.text(`N° SIRET / TVA : ${doc.partner_siret}`, 114, y + 25);

    y += 38;
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(11);
    pdf.text('Détail des prestations', 15, y);
    y += 5;

    pdf.setFillColor(31, 122, 76);
    pdf.rect(15, y, 180, 8, 'F');
    pdf.setTextColor(255, 255, 255);
    pdf.setFontSize(9);
    pdf.text('Désignation de la prestation', 18, y + 5.5);
    pdf.text('Qté', 132, y + 5.5);
    pdf.text('Prix unit. net', 148, y + 5.5);
    pdf.text('Total net', 176, y + 5.5);

    y += 13;
    pdf.setTextColor(20, 20, 20);
    pdf.setFont('helvetica', 'bold');
    pdf.text('Prestation de partenariat publicitaire (Sponsoring)', 18, y);
    pdf.setFont('helvetica', 'normal');
    const counterpartsBlock = getResolvedCounterpartsText(doc);
    const descLines = pdf.splitTextToSize(
      `Événement sportif et solidaire « Pas d'Oubli » (Athée-sur-Cher, dimanche 23 mai 2027) organisé au profit de France Alzheimer 37.\n${counterpartsBlock ? `Contreparties incluses :\n${counterpartsBlock}` : ''}`,
      108
    );
    pdf.text(descLines, 18, y + 5);
    pdf.text('1', 134, y + 4);
    pdf.text(amountFmt, 148, y + 4);
    pdf.text(amountFmt, 174, y + 4);

    y += Math.max(28, descLines.length * 4.2 + 12);
    pdf.setFillColor(240, 253, 244);
    pdf.rect(15, y, 180, 9, 'F');
    pdf.setFont('helvetica', 'bold');
    pdf.text('TOTAL NET À PAYER', 18, y + 6);
    pdf.text(amountFmt, 174, y + 6);

    y += 16;
    pdf.setFontSize(9.5);
    pdf.text('Mentions légales et fiscales', 15, y);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(8.5);
    const legal1 = pdf.splitTextToSize(
      "- TVA non applicable : Association régie par la loi du 1er juillet 1901, non assujettie à la TVA en vertu de l'article 293 B du CGI.\n- Régime fiscal : Prestation de parrainage avec contreparties publicitaires individualisées, déductible au titre de l'article 39-1-7° du CGI.\n- Règlement : À réception par virement bancaire ou chèque à l'ordre de l'« Association Pas d'Oubli ».",
      180
    );
    pdf.text(legal1, 15, y + 5);
    y += 26;
  } else if (doc.doc_type === 'attestation_don') {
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
    pdf.text(`Montant versé : ${amountFmt}${doc.amount_words ? ` (${doc.amount_words})` : ''}`, 15, y + 6);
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
  } else {
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(14);
    pdf.setTextColor(31, 122, 76);
    pdf.text('FACTURE DE PARTENARIAT MATÉRIEL / DOTATION', 15, y);
    pdf.setFontSize(10);
    pdf.setTextColor(30, 30, 30);
    pdf.text(`Numéro : ${doc.doc_number}  |  Date d'émission : ${dateFr}`, 15, y + 6);

    y += 14;
    pdf.setFont('helvetica', 'bold');
    pdf.text('Partenaire :', 15, y);
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(9);
    pdf.text(`Entreprise : ${doc.partner_name}${doc.contact_name ? ` — À l'attention de ${doc.contact_name}` : ''}`, 15, y + 6);
    if (doc.partner_address) pdf.text(`Adresse : ${doc.partner_address}`, 15, y + 11);
    if (doc.partner_siret) pdf.text(`N° SIRET : ${doc.partner_siret}`, 15, y + 16);

    y += 24;
    pdf.setFont('helvetica', 'bold');
    pdf.setFontSize(10);
    pdf.text("Décompte de l'échange marchandise", 15, y);
    y += 6;
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(9);
    const counterpartsMat = getResolvedCounterpartsText(doc);
    pdf.text(`• Prestation de visibilité et communication (Sponsoring 23 mai 2027) : + ${amountFmt}`, 15, y);
    const matLines = pdf.splitTextToSize(
      `• Compensation par fourniture en nature (Dotation matériel : ${doc.material_details || 'Matériel fourni'}) : - ${amountFmt}${counterpartsMat ? `\nContreparties :\n${counterpartsMat}` : ''}`,
      180
    );
    pdf.text(matLines, 15, y + 6);

    y += Math.max(20, matLines.length * 4.2 + 10);
    pdf.setFillColor(240, 253, 244);
    pdf.rect(15, y, 180, 9, 'F');
    pdf.setFont('helvetica', 'bold');
    pdf.text('SOLDE FINANCIER À RÉGLER PAR LE PARTENAIRE : 0,00 €', 18, y + 6);

    y += 15;
    pdf.setFont('helvetica', 'normal');
    pdf.setFontSize(8.5);
    const legalMat = pdf.splitTextToSize(
      "TVA non applicable, art. 293 B du CGI. Facture réglée intégralement par compensation en nature (échange marchandise) valant justificatif comptable de sortie de stock / mise à disposition de matériel.",
      180
    );
    pdf.text(legalMat, 15, y);
    y += 16;
  }

  pdf.setFont('helvetica', 'bold');
  pdf.setFontSize(9.5);
  pdf.setTextColor(20, 20, 20);
  pdf.text(`Fait à Athée-sur-Cher, le ${dateFr}`, 120, y + 6);
  pdf.text("Pour l'Association Pas d'Oubli,", 120, y + 11);
  pdf.setFont('helvetica', 'normal');
  pdf.text(doc.validated_by || 'Thomas Rodrigues — Président', 120, y + 16);

  if (sigDataUrl) {
    pdf.addImage(sigDataUrl, 'PNG', 122, y + 18, 48, 22);
  }

  const cleanFileName = `${doc.doc_number.replace(/[^a-zA-Z0-9_-]/g, '_')}.pdf`;
  pdf.save(cleanFileName);
  triggerToast(`PDF ${cleanFileName} téléchargé !`);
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
if (canAccessTab('factures_docs') === true){
  fetchFinancialDocuments()
}
  if (isDirection.value) {
    fetchProgramAndSettings();
    fetchVillageItems();
    const { data: spData } = await supabase.from('sponsors').select('*').order('id', { ascending: true });
    if (spData) sponsors.value = spData;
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

      // 1. Ajoute le commentaire initial au fil de discussion de ce besoin matériel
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

      // 2. Envoie une notification à la Direction + au pôle demandeur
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

// Qui peut voir et répondre dans chaque fil :
// - Fil 'logistique' : Demandeur + Logistique + Direction
// - Fil 'tresorerie' : Demandeur + Trésorerie + Direction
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

    // Notifie automatiquement les autres acteurs concernés (Direction + Demandeur + Logistique/Trésorerie)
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

                      <!-- Bouton Discussion Logistique (Demandeur + Direction + Logistique) -->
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

                      <!-- Bouton Discussion Trésorerie (Demandeur + Direction + Trésorerie) -->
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
                  <!-- RECETTES À GAUCHE -->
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

                  <!-- DÉPENSES PRÉVUES & RÉELLES À DROITE -->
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

              <!-- TOTAUX EN BAS -->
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

          <!-- PANNEAU DE CONTRÔLE DE L'ESPACE & DU VISUEL -->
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
              Aucun stand enregistré en base (les éléments par défaut s'affichent sur le site).
            </div>
          </div>
        </div>

        <!-- Bloc 4 : Sponsors officiels affichés sur le site -->
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
          <div class="flex justify-between items-center flex-wrap gap-4">
            <div>
              <h3 class="text-lg font-black text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-award text-amber-500"></i>
                <span>Sponsors officiels affichés sur le site ({{ sponsors.length }})</span>
              </h3>
              <p class="text-xs text-slate-500 mt-0.5">Ces logos et descriptions apparaissent directement sur la page d'accueil.</p>
            </div>
            <button 
              @click="openCreateSponsor" 
              class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl shadow-xs transition cursor-pointer flex items-center gap-1.5"
            >
              <i class="fa-solid fa-plus"></i>
              <span>Ajouter un sponsor</span>
            </button>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4">
            <div 
              v-for="s in sponsors" 
              :key="s.id" 
              class="bg-slate-50 rounded-2xl border border-slate-200 p-5 flex flex-col justify-between"
            >
              <div class="flex items-start gap-4 mb-4">
                <div class="w-16 h-16 rounded-xl bg-white border border-slate-200 flex items-center justify-center p-2 flex-shrink-0">
                  <img v-if="s.logo_url" :src="s.logo_url" :alt="s.nom" class="max-h-full max-w-full object-contain" />
                  <i v-else class="fa-solid fa-handshake text-xl text-slate-300"></i>
                </div>
                <div class="overflow-hidden">
                  <h4 class="font-bold text-slate-900 text-sm truncate">{{ s.nom }}</h4>
                  <p class="text-xs text-slate-500 line-clamp-2 mt-0.5">{{ s.description || 'Aucune description' }}</p>
                </div>
              </div>

              <div class="flex items-center justify-end gap-2 pt-3 border-t border-slate-200/70">
                <button 
                  @click="openEditSponsor(s)" 
                  class="text-xs font-semibold text-slate-700 hover:text-emerald-700 bg-white border border-slate-200 hover:bg-emerald-50 px-3 py-1.5 rounded-lg transition cursor-pointer flex items-center gap-1"
                >
                  <i class="fa-solid fa-pen text-[10px]"></i>
                  <span>Modifier</span>
                </button>
                <button 
                  @click="deleteSponsor(s.id)" 
                  class="text-xs font-semibold text-rose-600 hover:bg-rose-50 px-3 py-1.5 rounded-lg transition border border-rose-200 bg-white cursor-pointer flex items-center gap-1"
                >
                  <i class="fa-solid fa-trash text-[10px]"></i>
                  <span>Supprimer</span>
                </button>
              </div>
            </div>
          </div>

          <div v-if="sponsors.length === 0" class="text-center py-8 text-slate-400 text-xs italic">
            Aucun sponsor officiel enregistré sur le site pour l'instant.
          </div>
        </div>

      </div>

      <!-- ================= VUE MESSAGES ================= -->
      <div v-if="currentTab === 'messages' && canAccessTab('messages')" class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">
        <div class="lg:col-span-5 bg-white rounded-2xl border border-slate-200 divide-y divide-slate-100 max-h-[620px] overflow-y-auto shadow-xs">
          <div 
            v-for="msg in messages" 
            :key="msg.id"
            @click="selectMsg(msg)"
            :class="[
              selectedMessage?.id === msg.id ? 'bg-emerald-50/70 border-l-4 border-emerald-600' : 'hover:bg-slate-50',
              !msg.read ? 'font-bold bg-white' : 'text-slate-600'
            ]"
            class="p-4 cursor-pointer transition flex items-start justify-between gap-3"
          >
            <div class="overflow-hidden space-y-1">
              <div class="flex items-center gap-2">
                <span v-if="!msg.read" class="w-2 h-2 rounded-full bg-emerald-500 flex-shrink-0"></span>
                <span class="text-sm truncate text-slate-900 font-bold">{{ msg.nom }}</span>
              </div>
              <div class="text-xs text-emerald-700 font-medium truncate">{{ msg.email }}</div>
              <div class="text-xs text-slate-500 truncate">{{ msg.message }}</div>
            </div>
            <span class="text-[10px] text-slate-400 flex-shrink-0">
              {{ new Date(msg.created_at).toLocaleDateString('fr-FR', { day: '2-digit', month: '2-digit' }) }}
            </span>
          </div>
          <div v-if="messages.length === 0" class="p-8 text-center text-slate-400 text-xs">
            Aucun message reçu.
          </div>
        </div>

        <div class="lg:col-span-7 bg-white rounded-2xl border border-slate-200 p-6 shadow-xs min-h-[380px]">
          <template v-if="selectedMessage">
            <div class="flex flex-col sm:flex-row sm:items-start justify-between border-b border-slate-100 pb-4 mb-4 gap-4">
              <div>
                <span class="text-[10px] uppercase font-bold tracking-wider px-2 py-0.5 bg-emerald-100 text-emerald-800 rounded">
                  {{ selectedMessage.sujet || 'Message' }}
                </span>
                <h3 class="text-xl font-black text-slate-900 mt-2">{{ selectedMessage.nom }}</h3>
                <p class="text-sm text-slate-600 mt-1">
                  <a :href="`mailto:${selectedMessage.email}`" class="text-emerald-700 hover:underline font-semibold">
                    {{ selectedMessage.email }}
                  </a>
                </p>
              </div>
              <div class="flex gap-2">
                <button 
                  @click="openFaqModalFromMessage(selectedMessage)"
                  class="text-xs font-bold text-emerald-800 bg-emerald-50 border border-emerald-300 hover:bg-emerald-100 px-3 py-2 rounded-xl transition cursor-pointer flex items-center gap-1.5"
                >
                  <i class="fa-solid fa-circle-question"></i>
                  <span>FAQ</span>
                </button>
                <button 
                  @click="deleteMsg(selectedMessage.id)"
                  class="text-xs font-semibold text-rose-600 hover:bg-rose-50 px-3 py-2 rounded-xl transition border border-rose-200 cursor-pointer"
                >
                  <i class="fa-solid fa-trash"></i>
                </button>
              </div>
            </div>
            <div class="text-sm text-slate-700 whitespace-pre-wrap leading-relaxed bg-slate-50 p-5 rounded-2xl border border-slate-100">
              {{ selectedMessage.message }}
            </div>
            <div class="mt-6 pt-4 border-t border-slate-100 flex justify-end">
              <a 
                :href="`mailto:${selectedMessage.email}?subject=Re: Course Pas d'oubli`"
                class="px-5 py-2.5 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs rounded-xl transition flex items-center gap-2"
              >
                <i class="fa-solid fa-reply"></i>
                <span>Répondre par e-mail</span>
              </a>
            </div>
          </template>
          <div v-else class="h-64 flex flex-col items-center justify-center text-slate-400 text-center">
            <i class="fa-regular fa-envelope-open text-4xl mb-2 text-slate-300"></i>
            <p class="text-xs">Sélectionnez un message dans la colonne de gauche.</p>
          </div>
        </div>
      </div>

      <!-- ================= VUE BÉNÉVOLES ================= -->
      <div v-if="currentTab === 'benevoles' && canAccessTab('benevoles')" class="bg-white rounded-2xl border border-slate-200 divide-y divide-slate-100 shadow-xs overflow-hidden">
        <div 
          v-for="b in volunteers" 
          :key="b.id" 
          class="p-5 flex flex-col lg:flex-row lg:items-center justify-between gap-4 hover:bg-slate-50 transition"
        >
          <div class="space-y-2">
            <div class="flex items-center gap-3 flex-wrap">
              <span class="font-bold text-slate-900 text-base">{{ b.prenom }} {{ b.nom }}</span>
              <span class="text-[10px] uppercase font-bold tracking-wider px-2.5 py-0.5 bg-emerald-50 text-emerald-800 border border-emerald-200 rounded-full">
                {{ availabilityLabels[b.disponibilites] || b.disponibilites }}
              </span>
              <span class="text-xs text-slate-400">
                {{ new Date(b.created_at).toLocaleDateString('fr-FR') }}
              </span>
            </div>

            <div class="flex flex-wrap gap-1.5 pt-0.5">
              <span 
                v-for="pole in b.poles" 
                :key="pole" 
                class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 text-slate-700 border border-slate-200"
              >
                <i class="fa-solid fa-check text-emerald-600 mr-1 text-[10px]"></i>
                {{ poleLabels[pole] || pole }}
              </span>
            </div>

            <div class="flex items-center gap-4 text-xs text-slate-600 pt-1 flex-wrap">
              <a :href="`mailto:${b.email}`" class="text-emerald-700 hover:underline flex items-center gap-1.5 font-medium">
                <i class="fa-regular fa-envelope"></i>{{ b.email }}
              </a>
              <a :href="`tel:${b.telephone}`" class="text-slate-700 hover:underline flex items-center gap-1.5 font-medium">
                <i class="fa-solid fa-phone"></i>{{ b.telephone }}
              </a>
            </div>

            <p v-if="b.remarques" class="text-xs text-slate-600 italic bg-slate-50 border border-slate-100 p-2.5 rounded-xl max-w-2xl mt-1">
              « {{ b.remarques }} »
            </p>
          </div>

          <div class="flex items-center gap-2 self-end lg:self-center">
            <a 
              :href="`mailto:${b.email}?subject=Association Pas d'oubli - Candidature bénévole`"
              class="px-3.5 py-2 bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-xs rounded-xl transition flex items-center gap-1.5"
            >
              <i class="fa-solid fa-reply"></i>
              <span>Contacter</span>
            </a>
            <button 
              @click="deleteVolunteer(b.id)" 
              class="p-2 text-slate-400 hover:text-rose-600 rounded-xl hover:bg-rose-50 transition cursor-pointer"
            >
              <i class="fa-solid fa-trash text-sm"></i>
            </button>
          </div>
        </div>

        <div v-if="volunteers.length === 0" class="p-12 text-center text-slate-400 text-xs">
          Aucune candidature bénévole enregistrée.
        </div>
      </div>

      <!-- ================= VUE CAGNOTTE ================= -->
      <div v-if="currentTab === 'cagnotte' && canAccessTab('cagnotte')" class="bg-white rounded-2xl border border-slate-200 p-6 sm:p-8 shadow-xs max-w-xl">
        <div class="mb-6">
          <h3 class="text-lg font-black text-slate-900 flex items-center gap-2">
            <i class="fa-solid fa-hand-holding-dollar text-emerald-600"></i>
            Actualisation de la cagnotte en direct
          </h3>
          <p class="text-xs text-slate-500 mt-1">
            Les changements modifient directement la jauge affichée aux visiteurs sur le site.
          </p>
        </div>

        <div class="space-y-4">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Montant récolté (€)</label>
            <input 
              v-model.number="fundraisingCurrent" 
              type="number" 
              min="0"
              class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm font-mono font-bold text-slate-900 outline-none focus:border-emerald-600"
            />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Objectif fixé (€)</label>
            <input 
              v-model.number="fundraisingGoal" 
              type="number" 
              min="1"
              class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm font-mono font-bold text-slate-900 outline-none focus:border-emerald-600"
            />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nombre de participants inscrits</label>
            <input 
              v-model.number="fundraisingParticipants" 
              type="number" 
              min="0"
              placeholder="Ex. 142"
              class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm font-mono font-bold text-slate-900 outline-none focus:border-emerald-600"
            />
          </div>

          <button 
            @click="handleSaveFundraising" 
            :disabled="updatingFundraising"
            class="w-full py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-bold rounded-xl text-sm transition cursor-pointer flex items-center justify-center gap-2"
          >
            <i v-if="updatingFundraising" class="fa-solid fa-circle-notch fa-spin"></i>
            <span>Mettre à jour la cagnotte</span>
          </button>
        </div>
      </div>

      <!-- ================= VUE DÉPÔT PHOTOS (PÔLE ANIMATION & DIRECTION) ================= -->
      <div v-if="currentTab === 'photos' && canAccessTab('photos')" class="space-y-6">
        <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
          <div class="flex items-center justify-between flex-wrap gap-3">
            <div>
              <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
                <i class="fa-solid fa-camera text-emerald-600"></i>
                <span>Dépôt des Photos de l'Événement</span>
              </h2>
              <p class="text-xs text-slate-500 mt-0.5">
                Renseignez les numéros de dossards visibles (séparés par une virgule ou un espace) pour permettre aux coureurs de se retrouver.
              </p>
            </div>

            <span
              :class="showPhotoSection ? 'bg-emerald-100 text-emerald-800 border-emerald-300' : 'bg-amber-50 text-amber-800 border-amber-200'"
              class="px-3 py-1.5 rounded-xl text-[11px] font-bold border flex items-center gap-1.5"
            >
              <i :class="showPhotoSection ? 'fa-solid fa-eye' : 'fa-solid fa-eye-slash'"></i>
              <span>{{ showPhotoSection ? 'Galerie visible sur le site' : 'Galerie masquée sur le site' }}</span>
            </span>
          </div>

          <!-- Formulaire d'envoi -->
          <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200 grid grid-cols-1 md:grid-cols-12 gap-4 items-end">
            <div class="md:col-span-3">
              <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Catégorie</label>
              <select v-model="newPhotoCategory" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                <option v-for="cat in photoCategories" :key="cat.id" :value="cat.id">{{ cat.label }}</option>
              </select>
            </div>

            <div class="md:col-span-3">
              <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">N° Dossards (optionnel)</label>
              <input
                v-model="newPhotoBibs"
                type="text"
                placeholder="Ex. 14, 89, 204"
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-mono bg-white outline-none focus:border-emerald-600"
              />
            </div>

            <div class="md:col-span-3">
              <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Légende (optionnel)</label>
              <input
                v-model="newPhotoCaption"
                type="text"
                placeholder="Ex. Arrivée 10 km..."
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs bg-white outline-none focus:border-emerald-600"
              />
            </div>

            <div class="md:col-span-3">
              <label class="w-full py-2.5 px-4 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl transition cursor-pointer flex items-center justify-center gap-2 shadow-xs">
                <i :class="uploadingPhotos ? 'fa-solid fa-circle-notch fa-spin' : 'fa-solid fa-cloud-arrow-up'"></i>
                <span>{{ uploadingPhotos ? 'Envoi...' : 'Choisir des photos' }}</span>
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
          </div>

          <!-- Barre de filtre rapide dans l'admin -->
          <div v-if="eventPhotos.length > 0" class="flex items-center justify-between flex-wrap gap-3 pt-1">
            <span class="text-xs font-bold text-slate-600">
              {{ filteredAdminPhotos.length }} photo(s) affichée(s)
            </span>
            <div class="relative w-full sm:w-64">
              <i class="fa-solid fa-magnifying-glass text-slate-400 text-xs absolute left-3 top-1/2 -translate-y-1/2"></i>
              <input
                v-model="adminPhotoBibFilter"
                type="text"
                placeholder="Filtrer par dossard ou légende..."
                class="w-full pl-8 pr-3 py-1.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
              />
            </div>
          </div>

          <!-- Grille des photos déposées -->
          <div v-if="filteredAdminPhotos.length > 0" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-4 pt-1">
            <div
              v-for="photo in filteredAdminPhotos"
              :key="photo.id"
              class="group relative rounded-2xl overflow-hidden border border-slate-200 bg-slate-100 aspect-square shadow-2xs"
            >
              <img :src="photo.image_url" :alt="photo.caption || 'Photo'" class="w-full h-full object-cover" />

              <!-- Badges dossards en haut à gauche -->
              <div v-if="photo.bib_numbers && photo.bib_numbers.length > 0" class="absolute top-2 left-2 flex flex-wrap gap-1 max-w-[65%]">
                <span
                  v-for="bib in photo.bib_numbers.slice(0, 3)"
                  :key="bib"
                  class="px-1.5 py-0.5 rounded bg-black/75 text-white font-mono font-bold text-[9px]"
                >
                  #{{ bib }}
                </span>
                <span v-if="photo.bib_numbers.length > 3" class="px-1.5 py-0.5 rounded bg-black/75 text-white font-mono text-[9px]">
                  +{{ photo.bib_numbers.length - 3 }}
                </span>
              </div>

              <div class="absolute inset-x-0 bottom-0 bg-gradient-to-t from-black/85 via-black/45 to-transparent p-2.5 text-white">
                <span class="text-[9px] uppercase font-extrabold px-1.5 py-0.5 rounded bg-emerald-600">
                  {{ photoCategories.find(c => c.id === photo.category)?.label || photo.category }}
                </span>
                <p v-if="photo.caption" class="text-[11px] font-medium truncate mt-1">{{ photo.caption }}</p>
              </div>

              <!-- Boutons Modifier dossards & Supprimer -->
              <div class="absolute top-2 right-2 flex items-center gap-1">
                <button
                  @click="openEditPhoto(photo)"
                  class="w-7 h-7 rounded-lg bg-white/95 hover:bg-emerald-600 text-slate-800 hover:text-white flex items-center justify-center transition cursor-pointer shadow-sm"
                  title="Identifier les dossards / modifier"
                >
                  <i class="fa-solid fa-tag text-[11px]"></i>
                </button>
                <button
                  @click="deleteEventPhoto(photo)"
                  class="w-7 h-7 rounded-lg bg-rose-600 hover:bg-rose-700 text-white flex items-center justify-center transition cursor-pointer shadow-sm"
                  title="Supprimer cette photo"
                >
                  <i class="fa-solid fa-trash text-[11px]"></i>
                </button>
              </div>
            </div>
          </div>

          <div v-else class="text-center py-10 text-slate-400 text-xs italic border border-dashed border-slate-200 rounded-2xl">
            Aucune photo trouvée.
          </div>
        </div>

        <!-- MODALE D'IDENTIFICATION DES DOSSARDS SUR UNE PHOTO -->
        <div v-if="editingPhoto" @click.self="editingPhoto = null" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
          <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl relative space-y-4">
            <button @click="editingPhoto = null" class="absolute top-4 right-4 text-slate-400 hover:text-slate-600 cursor-pointer">
              <i class="fa-solid fa-xmark text-lg"></i>
            </button>

            <h3 class="text-lg font-black text-slate-900">Identifier les dossards</h3>

            <div class="w-full h-48 rounded-2xl overflow-hidden bg-slate-100 border border-slate-200">
              <img :src="editingPhoto.image_url" alt="Aperçu" class="w-full h-full object-contain" />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Numéros de dossards présents</label>
              <input
                v-model="editPhotoForm.bibsText"
                type="text"
                placeholder="Ex. 12, 45, 108, 312"
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-mono outline-none focus:border-emerald-600"
              />
              <p class="text-[10px] text-slate-400 mt-1">Séparez chaque numéro par une virgule ou un espace.</p>
            </div>

            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Catégorie</label>
                <select v-model="editPhotoForm.category" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
                  <option v-for="cat in photoCategories" :key="cat.id" :value="cat.id">{{ cat.label }}</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Légende</label>
                <input
                  v-model="editPhotoForm.caption"
                  type="text"
                  placeholder="Optionnel"
                  class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
                />
              </div>
            </div>

            <button
              @click="saveEditedPhoto"
              class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-xs transition cursor-pointer"
            >
              Enregistrer les dossards
            </button>
          </div>
        </div>
      </div>
      <!-- ================= VUE FACTURES & ATTESTATIONS (SPONSORS, TRÉSORERIE & PRÉSIDENCE) ================= -->
<div v-if="currentTab === 'factures_docs' && canAccessTab('factures_docs')" class="space-y-6">
  <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-5">
    <div class="flex items-center justify-between flex-wrap gap-3">
      <div>
        <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
          <i class="fa-solid fa-file-signature text-emerald-600"></i>
          <span>Génération de Factures & Attestations PDF</span>
        </h2>
        <p class="text-xs text-slate-500 mt-0.5">
          Préparez le document, vérifiez l'aperçu, puis soumettez-le au Président / Vice-Présidente pour signature et téléchargement PDF.
        </p>
      </div>

      <div class="text-[11px] bg-slate-50 border border-slate-200 px-3 py-2 rounded-xl text-slate-600">
        <strong>{{ ASSO_LEGAL_INFO.name }}</strong> • RNA {{ ASSO_LEGAL_INFO.rna }} • SIRET {{ ASSO_LEGAL_INFO.siret }} • APE {{ ASSO_LEGAL_INFO.ape }}
      </div>
    </div>

    <!-- Sélecteur des 3 sections -->
    <div class="grid grid-cols-1 md:grid-cols-3 gap-3">
      <button
        v-for="sec in docSectionConfigs"
        :key="sec.id"
        type="button"
        @click="activeDocSection = sec.id"
        :class="activeDocSection === sec.id
          ? 'bg-emerald-700 text-white border-emerald-700 font-extrabold shadow-xs'
          : 'bg-slate-50 text-slate-700 border-slate-200 hover:bg-slate-100 font-bold'"
        class="p-3.5 rounded-xl border text-xs text-left transition cursor-pointer"
      >
        {{ sec.title }}
      </button>
    </div>

    <!-- SECTION 1 : FACTURE SPONSORING FINANCIER -->
    <div v-if="activeDocSection === 'facture_sponsoring'" class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
      <h3 class="text-sm font-black text-slate-900">1. Facture — Sponsoring Financier</h3>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Numéro de facture (Nom du PDF) *</label>
          <input v-model="financialForms.facture_sponsoring.doc_number" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Date d'émission *</label>
          <input v-model="financialForms.facture_sponsoring.issue_date" type="date" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Montant net (€) *</label>
          <input v-model.number="financialForms.facture_sponsoring.amount" type="number" step="0.01" min="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Entreprise partenaire *</label>
          <input v-model="financialForms.facture_sponsoring.partner_name" type="text" placeholder="Raison sociale" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">À l'attention de</label>
          <input v-model="financialForms.facture_sponsoring.contact_name" type="text" placeholder="Prénom Nom" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Fonction</label>
          <input v-model="financialForms.facture_sponsoring.contact_role" type="text" placeholder="Ex. Gérant, Directeur..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Adresse complète de l'entreprise</label>
          <input v-model="financialForms.facture_sponsoring.partner_address" type="text" placeholder="Rue, Code postal, Ville" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">N° SIRET / TVA partenaire</label>
          <input v-model="financialForms.facture_sponsoring.partner_siret" type="text" placeholder="14 chiffres" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono bg-white" />
        </div>
      </div>
      <!-- Choix des contreparties -->
      <div class="space-y-2.5">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Contreparties accordées au partenaire *</label>
          <select
            v-model="financialForms.facture_materiel.counterpart_pack"
            @change="onSelectCounterpartPack('facture_materiel')"
            class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600"
          >
            <option v-for="opt in counterpartOptions" :key="opt.id" :value="opt.id">
              {{ opt.label }}
            </option>
          </select>
        </div>

        <div v-if="financialForms.facture_materiel.counterpart_pack === 'autre'">
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Précisez les contreparties personnalisées *</label>
          <textarea
            v-model="financialForms.facture_materiel.custom_counterpart"
            rows="3"
            placeholder="Ex. Présence du logo sur les t-shirts bénévoles, stand dédié sur le village..."
            class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white outline-none focus:border-emerald-600"
          ></textarea>
        </div>

        <div
          v-else
          class="p-3 rounded-xl bg-white border border-slate-200 text-[11px] text-slate-600 whitespace-pre-line leading-relaxed"
        >
          {{ counterpartOptions.find(o => o.id === financialForms.facture_materiel.counterpart_pack)?.details }}
        </div>
      </div>
      <div class="flex justify-end gap-2.5 pt-2">
        <button type="button" @click="openPreviewBeforeSubmit('facture_sponsoring')" class="px-4 py-2.5 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-800 font-bold text-xs cursor-pointer">
          <i class="fa-regular fa-eye mr-1.5"></i>Visuel avant validation
        </button>
        <button type="button" @click="submitFinancialDocumentForValidation('facture_sponsoring')" :disabled="savingFinancialDoc" class="px-5 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs cursor-pointer">
          {{ isDirection ? 'Valider et signer directement' : 'Envoyer à la Présidence pour signature' }}
        </button>
      </div>
    </div>

    <!-- SECTION 2 : ATTESTATION DE DON -->
    <div v-if="activeDocSection === 'attestation_don'" class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
      <h3 class="text-sm font-black text-slate-900">2. Attestation de Don / Reçu de Versement (Hors réduction d'impôt)</h3>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Référence (Nom du PDF) *</label>
          <input v-model="financialForms.attestation_don.doc_number" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Date du versement *</label>
          <input v-model="financialForms.attestation_don.issue_date" type="date" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Nature du donateur</label>
          <select v-model="financialForms.attestation_don.partner_type" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-bold bg-white">
            <option value="Entreprise">Entreprise</option>
            <option value="Particulier">Particulier</option>
          </select>
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Nom / Raison sociale *</label>
          <input v-model="financialForms.attestation_don.partner_name" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Adresse complète</label>
          <input v-model="financialForms.attestation_don.partner_address" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Téléphone / E-mail</label>
          <input v-model="financialForms.attestation_don.partner_contact_info" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Montant versé (€) *</label>
          <input v-model.number="financialForms.attestation_don.amount" type="number" step="0.01" min="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Montant en toutes lettres</label>
          <input v-model="financialForms.attestation_don.amount_words" type="text" placeholder="Ex. Deux cents euros" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Mode de règlement</label>
          <input v-model="financialForms.attestation_don.payment_mode" type="text" placeholder="Virement / Chèque n°... / Espèces" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
      </div>

      <div class="flex justify-end gap-2.5 pt-2">
        <button type="button" @click="openPreviewBeforeSubmit('attestation_don')" class="px-4 py-2.5 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-800 font-bold text-xs cursor-pointer">
          <i class="fa-regular fa-eye mr-1.5"></i>Visuel avant validation
        </button>
        <button type="button" @click="submitFinancialDocumentForValidation('attestation_don')" :disabled="savingFinancialDoc" class="px-5 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs cursor-pointer">
          {{ isDirection ? 'Valider et signer directement' : 'Envoyer à la Présidence pour signature' }}
        </button>
      </div>
    </div>

    <!-- SECTION 3 : FACTURE DOTATION / PARTENARIAT MATÉRIEL -->
    <div v-if="activeDocSection === 'facture_materiel'" class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
      <h3 class="text-sm font-black text-slate-900">3. Facture de Partenariat Matériel / Dotation (Échange Marchandise)</h3>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Numéro de facture (Nom du PDF) *</label>
          <input v-model="financialForms.facture_materiel.doc_number" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Date d'émission *</label>
          <input v-model="financialForms.facture_materiel.issue_date" type="date" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Valorisation (€) *</label>
          <input v-model.number="financialForms.facture_materiel.amount" type="number" step="0.01" min="0" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono font-bold bg-white" />
        </div>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Entreprise partenaire *</label>
          <input v-model="financialForms.facture_materiel.partner_name" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">À l'attention de</label>
          <input v-model="financialForms.facture_materiel.contact_name" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Fonction</label>
          <input v-model="financialForms.facture_materiel.contact_role" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
      </div>
      <!-- Choix des contreparties -->
      <div class="space-y-2.5">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Contreparties accordées au partenaire *</label>
          <select
            v-model="financialForms.facture_sponsoring.counterpart_pack"
            @change="onSelectCounterpartPack('facture_sponsoring')"
            class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600"
          >
            <option v-for="opt in counterpartOptions" :key="opt.id" :value="opt.id">
              {{ opt.label }}
            </option>
          </select>
        </div>

        <!-- Champ libre si "Autre" est sélectionné -->
        <div v-if="financialForms.facture_sponsoring.counterpart_pack === 'autre'">
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Précisez les contreparties personnalisées *</label>
          <textarea
            v-model="financialForms.facture_sponsoring.custom_counterpart"
            rows="3"
            placeholder="Ex. Présence du logo sur les t-shirts bénévoles, stand dédié sur le village..."
            class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white outline-none focus:border-emerald-600"
          ></textarea>
        </div>

        <!-- Aperçu du contenu du pack sélectionné -->
        <div
          v-else
          class="p-3 rounded-xl bg-white border border-slate-200 text-[11px] text-slate-600 whitespace-pre-line leading-relaxed"
        >
          {{ counterpartOptions.find(o => o.id === financialForms.facture_sponsoring.counterpart_pack)?.details }}
        </div>
      </div>
      <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Adresse</label>
          <input v-model="financialForms.facture_materiel.partner_address" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white" />
        </div>
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">N° SIRET partenaire</label>
          <input v-model="financialForms.facture_materiel.partner_siret" type="text" class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs font-mono bg-white" />
        </div>
      </div>

      <div>
        <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Détail du matériel remis (dotation) *</label>
        <textarea v-model="financialForms.facture_materiel.material_details" rows="2" placeholder="Ex. 40 t-shirts personnalisés, packs d'eau, ravitaillements, lots podium..." class="w-full px-3 py-2 rounded-xl border border-slate-300 text-xs bg-white"></textarea>
      </div>

      <div class="flex justify-end gap-2.5 pt-2">
        <button type="button" @click="openPreviewBeforeSubmit('facture_materiel')" class="px-4 py-2.5 rounded-xl border border-slate-300 bg-white hover:bg-slate-100 text-slate-800 font-bold text-xs cursor-pointer">
          <i class="fa-regular fa-eye mr-1.5"></i>Visuel avant validation
        </button>
        <button type="button" @click="submitFinancialDocumentForValidation('facture_materiel')" :disabled="savingFinancialDoc" class="px-5 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs cursor-pointer">
          {{ isDirection ? 'Valider et signer directement' : 'Envoyer à la Présidence pour signature' }}
        </button>
      </div>
    </div>

    <!-- HISTORIQUE & CIRCUIT DE VALIDATION / TÉLÉCHARGEMENT PDF -->
    <div class="space-y-3 pt-2">
      <h3 class="text-sm font-black text-slate-900">Suivi des documents, validation Présidence & téléchargement PDF</h3>

      <div class="overflow-x-auto border border-slate-200 rounded-2xl">
        <table class="w-full text-left border-collapse text-xs">
          <thead>
            <tr class="bg-slate-50 border-b border-slate-200 text-slate-500 uppercase text-[10px] font-extrabold">
              <th class="p-3">Numéro / Fichier</th>
              <th class="p-3">Type</th>
              <th class="p-3">Partenaire / Donateur</th>
              <th class="p-3">Montant / Valorisation</th>
              <th class="p-3">Statut Signature</th>
              <th class="p-3 text-right">Actions</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-100">
            <tr v-for="doc in financialDocuments" :key="doc.id" class="hover:bg-slate-50/70">
              <td class="p-3 font-mono font-black text-slate-900">{{ doc.doc_number }}.pdf</td>
              <td class="p-3">
                <span :class="[docSectionConfigs.find(c => c.id === doc.doc_type)?.badge, 'px-2 py-0.5 rounded text-[10px] font-bold border']">
                  {{ docSectionConfigs.find(c => c.id === doc.doc_type)?.title }}
                </span>
              </td>
              <td class="p-3 font-bold text-slate-800">{{ doc.partner_name }}</td>
              <td class="p-3 font-mono font-bold text-emerald-800">{{ Number(doc.amount || 0).toFixed(2) }} €</td>
              <td class="p-3">
                <span v-if="doc.status === 'valide'" class="px-2.5 py-1 rounded-md bg-emerald-100 text-emerald-900 border border-emerald-300 text-[10px] font-black inline-flex items-center gap-1">
                  <i class="fa-solid fa-signature"></i>
                  <span>Signé ({{ doc.validated_by }})</span>
                </span>
                <span v-else class="px-2.5 py-1 rounded-md bg-amber-100 text-amber-900 border border-amber-300 text-[10px] font-bold inline-flex items-center gap-1">
                  <i class="fa-regular fa-clock"></i>
                  <span>En attente Président / Vice-Présidente</span>
                </span>
              </td>
              <td class="p-3 text-right whitespace-nowrap space-x-1.5">
                <button
                  type="button"
                  @click="previewFinancialDoc = doc"
                  class="px-2.5 py-1.5 rounded-lg border border-slate-300 bg-white hover:bg-slate-100 text-slate-700 font-bold text-[11px] cursor-pointer"
                  title="Aperçu"
                >
                  <i class="fa-regular fa-eye"></i>
                </button>

                <button
                  v-if="isDirection && doc.status !== 'valide'"
                  type="button"
                  @click="validateAndSignFinancialDoc(doc)"
                  class="px-3 py-1.5 rounded-lg bg-amber-600 hover:bg-amber-700 text-white font-bold text-[11px] cursor-pointer"
                >
                  <i class="fa-solid fa-pen-nib mr-1"></i>Valider & Signer
                </button>

                <button
                  v-if="doc.status === 'valide'"
                  type="button"
                  @click="downloadSignedPdf(doc)"
                  class="px-3 py-1.5 rounded-lg bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-[11px] cursor-pointer"
                >
                  <i class="fa-solid fa-file-pdf mr-1"></i>Télécharger PDF
                </button>

                <button
                  type="button"
                  @click="deleteFinancialDoc(doc.id)"
                  class="p-1.5 text-slate-400 hover:text-rose-600 cursor-pointer"
                  title="Supprimer"
                >
                  <i class="fa-solid fa-trash text-xs"></i>
                </button>
              </td>
            </tr>

            <tr v-if="financialDocuments.length === 0">
              <td colspan="6" class="p-8 text-center text-xs italic text-slate-400">
                Aucun document généré pour le moment.
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>
</div>
      <!-- ================= VUE DOCUMENTS OFFICIELS ================= -->
<div v-if="currentTab === 'documents' && canAccessTab('documents')" class="space-y-6">
  <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-xs space-y-6">
    <div>
      <h2 class="text-xl font-black text-slate-900 flex items-center gap-2">
        <i class="fa-solid fa-file-lines text-emerald-600"></i>
        <span>Documents & Règlements du Site</span>
      </h2>
      <p class="text-xs text-slate-500 mt-0.5">
        Ajoutez ou supprimez le règlement, la charte droit à l'image ou tout autre document affiché en bas de page.
      </p>
    </div>

    <!-- Formulaire d'ajout -->
    <div class="p-5 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
      <div class="grid grid-cols-1 md:grid-cols-3 gap-4">
        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Titre *</label>
          <input
            v-model="docForm.title"
            type="text"
            placeholder="Ex. Règlement de la course 2027"
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white outline-none focus:border-emerald-600"
          />
        </div>

        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Type de document</label>
          <select v-model="docForm.category" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white">
            <option v-for="c in docCategories" :key="c.id" :value="c.id">{{ c.label }}</option>
          </select>
        </div>

        <div>
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Lien externe (optionnel)</label>
          <input
            v-model="docForm.external_url"
            type="text"
            placeholder="https://..."
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs bg-white outline-none focus:border-emerald-600"
          />
        </div>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-12 gap-4 items-center">
        <div class="md:col-span-7">
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Description courte (optionnel)</label>
          <input
            v-model="docForm.description"
            type="text"
            placeholder="Ex. Modalités d'inscription, certificat / PPS, autorisation photos..."
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs bg-white outline-none focus:border-emerald-600"
          />
        </div>

        <div class="md:col-span-3">
          <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Fichier PDF / Image</label>
          <label class="w-full py-2.5 px-3 bg-white hover:bg-emerald-50 text-emerald-800 border border-slate-300 font-bold text-xs rounded-xl transition cursor-pointer flex items-center justify-center gap-2">
            <i :class="uploadingDocFile ? 'fa-solid fa-circle-notch fa-spin' : 'fa-solid fa-paperclip'"></i>
            <span class="truncate">{{ uploadingDocFile ? 'Envoi...' : (docForm.file_url ? 'Fichier joint ✓' : 'Joindre un fichier') }}</span>
            <input type="file" accept=".pdf,.png,.jpg,.jpeg,.webp" :disabled="uploadingDocFile" @change="handleDocFileUpload" class="hidden" />
          </label>
        </div>

        <div class="md:col-span-2 md:self-end">
          <button
            type="button"
            @click="addEventDocument"
            :disabled="savingDocument"
            class="w-full py-2.5 px-4 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl transition cursor-pointer shadow-xs"
          >
            {{ savingDocument ? '...' : 'Ajouter' }}
          </button>
        </div>
      </div>
    </div>

    <!-- Liste des documents existants avec suppression -->
    <div v-if="eventDocuments.length > 0" class="divide-y divide-slate-100 border border-slate-200 rounded-2xl overflow-hidden">
      <div
        v-for="doc in eventDocuments"
        :key="doc.id"
        class="p-4 bg-white hover:bg-slate-50 flex items-center justify-between gap-4 transition"
      >
        <div>
          <div class="flex items-center gap-2 flex-wrap">
            <span class="px-2 py-0.5 rounded bg-emerald-100 text-emerald-800 text-[10px] font-extrabold uppercase">
              {{ docCategories.find(c => c.id === doc.category)?.label || doc.category }}
            </span>
            <h4 class="font-bold text-slate-900 text-sm">{{ doc.title }}</h4>
          </div>
          <p v-if="doc.description" class="text-xs text-slate-500 mt-0.5">{{ doc.description }}</p>
          <a
            v-if="doc.file_url || doc.external_url"
            :href="doc.file_url || doc.external_url"
            target="_blank"
            rel="noopener noreferrer"
            class="text-[11px] font-semibold text-emerald-700 hover:underline inline-block mt-1"
          >
            Voir le lien / fichier
          </a>
        </div>

        <button
          type="button"
          @click="deleteEventDocument(doc)"
          class="p-2 text-slate-400 hover:text-rose-600 rounded-lg hover:bg-rose-50 transition cursor-pointer flex-shrink-0"
          title="Supprimer ce document"
        >
          <i class="fa-solid fa-trash text-xs"></i>
        </button>
      </div>
    </div>

    <div v-else class="text-center py-8 text-slate-400 text-xs italic border border-dashed border-slate-200 rounded-2xl">
      Aucun document publié pour le moment.
    </div>
  </div>
</div>
      <!-- ================= VUE FAQ ================= -->
      <div v-if="currentTab === 'faq' && canAccessTab('faq')" class="space-y-4">
        <div class="flex justify-between items-center">
          <p class="text-xs text-slate-500">Gérez les questions fréquentes affichées sur la page d'accueil.</p>
          <button 
            @click="openManualFaqModal" 
            class="px-4 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs rounded-xl shadow-xs transition cursor-pointer flex items-center gap-1.5"
          >
            <i class="fa-solid fa-plus"></i>
            <span>Nouvelle question</span>
          </button>
        </div>

        <div class="bg-white rounded-2xl border border-slate-200 divide-y divide-slate-100 shadow-xs">
          <div v-for="item in faqs" :key="item.id" class="p-5 flex items-start justify-between gap-4">
            <div class="space-y-1.5">
              <h4 class="font-bold text-slate-900 text-sm flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-emerald-500"></span>
                {{ item.question }}
              </h4>
              <p class="text-xs text-slate-600 leading-relaxed pl-4">{{ item.reponse }}</p>
            </div>
            <button @click="deleteFaq(item.id)" class="text-slate-400 hover:text-rose-600 p-2 text-sm transition cursor-pointer">
              <i class="fa-solid fa-trash"></i>
            </button>
          </div>
          <div v-if="faqs.length === 0" class="p-8 text-center text-slate-400 text-xs">
            La FAQ est vide.
          </div>
        </div>
      </div>

    </div>
  </div>
<!-- MODALE APERÇU VISUEL DOCUMENT FINANCIER -->
<div v-if="previewFinancialDoc" @click.self="previewFinancialDoc = null" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-3xl w-full shadow-2xl relative flex flex-col max-h-[92vh] overflow-hidden">
      
      <!-- Barre supérieure de la fenêtre d'aperçu -->
      <div class="px-6 py-4 bg-slate-900 text-white flex items-center justify-between gap-3">
        <div class="flex items-center gap-2.5">
          <i class="fa-regular fa-file-pdf text-emerald-400"></i>
          <span class="font-mono font-black text-xs">{{ previewFinancialDoc.doc_number }}.pdf</span>
          <span
            v-if="previewFinancialDoc.status === 'valide'"
            class="px-2 py-0.5 rounded bg-emerald-600 text-white text-[10px] font-bold"
          >
            Signé
          </span>
          <span
            v-else
            class="px-2 py-0.5 rounded bg-amber-500/20 text-amber-300 border border-amber-400/40 text-[10px] font-bold"
          >
            Aperçu avant validation
          </span>
        </div>
        <button @click="previewFinancialDoc = null" class="text-slate-300 hover:text-white cursor-pointer">
          <i class="fa-solid fa-xmark text-lg"></i>
        </button>
      </div>

      <!-- Corps du document (feuille A4 défilante) -->
      <div class="p-6 sm:p-8 overflow-y-auto space-y-6 flex-1 text-xs text-slate-800">
        <!-- En-tête Association -->
        <div class="border-b-2 border-emerald-700 pb-4 flex flex-col sm:flex-row sm:justify-between gap-4">
          <div class="space-y-0.5">
            <div class="font-black text-base text-[#07291b]">{{ ASSO_LEGAL_INFO.name }}</div>
            <div class="text-slate-600">Association régie par la loi du 1er juillet 1901</div>
            <div class="text-slate-600">Siège social : {{ ASSO_LEGAL_INFO.address }}</div>
            <div class="text-slate-700 font-mono text-[11px] pt-1">
              RNA : {{ ASSO_LEGAL_INFO.rna }} • SIREN : {{ ASSO_LEGAL_INFO.siren }} • SIRET : {{ ASSO_LEGAL_INFO.siret }} • APE : {{ ASSO_LEGAL_INFO.ape }}
            </div>
            <div class="text-slate-500 text-[11px]">{{ ASSO_LEGAL_INFO.email }} • {{ ASSO_LEGAL_INFO.website }}</div>
          </div>

          <div class="sm:text-right space-y-1 flex-shrink-0">
            <div class="text-sm font-black uppercase text-emerald-800">
              {{ previewFinancialDoc.doc_type === 'facture_sponsoring'
                ? 'FACTURE'
                : previewFinancialDoc.doc_type === 'attestation_don'
                  ? 'ATTESTATION DE DON'
                  : 'FACTURE DOTATION' }}
            </div>
            <div class="font-mono font-black text-slate-900">N° {{ previewFinancialDoc.doc_number }}</div>
            <div class="text-slate-500">Émise le : {{ new Date(`${previewFinancialDoc.issue_date}T00:00:00`).toLocaleDateString('fr-FR') }}</div>
            <div class="text-slate-500">Événement : {{ ASSO_LEGAL_INFO.eventLabel }}</div>
          </div>
        </div>

        <!-- Encadré Destinataire / Donateur -->
        <div class="p-4 rounded-2xl bg-slate-50 border border-slate-200 space-y-1">
          <div class="font-black uppercase text-[10px] text-slate-500">
            {{ previewFinancialDoc.doc_type === 'attestation_don' ? 'Identité du donateur' : 'Destinataire / Partenaire' }}
          </div>
          <div class="text-sm font-black text-slate-900">
            {{ previewFinancialDoc.partner_name }}
            <span v-if="previewFinancialDoc.doc_type === 'attestation_don' && previewFinancialDoc.partner_type" class="text-xs font-normal text-slate-500">
              ({{ previewFinancialDoc.partner_type }})
            </span>
          </div>
          <div v-if="previewFinancialDoc.contact_name" class="text-slate-700">
            À l'attention de : <strong>{{ previewFinancialDoc.contact_name }}</strong>
            <span v-if="previewFinancialDoc.contact_role"> — {{ previewFinancialDoc.contact_role }}</span>
          </div>
          <div v-if="previewFinancialDoc.partner_address" class="text-slate-600">{{ previewFinancialDoc.partner_address }}</div>
          <div v-if="previewFinancialDoc.partner_siret" class="font-mono text-slate-600">SIRET / TVA : {{ previewFinancialDoc.partner_siret }}</div>
          <div v-if="previewFinancialDoc.partner_contact_info" class="text-slate-600">{{ previewFinancialDoc.partner_contact_info }}</div>
        </div>

        <!-- Détail financier selon le modèle -->
        <div class="rounded-2xl border border-slate-200 overflow-hidden">
          <div class="bg-emerald-800 text-white px-4 py-2.5 font-bold flex justify-between">
            <span>Désignation</span>
            <span>Montant</span>
          </div>

          <div class="p-4 space-y-3 bg-white">
            <div class="flex items-start justify-between gap-4">
              <div class="space-y-1">
                <div class="font-black text-slate-900">
                  {{ previewFinancialDoc.doc_type === 'facture_sponsoring'
                    ? 'Prestation de partenariat publicitaire (Sponsoring)'
                    : previewFinancialDoc.doc_type === 'attestation_don'
                      ? 'Don manuel désintéressé (Hors réduction d’impôt)'
                      : 'Prestation de visibilité & communication (Échange marchandise)' }}
                </div>
                <p class="text-slate-600 leading-relaxed">
                  {{ previewFinancialDoc.doc_type === 'facture_sponsoring'
                    ? 'Présence du logo sur pasdoubli.fr, supports officiels et village solidaire le dimanche 23 mai 2027 à Athée-sur-Cher (au profit de France Alzheimer 37).'
                    : previewFinancialDoc.doc_type === 'attestation_don'
                      ? `Versement effectué le ${new Date(`${previewFinancialDoc.issue_date}T00:00:00`).toLocaleDateString('fr-FR')} par ${previewFinancialDoc.payment_mode || 'Virement bancaire'} au profit de l'événement « Pas d'Oubli ».`
                      : `Compensation par fourniture en nature : ${previewFinancialDoc.material_details || 'Dotation matériel'}.` }}
                </p>
              </div>
              <div class="font-mono font-black text-sm text-emerald-800 whitespace-nowrap">
                {{ Number(previewFinancialDoc.amount || 0).toFixed(2) }} €
              </div>
            </div>

            <div v-if="previewFinancialDoc.doc_type === 'facture_materiel'" class="flex items-center justify-between pt-2 border-t border-slate-100 text-slate-600">
              <span>Compensation par dotation matériel en nature</span>
              <span class="font-mono font-bold">- {{ Number(previewFinancialDoc.amount || 0).toFixed(2) }} €</span>
            </div>

            <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 flex items-center justify-between font-black text-emerald-950">
              <span>
                {{ previewFinancialDoc.doc_type === 'facture_materiel'
                  ? 'SOLDE FINANCIER À RÉGLER PAR LE PARTENAIRE'
                  : previewFinancialDoc.doc_type === 'attestation_don'
                    ? 'TOTAL DU VERSEMENT REÇU'
                    : 'TOTAL NET À PAYER' }}
              </span>
              <span class="font-mono text-sm">
                {{ previewFinancialDoc.doc_type === 'facture_materiel' ? '0,00 €' : `${Number(previewFinancialDoc.amount || 0).toFixed(2)} €` }}
              </span>
            </div>
            <p
  v-if="previewFinancialDoc.doc_type !== 'attestation_don' && getResolvedCounterpartsText(previewFinancialDoc)"
  class="text-slate-600 whitespace-pre-line leading-relaxed pt-1"
>
  {{ getResolvedCounterpartsText(previewFinancialDoc) }}
</p>
            <p v-if="previewFinancialDoc.amount_words" class="text-[11px] text-slate-600">
              Somme en toutes lettres : <strong>{{ previewFinancialDoc.amount_words }}</strong>
            </p>
          </div>
        </div>

        <!-- Mentions légales + Bloc Signature -->
        <div class="grid grid-cols-1 sm:grid-cols-12 gap-4 items-end pt-2">
          <div class="sm:col-span-7 text-[11px] text-slate-500 space-y-1 leading-relaxed">
            <p><strong>TVA non applicable :</strong> Association régie par la loi du 1er juillet 1901, non assujettie à la TVA (art. 293 B du CGI).</p>
            <p v-if="previewFinancialDoc.doc_type === 'attestation_don'">
              Ce reçu ne constitue pas un reçu fiscal Cerfa n° 11580 et n'ouvre pas droit aux réductions d'impôt (art. 200 et 238 bis du CGI).
            </p>
            <p v-else-if="previewFinancialDoc.doc_type === 'facture_sponsoring'">
              Dépense déductible au titre des frais de parrainage / publicité (art. 39-1-7° du CGI).
            </p>
          </div>

          <div class="sm:col-span-5 p-4 rounded-2xl border border-slate-200 bg-slate-50 text-center space-y-1.5">
            <div class="font-bold text-slate-800">Pour l'Association Pas d'Oubli</div>
            <div class="text-[11px] text-slate-600">{{ previewFinancialDoc.validated_by || 'Thomas Rodrigues — Président' }}</div>
            <img
              v-if="previewFinancialDoc.status === 'valide'"
              src="/signature-presidence.png"
              alt="Signature Présidence"
              class="h-14 mx-auto object-contain"
            />
            <div v-else class="py-2.5 px-2 text-[10px] italic text-amber-800 bg-amber-50 rounded-xl border border-amber-200">
              Signature apposée après validation par le Président ou la Vice-Présidente
            </div>
          </div>
        </div>
      </div>

      <!-- Pied de modale d'aperçu (à l'intérieur de la boîte blanche) -->
      <div class="px-6 py-4 bg-slate-50 border-t border-slate-200 flex items-center justify-end gap-2.5 flex-wrap">
        <button
          type="button"
          @click="previewFinancialDoc = null"
          class="px-4 py-2 rounded-xl border border-slate-300 bg-white text-slate-700 font-bold text-xs hover:bg-slate-100 cursor-pointer"
        >
          Fermer
        </button>

        <button
          v-if="previewFinancialDoc.status === 'aperçu'"
          type="button"
          @click="submitFinancialDocumentForValidation(previewFinancialDoc.doc_type)"
          :disabled="savingFinancialDoc"
          class="px-5 py-2 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs cursor-pointer"
        >
          {{ isDirection ? 'Valider et signer maintenant' : 'Confirmer et envoyer à la Présidence' }}
        </button>

        <button
          v-else-if="isDirection && previewFinancialDoc.status !== 'valide'"
          type="button"
          @click="validateAndSignFinancialDoc(previewFinancialDoc)"
          class="px-5 py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white font-bold text-xs cursor-pointer"
        >
          <i class="fa-solid fa-pen-nib mr-1"></i>Valider & Apposer ma signature
        </button>

        <button
          v-else-if="previewFinancialDoc.status === 'valide'"
          type="button"
          @click="downloadSignedPdf(previewFinancialDoc)"
          class="px-5 py-2 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs cursor-pointer"
        >
          <i class="fa-solid fa-file-pdf mr-1"></i>Télécharger {{ previewFinancialDoc.doc_number }}.pdf
        </button>
      </div>
    </div>
  </div>
  <!-- MODALE SUIVI DISCUSSION BESOIN MATÉRIEL -->
  <div v-if="showMaterialDiscussionModal" @click.self="showMaterialDiscussionModal = false" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl relative flex flex-col max-h-[88vh]">
      <button @click="showMaterialDiscussionModal = false" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 cursor-pointer">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>

      <div class="border-b border-slate-100 pb-3 mb-4 pr-8">
        <div class="flex items-center gap-2 flex-wrap">
          <span class="text-[10px] font-black uppercase px-2 py-0.5 rounded bg-emerald-100 text-emerald-800">
            Suivi {{ activeDiscussionChannel === 'logistique' ? 'Logistique' : 'Trésorerie' }}
          </span>
          <span class="text-[10px] font-bold px-2 py-0.5 rounded bg-slate-100 text-slate-700">
            Pôle {{ discussionTargetItem?.pole }} • Direction
          </span>
        </div>
        <h3 class="text-lg font-black text-slate-900 mt-1.5">
          {{ discussionTargetItem?.article }} <span class="text-emerald-700 font-mono text-sm">(x{{ discussionTargetItem?.quantite }})</span>
        </h3>
      </div>

      <!-- Historique complet des échanges -->
      <div class="flex-1 overflow-y-auto space-y-2.5 pr-1 mb-4 min-h-[220px] bg-slate-50 p-3.5 rounded-2xl border border-slate-200/80">
        <div
          v-for="msg in currentThreadMessages"
          :key="msg.id"
          class="p-3 rounded-xl bg-white border border-slate-200 shadow-2xs space-y-1"
        >
          <div class="flex items-center justify-between gap-2 text-[11px]">
            <span class="font-black text-emerald-800">{{ msg.sender_label }}</span>
            <span class="text-[10px] text-slate-400">
              {{ new Date(msg.created_at).toLocaleString('fr-FR', { day: '2-digit', month: '2-digit', hour: '2-digit', minute: '2-digit' }) }}
            </span>
          </div>
          <p class="text-xs text-slate-700 whitespace-pre-wrap leading-relaxed">{{ msg.message }}</p>
        </div>

        <div v-if="currentThreadMessages.length === 0" class="text-center py-8 text-xs italic text-slate-400">
          Aucun échange pour le moment.
        </div>
      </div>

      <!-- Zone de réponse -->
      <form @submit.prevent="sendDiscussionMessage" class="flex gap-2">
        <input
          v-model="newDiscussionMessage"
          type="text"
          required
          placeholder="Écrire une réponse..."
          class="flex-1 px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
        />
        <button
          type="submit"
          :disabled="sendingDiscussionMessage"
          class="px-4 py-2.5 rounded-xl bg-emerald-700 hover:bg-emerald-800 text-white font-bold text-xs cursor-pointer transition flex items-center gap-1.5"
        >
          <i v-if="sendingDiscussionMessage" class="fa-solid fa-circle-notch fa-spin"></i>
          <span>Répondre</span>
        </button>
      </form>
    </div>
  </div>
<!-- PANNEAU DE NOTIFICATIONS -->
<div v-if="showNotificationsPanel" @click.self="showNotificationsPanel = false" class="fixed inset-0 z-50 bg-black/40 backdrop-blur-2xs flex justify-end">
    <div class="bg-white w-full max-w-md h-full shadow-2xl p-6 flex flex-col justify-between overflow-y-auto">
      <div class="space-y-4">
        <div class="flex items-center justify-between pb-3 border-b border-slate-100">
          <h3 class="text-base font-black text-slate-900 flex items-center gap-2">
            <i class="fa-regular fa-bell text-emerald-700"></i>
            <span>Notifications ({{ unreadNotificationsCount }} non lues)</span>
          </h3>
          <button @click="showNotificationsPanel = false" class="text-slate-400 hover:text-slate-700 cursor-pointer">
            <i class="fa-solid fa-xmark text-lg"></i>
          </button>
        </div>

        <div class="flex items-center justify-between gap-2 text-[11px]">
          <button
            type="button"
            @click="requestBrowserNotificationPermission"
            class="px-3 py-1.5 rounded-lg bg-emerald-50 hover:bg-emerald-100 text-emerald-800 border border-emerald-200 font-bold cursor-pointer"
          >
            Activer alertes téléphone / PC
          </button>
          <button
            v-if="unreadNotificationsCount > 0"
            type="button"
            @click="markAllNotificationsRead"
            class="text-slate-500 hover:text-slate-800 font-semibold cursor-pointer"
          >
            Tout marquer lu
          </button>
        </div>

        <div class="space-y-2.5">
          <div
            v-for="notif in myNotifications"
            :key="notif.id"
            @click="markNotificationRead(notif)"
            :class="notif.read ? 'bg-slate-50 border-slate-200 opacity-75' : 'bg-emerald-50/70 border-emerald-300'"
            class="p-3.5 rounded-xl border cursor-pointer transition space-y-1"
          >
            <div class="flex items-center justify-between gap-2">
              <span class="text-[10px] font-black uppercase px-2 py-0.5 rounded bg-white border border-slate-200 text-slate-700">
                Pour : {{ notif.target_pole }}
              </span>
              <span class="text-[10px] text-slate-400">
                {{ new Date(notif.created_at).toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' }) }}
              </span>
            </div>
            <div class="text-xs font-extrabold text-slate-900">{{ notif.title }}</div>
            <p class="text-xs text-slate-700 whitespace-pre-wrap">{{ notif.message }}</p>
          </div>

          <div v-if="myNotifications.length === 0" class="text-center py-8 text-xs italic text-slate-400">
            Aucune notification pour le moment.
          </div>
        </div>
      </div>
    </div>
  </div>
  <!-- MODALE AJOUT / MODIFICATION VILLAGE SOLIDAIRE -->
  <div v-if="showVillageModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl relative max-h-[90vh] overflow-y-auto">
      <button @click="showVillageModal = false" class="absolute top-4 right-4 text-slate-400 hover:text-slate-600 cursor-pointer">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>

      <h3 class="text-lg font-black text-slate-900 mb-4">
        {{ editingVillageItem ? 'Modifier ce stand / activité' : 'Ajouter au Village Solidaire' }}
      </h3>

      <form @submit.prevent="saveVillageItem" class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Titre *</label>
          <input v-model="villageForm.title" required type="text" placeholder="Ex. Stand France Alzheimer 37" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs" />
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Emplacement dans la section</label>
          <div class="grid grid-cols-3 gap-2">
            <button
              type="button"
              @click="villageForm.layout_zone = 'left'"
              :class="villageForm.layout_zone === 'left' ? 'bg-emerald-700 text-white font-bold border-emerald-700' : 'bg-slate-50 text-slate-700 border-slate-200'"
              class="py-2 px-2 text-[11px] rounded-xl border transition cursor-pointer text-center"
            >
              Bandeau Gauche
            </button>
            <button
              type="button"
              @click="villageForm.layout_zone = 'right'"
              :class="villageForm.layout_zone === 'right' ? 'bg-emerald-700 text-white font-bold border-emerald-700' : 'bg-slate-50 text-slate-700 border-slate-200'"
              class="py-2 px-2 text-[11px] rounded-xl border transition cursor-pointer text-center"
            >
              Grille Droite
            </button>
            <button
              type="button"
              @click="villageForm.layout_zone = 'auto'"
              :class="villageForm.layout_zone === 'auto' ? 'bg-emerald-700 text-white font-bold border-emerald-700' : 'bg-slate-50 text-slate-700 border-slate-200'"
              class="py-2 px-2 text-[11px] rounded-xl border transition cursor-pointer text-center"
            >
              Automatique
            </button>
          </div>

          <label v-if="villageForm.layout_zone === 'right'" class="flex items-center gap-2 mt-2 text-xs text-slate-700 cursor-pointer select-none">
            <input type="checkbox" v-model="villageForm.is_wide" class="rounded text-emerald-600 focus:ring-emerald-500" />
            <span>Étendre cette carte sur toute la largeur de la grille (2 colonnes)</span>
          </label>
        </div>

        <div class="p-3.5 rounded-2xl bg-slate-50 border border-slate-200 space-y-3">
          <label class="block text-xs font-bold uppercase text-slate-700">Logo ou Image (optionnel)</label>
          
          <div class="flex items-center gap-3">
            <div class="h-14 min-w-[56px] max-w-[110px] px-2 rounded-xl bg-white border border-slate-300 flex items-center justify-center overflow-hidden flex-shrink-0">
              <img
                v-if="villageForm.image_url"
                :src="villageForm.image_url"
                alt="Aperçu"
                :class="villageForm.logo_fit === 'cover' ? 'w-14 h-14 object-cover' : 'max-h-12 max-w-full w-auto h-auto object-contain'"
              />
              <i v-else :class="['fa-solid', villageForm.icon, 'text-slate-400 text-lg']"></i>
            </div>

            <div class="flex-1 space-y-1.5">
              <input
                v-model="villageForm.image_url"
                type="url"
                placeholder="Coller le lien d'un logo (https://...)"
                class="w-full px-3 py-1.5 rounded-lg border border-slate-300 text-xs bg-white"
              />
              <label class="inline-flex items-center gap-1.5 text-[11px] font-bold text-emerald-700 hover:underline cursor-pointer">
                <i class="fa-solid fa-upload"></i>
                <span>{{ uploadingVillageImg ? 'Importation...' : 'Importer un fichier logo (PNG, SVG, JPG)' }}</span>
                <input type="file" accept="image/*" @change="handleVillageImageUpload" class="hidden" />
              </label>
            </div>

            <button
              v-if="villageForm.image_url"
              type="button"
              @click="villageForm.image_url = ''"
              class="text-xs text-rose-600 hover:underline cursor-pointer"
              title="Retirer le logo"
            >
              <i class="fa-solid fa-xmark"></i>
            </button>
          </div>

          <div v-if="villageForm.image_url" class="grid grid-cols-3 gap-2 pt-2 border-t border-slate-200">
            <div>
              <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Proportions</label>
              <select v-model="villageForm.logo_fit" class="w-full px-2 py-1.5 rounded-lg border border-slate-300 text-xs font-bold bg-white">
                <option value="original">Taille d'origine</option>
                <option value="contain">Ajusté (non rogné)</option>
                <option value="cover">Carré rogné</option>
              </select>
            </div>

            <div>
              <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Taille max</label>
              <select v-model="villageForm.logo_size" class="w-full px-2 py-1.5 rounded-lg border border-slate-300 text-xs font-bold bg-white">
                <option value="sm">Petit</option>
                <option value="md">Moyen</option>
                <option value="lg">Grand</option>
                <option value="xl">Très grand</option>
              </select>
            </div>

            <div>
              <label class="block text-[10px] font-bold uppercase text-slate-500 mb-1">Fond du logo</label>
              <select v-model="villageForm.logo_bg" class="w-full px-2 py-1.5 rounded-lg border border-slate-300 text-xs font-bold bg-white">
                <option value="white">Cadre blanc</option>
                <option value="transparent">Transparent</option>
              </select>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Couleur du carré icône</label>
            <select v-model="villageForm.color_theme" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option value="amber">Jaune / Ambre</option>
              <option value="teal">Vert Menthe / Turquoise</option>
              <option value="emerald">Vert Émeraude</option>
              <option value="sky">Bleu Ciel</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Icône (si pas de logo)</label>
            <select v-model="villageForm.icon" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option v-for="ic in villageIconOptions" :key="ic.id" :value="ic.id">{{ ic.label }}</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Description</label>
          <textarea v-model="villageForm.description" rows="3" placeholder="Présentez brièvement l'activité ou le stand..." class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs"></textarea>
        </div>

        <button type="submit" class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-xs transition cursor-pointer mt-2">
          {{ editingVillageItem ? 'Enregistrer' : 'Ajouter au village' }}
        </button>
      </form>
    </div>
  </div>

  <!-- MODALE AJOUT / MODIFICATION MOMENT PROGRAMME -->
  <div v-if="showProgramModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 shadow-2xl relative">
      <button @click="showProgramModal = false" class="absolute top-4 right-4 text-slate-400 hover:text-slate-600 cursor-pointer">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>

      <h3 class="text-lg font-black text-slate-900 mb-4">
        {{ editingProgramItem ? 'Modifier ce moment' : 'Ajouter un moment au programme' }}
      </h3>

      <form @submit.prevent="saveProgramItem" class="space-y-3.5">
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Période</label>
            <select v-model="programForm.periode" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs font-bold bg-white">
              <option value="matin">Matinée</option>
              <option value="aprem">Après-midi</option>
            </select>
          </div>
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Horaire *</label>
            <input v-model="programForm.time_label" required type="text" placeholder="Ex. 09h45 ou à définir" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs font-mono" />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Badge / Tag (optionnel)</label>
          <input v-model="programForm.tag" type="text" placeholder="Ex. Départ, Convivialité, Conférence..." class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs" />
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Titre du moment *</label>
          <input v-model="programForm.title" required type="text" placeholder="Ex. Départ Course 10 km" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs" />
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Sous-titre court (optionnel)</label>
          <input v-model="programForm.description" type="text" placeholder="Ex. Épreuve chronométrée" class="w-full px-3 py-2.5 rounded-xl border border-slate-300 text-xs" />
        </div>

        <button type="submit" class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-xs transition cursor-pointer mt-2">
          {{ editingProgramItem ? 'Enregistrer' : 'Ajouter au programme' }}
        </button>
      </form>
    </div>
  </div>

  <!-- MODALE : CHANGER DE COMPTE -->
  <div v-if="showSwitchAccountModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-8 shadow-2xl relative">
      <button @click="showSwitchAccountModal = false" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 cursor-pointer text-lg">
        <i class="fa-solid fa-xmark"></i>
      </button>

      <div class="text-center mb-6">
        <div class="w-12 h-12 bg-emerald-100 text-emerald-800 rounded-2xl flex items-center justify-center mx-auto text-xl mb-2">
          <i class="fa-solid fa-users-gear"></i>
        </div>
        <h3 class="text-xl font-black text-slate-900">Changer de Compte</h3>
        <p class="text-xs text-slate-500 mt-1">Connectez-vous à un autre pôle ou à la direction.</p>
      </div>

      <form @submit.prevent="handleLogin" class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nouvel e-mail</label>
          <input 
            v-model="loginEmail" 
            required 
            type="email" 
            placeholder="ex: logistique@pasdoubli.fr" 
            class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:border-emerald-600 outline-none" 
          />
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Mot de passe</label>
          <input 
            v-model="loginPassword" 
            required 
            type="password" 
            placeholder="••••••••" 
            class="w-full px-4 py-2.5 rounded-xl border border-slate-300 text-sm focus:border-emerald-600 outline-none" 
          />
        </div>

        <p v-if="loginError" class="text-xs text-rose-600 font-semibold text-center">{{ loginError }}</p>

        <button 
          type="submit" 
          class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-sm transition cursor-pointer shadow-md"
        >
          Valider le changement
        </button>
      </form>
    </div>
  </div>

  <!-- MODALE UNIFIÉE : POST-IT, DATE, ÉTAPES & COMMENTAIRES -->
  <div v-if="showTaskModal" @click.self="showTaskModal = false" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-4xl w-full p-6 sm:p-7 shadow-2xl relative flex flex-col max-h-[92vh]">
      <button @click="showTaskModal = false" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 cursor-pointer">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>

      <div class="border-b border-slate-100 pb-3 mb-5 pr-8 flex items-center justify-between flex-wrap gap-2">
        <div>
          <span class="text-[10px] font-black uppercase tracking-wider px-2 py-0.5 bg-emerald-100 text-emerald-800 rounded">
            Pôle {{ selectedPole }}
          </span>
          <h3 class="text-xl font-black text-slate-900 mt-1.5">
            {{ editingTask ? 'Fiche du Post-it' : 'Nouveau Post-it' }}
          </h3>
        </div>

        <button
          v-if="editingTask"
          type="button"
          @click="deleteTask(editingTask.id)"
          class="text-xs font-bold text-rose-600 hover:bg-rose-50 border border-rose-200 px-3 py-1.5 rounded-xl transition cursor-pointer flex items-center gap-1.5"
        >
          <i class="fa-solid fa-trash text-[11px]"></i>
          <span>Supprimer le post-it</span>
        </button>
      </div>

      <!-- Contenu sur 2 colonnes : Infos à gauche | Étapes & Commentaires à droite -->
      <div class="flex-1 overflow-y-auto grid grid-cols-1 lg:grid-cols-12 gap-6 pr-1">
        
        <!-- COLONNE GAUCHE : Titre, Description, Responsable, Date, Colonne, Couleur -->
        <div class="lg:col-span-6 space-y-3.5">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Titre de l'action *</label>
            <input
              v-model="taskForm.titre"
              required
              type="text"
              placeholder="Ex. Relancer la mairie pour le tracé"
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm font-bold outline-none focus:border-emerald-600"
            />
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">En charge</label>
              <input
                v-model="taskForm.assigne_a"
                type="text"
                placeholder="Ex. Thomas, Lucie..."
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
              />
            </div>

            <div>
              <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Date / Échéance</label>
              <input
                v-model="taskForm.due_date"
                type="date"
                class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-mono outline-none focus:border-emerald-600 bg-white"
              />
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Colonne</label>
            <select v-model="taskForm.status" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold outline-none focus:border-emerald-600 bg-white">
              <option v-for="c in columns" :key="c.id" :value="c.id">{{ c.label }}</option>
            </select>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1.5">Couleur du contour</label>
            <div class="flex items-center gap-2 flex-wrap">
              <button
                v-for="color in postItColorOptions"
                :key="color.id"
                type="button"
                @click="taskForm.border_color = color.id"
                :class="[
                  color.colorClass,
                  taskForm.border_color === color.id ? 'ring-2 ring-emerald-600 ring-offset-2 scale-110' : 'opacity-70 hover:opacity-100',
                  'w-7 h-7 rounded-full border-2 transition transform cursor-pointer'
                ]"
                :title="color.label"
              ></button>
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Description</label>
            <textarea
              v-model="taskForm.description"
              rows="4"
              placeholder="Détails du sujet..."
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs leading-relaxed outline-none focus:border-emerald-600"
            ></textarea>
          </div>
        </div>

        <!-- COLONNE DROITE : Étapes & Commentaires modifiables/supprimables -->
        <div class="lg:col-span-6 space-y-5 lg:border-l lg:border-slate-100 lg:pl-6">
          
          <!-- Section Étapes -->
          <div>
            <h4 class="text-xs font-black uppercase text-slate-700 tracking-wider flex items-center gap-1.5 mb-2">
              <i class="fa-solid fa-list-check text-emerald-600"></i>
              <span>Étapes ({{ activeModalSteps.filter(s => s.completed).length }}/{{ activeModalSteps.length }})</span>
            </h4>

            <div class="flex gap-2 mb-2.5">
              <input 
                v-model="newStepTitle" 
                @keyup.enter.prevent="addStep"
                type="text" 
                placeholder="Ajouter une étape..." 
                class="flex-1 px-3 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
              />
              <button 
                type="button"
                @click="addStep" 
                class="px-3.5 py-2 bg-slate-900 hover:bg-slate-800 text-white font-bold text-xs rounded-xl transition cursor-pointer"
              >
                Ajouter
              </button>
            </div>

            <div class="space-y-1.5 max-h-40 overflow-y-auto pr-1">
              <div 
                v-for="st in activeModalSteps" 
                :key="st.id" 
                class="flex items-center justify-between p-2 rounded-xl border transition group"
                :class="st.completed ? 'bg-slate-50 border-slate-200 text-slate-400 line-through' : 'bg-white border-slate-200 text-slate-800'"
              >
                <label class="flex items-center gap-2.5 flex-1 cursor-pointer select-none text-xs">
                  <input 
                    type="checkbox" 
                    :checked="st.completed" 
                    @change="toggleStep(st)"
                    class="w-4 h-4 text-emerald-600 rounded border-slate-300 focus:ring-emerald-500 cursor-pointer"
                  />
                  <span>{{ st.titre }}</span>
                </label>
                <button 
                  type="button"
                  @click="deleteStep(st.id)" 
                  class="text-slate-300 hover:text-rose-600 transition p-1 cursor-pointer"
                  title="Supprimer l'étape"
                >
                  <i class="fa-solid fa-trash text-[11px]"></i>
                </button>
              </div>

              <div v-if="activeModalSteps.length === 0" class="text-center py-2.5 text-slate-400 text-xs italic bg-slate-50 rounded-xl">
                Aucune étape définie.
              </div>
            </div>
          </div>

          <!-- Section Commentaires (Ajout, Modification, Suppression) -->
          <div class="pt-4 border-t border-slate-100">
            <h4 class="text-xs font-black uppercase text-slate-700 tracking-wider mb-2 flex items-center gap-1.5">
              <i class="fa-regular fa-comments text-emerald-600"></i>
              <span>Commentaires & avis ({{ activeModalComments.length }})</span>
            </h4>

            <div class="space-y-2 mb-3 max-h-48 overflow-y-auto pr-1">
              <div v-for="c in activeModalComments" :key="c.id" class="p-3 rounded-xl bg-slate-50 border border-slate-200 text-xs group">
                <div class="flex items-center justify-between font-bold text-slate-800 mb-1 gap-2">
                  <div class="flex items-center gap-2">
                    <span class="text-emerald-800 font-extrabold">{{ c.auteur }}</span>
                    <span class="text-[10px] text-slate-400 font-normal">
                      {{ new Date(c.created_at).toLocaleDateString('fr-FR', { day: '2-digit', month: '2-digit' }) }}
                    </span>
                  </div>

                  <!-- Actions Modifier / Supprimer le commentaire -->
                  <div v-if="editingCommentId !== c.id" class="flex items-center gap-1">
                    <button
                      type="button"
                      @click="startEditComment(c)"
                      class="p-1 text-slate-400 hover:text-emerald-700 cursor-pointer"
                      title="Modifier le commentaire"
                    >
                      <i class="fa-solid fa-pen text-[10px]"></i>
                    </button>
                    <button
                      type="button"
                      @click="deleteComment(c.id)"
                      class="p-1 text-slate-400 hover:text-rose-600 cursor-pointer"
                      title="Supprimer le commentaire"
                    >
                      <i class="fa-solid fa-trash text-[10px]"></i>
                    </button>
                  </div>
                </div>

                <!-- Mode édition du commentaire -->
                <div v-if="editingCommentId === c.id" class="space-y-2 mt-1.5">
                  <textarea
                    v-model="editingCommentText"
                    rows="2"
                    class="w-full px-2.5 py-1.5 rounded-lg border border-emerald-500 bg-white text-xs outline-none"
                  ></textarea>
                  <div class="flex justify-end gap-1.5">
                    <button
                      type="button"
                      @click="cancelEditComment"
                      class="px-2.5 py-1 rounded-lg border border-slate-300 bg-white text-[11px] font-semibold text-slate-600 cursor-pointer"
                    >
                      Annuler
                    </button>
                    <button
                      type="button"
                      @click="saveEditedComment(c)"
                      class="px-2.5 py-1 rounded-lg bg-emerald-700 text-white text-[11px] font-bold cursor-pointer"
                    >
                      Enregistrer
                    </button>
                  </div>
                </div>

                <!-- Affichage normal du commentaire -->
                <p v-else class="text-slate-600 whitespace-pre-wrap leading-relaxed">{{ c.commentaire }}</p>
              </div>

              <div v-if="activeModalComments.length === 0" class="text-center py-3 text-slate-400 text-xs italic bg-slate-50 rounded-xl">
                Aucun avis pour l'instant.
              </div>
            </div>

            <div class="flex gap-2">
              <input 
                v-model="newComment" 
                @keyup.enter.prevent="addComment"
                type="text" 
                placeholder="Écrire une remarque..." 
                class="flex-1 px-3.5 py-2 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
              />
              <button 
                type="button"
                @click="addComment" 
                class="px-4 py-2 bg-slate-800 hover:bg-slate-900 text-white font-bold text-xs rounded-xl cursor-pointer transition"
              >
                Envoyer
              </button>
            </div>
          </div>
        </div>

      </div>

      <!-- Pied de modale : Enregistrer le post-it -->
      <div class="pt-4 mt-5 border-t border-slate-200 flex items-center justify-end gap-3">
        <button
          type="button"
          @click="showTaskModal = false"
          class="px-4 py-2.5 rounded-xl border border-slate-300 text-slate-700 font-bold text-xs hover:bg-slate-50 cursor-pointer"
        >
          Fermer
        </button>
        <button 
          type="button"
          @click="saveTask" 
          :disabled="taskSaving"
          class="px-6 py-2.5 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-xs transition cursor-pointer flex items-center gap-2 shadow-sm"
        >
          <i v-if="taskSaving" class="fa-solid fa-circle-notch fa-spin"></i>
          <span>{{ editingTask ? 'Enregistrer les modifications' : 'Épingler le post-it' }}</span>
        </button>
      </div>
    </div>
  </div>

  <!-- MODALE MODIFICATION D'UNE DEMANDE EXISTANTE -->
  <div v-if="showEditMaterialModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl relative">
      <button @click="showEditMaterialModal = false" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 cursor-pointer text-lg">
        <i class="fa-solid fa-xmark"></i>
      </button>

      <h3 class="text-xl font-black text-slate-900 mb-1">Modifier la demande</h3>
      <p class="text-xs text-slate-500 mb-4">Corrigez l'article, la quantité, le prix estimé ou la justification.</p>

      <div class="space-y-3.5">
        <div v-if="isDirection">
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Pôle concerné</label>
          <select v-model="editMaterialForm.pole" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold outline-none focus:border-emerald-600 bg-white">
            <option v-for="p in allPoles" :key="p.id" :value="p.id">{{ p.label }}</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Article / Matériel *</label>
          <input 
            v-model="editMaterialForm.article" 
            type="text" 
            required
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
          />
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Quantité *</label>
            <input 
              v-model.number="editMaterialForm.quantite" 
              type="number" 
              min="1" 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600 font-mono font-bold"
            />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">
              Prix unit. (€) <span class="text-[9px] text-slate-400 font-normal lowercase">(option)</span>
            </label>
            <input 
              v-model.number="editMaterialForm.estimated_price" 
              type="number" 
              step="0.01" 
              min="0" 
              placeholder="0.00" 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600 font-mono font-bold"
            />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-700 mb-1 flex items-center justify-between">
            <span>Justification du besoin *</span>
            <span class="text-[10px] text-rose-600 font-bold lowercase">Obligatoire</span>
          </label>
          <textarea 
            v-model="editMaterialForm.details" 
            rows="3" 
            required
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
          ></textarea>
        </div>

        <button 
          @click="saveEditedMaterial" 
          class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-xs transition cursor-pointer mt-2"
        >
          Enregistrer les modifications
        </button>
      </div>
    </div>
  </div>

  <!-- MODALE D'ARBITRAGE ET JUSTIFICATION -->
  <div v-if="showDecisionModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl relative">
      <button @click="showDecisionModal = false" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 cursor-pointer text-lg">
        <i class="fa-solid fa-xmark"></i>
      </button>

      <h3 class="text-xl font-black text-slate-900 mb-1">
        Avis {{ decisionType === 'logistique' ? 'Logistique' : 'Trésorerie' }}
      </h3>
      <p class="text-xs text-slate-500 mb-4">
        Article : <strong class="text-slate-800">{{ decisionTargetItem?.article }} (x{{ decisionTargetItem?.quantite }})</strong> — Pôle {{ decisionTargetItem?.pole }}
      </p>

      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Décision</label>
          <div class="grid grid-cols-3 gap-2">
            <button 
              type="button" 
              @click="decisionForm.status = 'valide'"
              :class="decisionForm.status === 'valide' ? 'bg-emerald-700 text-white font-bold border-emerald-700' : 'bg-slate-50 text-slate-700 border-slate-200'"
              class="py-2 text-xs rounded-xl border transition cursor-pointer"
            >
              Validé
            </button>
            <button 
              type="button" 
              @click="decisionForm.status = 'refuse'"
              :class="decisionForm.status === 'refuse' ? 'bg-rose-700 text-white font-bold border-rose-700' : 'bg-slate-50 text-slate-700 border-slate-200'"
              class="py-2 text-xs rounded-xl border transition cursor-pointer"
            >
              Refusé
            </button>
            <button 
              type="button" 
              @click="decisionForm.status = 'en_attente'"
              :class="decisionForm.status === 'en_attente' ? 'bg-amber-600 text-white font-bold border-amber-600' : 'bg-slate-50 text-slate-700 border-slate-200'"
              class="py-2 text-xs rounded-xl border transition cursor-pointer"
            >
              En attente
            </button>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-700 mb-1 flex items-center justify-between">
            <span>Motif / Commentaire</span>
            <span v-if="decisionForm.status === 'refuse'" class="text-[10px] text-rose-600 font-bold lowercase">Obligatoire pour un refus</span>
            <span v-else class="text-[10px] text-slate-400 font-normal lowercase">Facultatif</span>
          </label>
          <textarea 
            v-model="decisionForm.comment" 
            rows="4" 
            :placeholder="decisionForm.status === 'refuse' ? 'Indiquez impérativement la raison du refus...' : 'Ajoutez une précision ou une condition éventuelle...'" 
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
          ></textarea>
        </div>

        <button 
          @click="saveDecision" 
          class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-xs transition cursor-pointer"
        >
          Valider la décision
        </button>
      </div>
    </div>
  </div>

  <!-- MODALE DEMANDE MATÉRIEL INITIALE -->
  <div v-if="showMaterialModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl relative">
      <button @click="showMaterialModal = false" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 cursor-pointer text-lg">
        <i class="fa-solid fa-xmark"></i>
      </button>

      <h3 class="text-xl font-black text-slate-900 mb-1">Demande de Matériel</h3>
      <p class="text-xs text-slate-500 mb-4">La justification est exigée pour instruction conjointe de la logistique et de la trésorerie.</p>

      <div class="space-y-3.5">
        <div v-if="isDirection">
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Pour le pôle</label>
          <select v-model="materialForm.pole" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold outline-none focus:border-emerald-600 bg-white">
            <option v-for="p in allPoles" :key="p.id" :value="p.id">{{ p.label }}</option>
          </select>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Article / Matériel souhaité *</label>
          <input 
            v-model="materialForm.article" 
            type="text" 
            placeholder="Ex. 10 barrières Vauban, 2 barnums 3x3..." 
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
          />
        </div>

        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Quantité *</label>
            <input 
              v-model.number="materialForm.quantite" 
              type="number" 
              min="1" 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600 font-mono font-bold"
            />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">
              Prix unit. indicatif (€) <span class="text-[9px] text-slate-400 font-normal lowercase">(option)</span>
            </label>
            <input 
              v-model.number="materialForm.estimated_price" 
              type="number" 
              step="0.01" 
              min="0" 
              placeholder="Ex. 15.50" 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600 font-mono font-bold"
            />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-700 mb-1 flex items-center justify-between">
            <span>Pourquoi demandez-vous cela ? *</span>
            <span class="text-[10px] text-rose-600 font-bold lowercase">Obligatoire</span>
          </label>
          <textarea 
            v-model="materialForm.details" 
            rows="3" 
            required
            placeholder="Précisez impérativement l'utilité, l'emplacement exact et l'horaire requis..." 
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
          ></textarea>
        </div>

        <button 
          @click="submitMaterialRequest" 
          class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-xs transition cursor-pointer mt-2"
        >
          Transmettre la demande
        </button>
      </div>
    </div>
  </div>

  <!-- MODALE CRÉATION SPONSOR DE LA PAGE PRINCIPALE -->
  <div v-if="showSponsorModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl relative">
      <button @click="showSponsorModal = false" class="absolute top-4 right-4 text-slate-400 hover:text-slate-600 cursor-pointer">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
      <h3 class="text-lg font-black text-slate-900 mb-1">
        {{ editingSponsor ? 'Modifier le sponsor officiel' : 'Nouveau sponsor officiel' }}
      </h3>
      <p class="text-xs text-slate-500 mb-4">Ce logo apparaîtra sur la page d'accueil du site.</p>
      
      <div class="space-y-4">
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nom</label>
          <input v-model="sponsorForm.nom" type="text" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:border-emerald-600" />
        </div>
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Description</label>
          <input v-model="sponsorForm.description" type="text" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:border-emerald-600" />
        </div>
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">URL du logo</label>
          <input v-model="sponsorForm.logo_url" type="url" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:border-emerald-600" />
        </div>
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Lien vers leur site ou page (optionnel)</label>
          <input v-model="sponsorForm.website_url" type="url" placeholder="https://www.entreprise.fr" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:border-emerald-600" />
        </div>
        <button @click="handleSaveSponsor" class="w-full py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-bold rounded-xl text-sm transition cursor-pointer">
          {{ editingSponsor ? 'Enregistrer' : 'Créer' }}
        </button>
      </div>
    </div>
  </div>

  <!-- MODALE : AJOUT / MODIFICATION D'ENTREPRISE PROSPECTION -->
  <div v-if="showProspectModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 sm:p-7 shadow-2xl relative max-h-[90vh] overflow-y-auto">
      <button @click="showProspectModal = false" class="absolute top-5 right-5 text-slate-400 hover:text-slate-600 cursor-pointer text-lg">
        <i class="fa-solid fa-xmark"></i>
      </button>

      <h3 class="text-xl font-black text-slate-900 mb-1">
        {{ editingProspect ? 'Modifier l’entreprise' : 'Nouvelle entreprise à démarcher' }}
      </h3>
      <p class="text-xs text-slate-500 mb-4">Renseignez les coordonnées et le contact interne à l'association.</p>

      <form @submit.prevent="saveProspect" class="space-y-3.5">
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Nom de l'entreprise *</label>
          <input 
            v-model="prospectForm.nom_entreprise" 
            required 
            type="text" 
            placeholder="Ex. Super U, Décathlon, Entreprise Bâtiment..." 
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" 
          />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Personne contact</label>
            <input 
              v-model="prospectForm.nom_contact" 
              type="text" 
              placeholder="Ex. M. Dupont (Directeur)" 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" 
            />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Connu par quelqu'un de l'asso ?</label>
            <input 
              v-model="prospectForm.contact_asso" 
              type="text" 
              placeholder="Ex. Connaissance de Lucie, oncle de Thomas..." 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" 
            />
          </div>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Numéro de téléphone</label>
            <input 
              v-model="prospectForm.telephone" 
              type="tel" 
              placeholder="06 12 34 56 78" 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" 
            />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Adresse e-mail</label>
            <input 
              v-model="prospectForm.email" 
              type="email" 
              placeholder="contact@entreprise.fr" 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" 
            />
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Adresse postale</label>
          <input 
            v-model="prospectForm.adresse_postale" 
            type="text" 
            placeholder="Ex. 12 rue du Commerce, 37000 Tours" 
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" 
          />
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Qui la contacte / responsable</label>
            <input 
              v-model="prospectForm.responsable" 
              type="text" 
              placeholder="Ex. Thomas, Lucie..." 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600" 
            />
          </div>

          <div>
            <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Statut démarche</label>
            <select 
              v-model="prospectForm.statut" 
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs font-bold outline-none focus:border-emerald-600 bg-white"
            >
              <option v-for="st in prospectStatusList" :key="st.id" :value="st.id">{{ st.label }}</option>
            </select>
          </div>
        </div>

        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Remarques / Historique d'échanges</label>
          <textarea 
            v-model="prospectForm.notes" 
            rows="3" 
            placeholder="Ex. Appel passé le 10/11, envoyer plaquette mécénat par mail avant vendredi..." 
            class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-xs outline-none focus:border-emerald-600"
          ></textarea>
        </div>

        <button 
          type="submit" 
          class="w-full py-3 bg-emerald-700 hover:bg-emerald-800 text-white font-bold rounded-xl text-xs transition cursor-pointer mt-2"
        >
          {{ editingProspect ? 'Enregistrer les modifications' : 'Ajouter à l’annuaire' }}
        </button>
      </form>
    </div>
  </div>

  <!-- MODALE FAQ -->
  <div v-if="showFaqModal" class="fixed inset-0 z-50 bg-black/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="bg-white rounded-3xl max-w-lg w-full p-6 shadow-2xl relative">
      <button @click="showFaqModal = false" class="absolute top-4 right-4 text-slate-400 hover:text-slate-600 cursor-pointer">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
      <h3 class="text-lg font-black text-slate-900 mb-1">Publier une question FAQ</h3>
      <div class="space-y-4 mt-4">
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Question</label>
          <input v-model="faqForm.question" type="text" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:border-emerald-600" />
        </div>
        <div>
          <label class="block text-xs font-bold uppercase text-slate-600 mb-1">Réponse</label>
          <textarea v-model="faqForm.reponse" rows="4" class="w-full px-3.5 py-2.5 rounded-xl border border-slate-300 text-sm outline-none focus:border-emerald-600"></textarea>
        </div>
        <button @click="handleSaveFaq" class="w-full py-3 bg-emerald-600 hover:bg-emerald-700 text-white font-bold rounded-xl text-sm transition cursor-pointer">
          Enregistrer dans la FAQ
        </button>
      </div>
    </div>
  </div>
</template>