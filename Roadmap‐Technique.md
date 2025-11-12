# 📈 Roadmap Technique — Peppol Light

## 🎯 Vision

Livrer un MVP fonctionnel et monétisable en **8 semaines**, prêt pour les 50 premiers bêta-testeurs en **Janvier 2026**.

**Lancement public :** Février 2026

---

## 🚀 Phase 0 : Validation Marché (S1-S2)

**Statut :** ✅ En cours  
**Objectif :** Valider l'intérêt marché avant développement

### Livrables

- [x] Landing page trilingue (FR/NL/EN)
- [x] Domaine custom avec SSL (peppollight.com)
- [x] Formulaire Tally intégré
- [x] Favicon professionnel
- [ ] 50 inscriptions email
- [ ] 10+ retours qualifiés

### Stack Phase 0

- React + Vite (frontend)
- Tally.so (formulaire)
- Replit (hébergement)
- Namecheap (domaine)

### Critère GO/NO-GO

✅ **50 emails = GO pour Phase 1**  
❌ **< 30 emails = Pivot nécessaire**

---

## 🎨 Phase 1 : Design UI/UX (S3-S4)

**Statut :** 🔜 À venir  
**Objectif :** Créer l'expérience utilisateur complète dans Figma

### Livrables

- [ ] Charte graphique finalisée (couleurs, typo, composants)
- [ ] Page Login/Signup
- [ ] Dashboard utilisateur
- [ ] Page "Upload facture"
- [ ] Page "Mes factures" (liste/historique)
- [ ] Page "Mon compte" (plan, facturation)
- [ ] Composants réutilisables (boutons, cards, modals)
- [ ] Version mobile responsive
- [ ] Prototype interactif Figma

### Outils

- Figma (design)
- TailwindCSS (framework CSS)
- Lucide Icons (icônes)

### Validation

- 5 utilisateurs testent le prototype
- Itérations basées sur feedback

---

## 💻 Phase 2 : MVP Core (S5-S7)

**Statut :** 🔜 À venir  
**Objectif :** Développer les fonctionnalités essentielles

### Semaine 5 : Foundation

**Backend :**
- [ ] Setup Express.js + structure dossiers
- [ ] Configuration variables d'environnement
- [ ] Connexion Firebase Auth
- [ ] Connexion Airtable (tables Users + Invoices)
- [ ] Middleware authentification JWT
- [ ] Endpoints de base (`/health`, `/api/auth/*`)

**Frontend :**
- [ ] Setup React Router
- [ ] Pages Login/Signup
- [ ] Layout Dashboard
- [ ] Composants Tailwind de base

### Semaine 6 : Fonctionnalités Gratuites

**Upload & Checker :**
- [ ] Endpoint POST `/api/invoices/upload`
- [ ] Stockage fichier (Replit storage ou Cloudinary)
- [ ] Parser PDF basique (pdf-parse ou pdfjs)
- [ ] Algorithme scoring conformité (0-100%)
- [ ] Détection erreurs courantes :
  - Numéro TVA manquant
  - Date invalide
  - Montants incohérents
  - Format non-standard
- [ ] Interface "Upload facture" (drag & drop)
- [ ] Affichage résultat (score + liste erreurs)
- [ ] Page "Mes factures" (historique)

**Tests :**
- [ ] 10 factures test (conformes + non-conformes)
- [ ] Validation score manuel

### Semaine 7 : Fonctionnalités Payantes

**Export UBL/XML (Starter + Pro) :**
- [ ] Endpoint POST `/api/invoices/convert`
- [ ] Vérification plan utilisateur (Airtable)
- [ ] Librairie conversion (xmlbuilder2 ou équivalent)
- [ ] Génération UBL 2.1 conforme EN 16931
- [ ] Téléchargement fichier .xml
- [ ] Stockage fichier généré (Airtable + lien)

**Email Comptable (Starter + Pro) :**
- [ ] Endpoint POST `/api/invoices/send`
- [ ] Intégration SendGrid
- [ ] Template email professionnel
- [ ] Pièce jointe UBL/XML
- [ ] Confirmation envoi (UI + log Airtable)

**Limite gratuite :**
- [ ] Middleware rate limiting (1 facture/mois gratuit)
- [ ] Message upgrade si limite atteinte

---

## 💳 Phase 3 : Monétisation & Tests (S8)

**Statut :** 🔜 À venir  
**Objectif :** Activer les paiements et tester en conditions réelles

### Semaine 8 : Stripe & Automatisation

**Intégration Stripe :**
- [ ] Créer compte Stripe Business
- [ ] Configurer produits (Starter 29€, Pro 99€)
- [ ] Endpoint POST `/api/checkout/create-session`
- [ ] Page "Pricing" avec boutons paiement
- [ ] Endpoint POST `/api/webhooks/stripe`
- [ ] Gestion événements :
  - `checkout.session.completed` → Activer plan
  - `customer.subscription.deleted` → Désactiver plan
  - `invoice.payment_failed` → Notification

**Automatisation n8n :**
- [ ] Workflow 1 : Nouveau paiement → Email bienvenue
- [ ] Workflow 2 : Upload facture → Confirmation
- [ ] Workflow 3 : Conversion UBL → Email comptable
- [ ] Workflow 4 : Abonnement annulé → Notification

**Tests Bêta :**
- [ ] Recruter 10 testeurs (depuis liste Tally)
- [ ] Tests complets :
  - Inscription
  - Upload facture gratuite
  - Upgrade vers Starter
  - Export UBL
  - Email comptable
  - Annulation abonnement
- [ ] Collecter feedback (bugs + suggestions)
- [ ] Corrections critiques

**Documentation :**
- [ ] Page FAQ
- [ ] Guide utilisateur (comment uploader, interpréter score)
- [ ] Vidéo démo (2 min)

---

## 🎯 Phase 4 : Lancement Public (Février 2026)

**Objectif :** Version stable accessible à tous

### Livrables

- [ ] Corrections tous bugs critiques
- [ ] Performance optimisée (<2s chargement)
- [ ] Monitoring Replit activé
- [ ] Support email opérationnel
- [ ] CGU + Politique confidentialité
- [ ] Campagne marketing LinkedIn/Facebook
- [ ] Communiqué de presse

### KPIs Lancement

- 100 utilisateurs inscrits (mois 1)
- 10 clients payants (mois 1)
- 990€ MRR (mois 1)
- Score satisfaction > 8/10

---

## 🔮 Phase 5 : Croissance (Mars-Déc 2026)

**Objectif :** Atteindre l'indépendance financière (10-15k€ MRR)

### Fonctionnalités Futures

**Q2 2026 :**
- [ ] API publique (pour comptables)
- [ ] Import en masse (batch processing)
- [ ] Intégration comptabilité (Exact, Yuki)
- [ ] Dashboard analytics avancé

**Q3 2026 :**
- [ ] White-label (pour cabinets comptables)
- [ ] Multi-utilisateurs (équipes)
- [ ] App mobile (React Native)
- [ ] Webhooks sortants

**Q4 2026 :**
- [ ] OCR avancé (extraction automatique données)
- [ ] AI suggestions corrections
- [ ] Templates factures personnalisables

### Objectif Fin 2026

- 500 utilisateurs actifs
- 100 clients payants
- 10 000€ MRR
- Rentabilité atteinte

---

## 📊 Métriques de Suivi

**Hebdomadaires :**
- Tâches complétées / Total
- Bugs ouverts vs résolus
- Tests unitaires passés

**Mensuelles :**
- Utilisateurs actifs
- Taux de conversion (gratuit → payant)
- MRR
- Churn rate
- Score satisfaction (NPS)

---

## 🛠️ Stack Technique Finale

| Couche | Technologie |
|--------|-------------|
| Frontend | React + Vite + Tailwind |
| Backend | Node.js + Express |
| Auth | Firebase Auth |
| BDD | Airtable |
| Paiement | Stripe |
| Email | SendGrid |
| Automatisation | n8n |
| Hébergement | Replit Always-On |
| Monitoring | Replit Logs + Sentry (futur) |
| Design | Figma |
| Versionning | GitHub |
| Documentation | GitHub Wiki + Notion |

---

## 🔗 Pages liées

- [[Architecture-Technique]]
- [[Integration-Stripe]]
- [[Base-Airtable]]
- Retour à [[Home]]