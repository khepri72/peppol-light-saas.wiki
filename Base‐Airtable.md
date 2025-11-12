# 📊 Base de données Airtable — Peppol Light

## 🎯 Pourquoi Airtable ?

Airtable combine la simplicité d'un tableur avec la puissance d'une base de données relationnelle, idéal pour un SaaS no-code/low-code.

**Avantages :**
- ✅ Interface visuelle intuitive
- ✅ API REST native
- ✅ Vues et filtres personnalisables
- ✅ Intégration facile avec n8n
- ✅ Pas de gestion serveur SQL

---

## 🗂️ Structure de la Base

**Nom de la base :** `Peppol Light - Production`

### 📋 Table 1 : Users

**Description :** Gestion des utilisateurs inscrits

| Champ | Type | Description | Exemple |
|-------|------|-------------|---------|
| `user_id` | Autonumber | ID unique (clé primaire) | 1, 2, 3... |
| `email` | Email | Email de l'utilisateur | jean@entreprise.be |
| `firebase_uid` | Single line text | UID Firebase Auth | abc123xyz456 |
| `plan` | Single select | Plan actif | free / starter / pro |
| `stripe_customer_id` | Single line text | ID client Stripe | cus_xxx |
| `stripe_subscription_id` | Single line text | ID abonnement Stripe | sub_xxx |
| `language` | Single select | Langue préférée | FR / NL / EN |
| `company_name` | Single line text | Nom entreprise | Alpha Consulting SPRL |
| `invoices_count` | Number | Nb factures uploadées ce mois | 5 |
| `created_at` | Date | Date d'inscription | 06/11/2025 |
| `last_login` | Date | Dernière connexion | 08/11/2025 |
| `status` | Single select | Statut compte | active / suspended / cancelled |

**Vues utiles :**
- 🔥 "Utilisateurs actifs" (status = active)
- 💳 "Clients payants" (plan = starter ou pro)
- 📊 "Usage élevé" (invoices_count > 8)

---

### 📋 Table 2 : Invoices

**Description :** Historique des factures traitées

| Champ | Type | Description | Exemple |
|-------|------|-------------|---------|
| `invoice_id` | Autonumber | ID unique facture | 1001, 1002... |
| `user_id` | Link to Users | Lien vers Users | → User #42 |
| `file_name` | Single line text | Nom du fichier uploadé | facture_2025_11.pdf |
| `file_url` | URL | Lien vers fichier (Replit storage) | /uploads/abc123.pdf |
| `status` | Single select | Statut traitement | uploaded / checked / converted / sent |
| `conformity_score` | Number | Score 0-100% | 85 |
| `ubl_generated` | Checkbox | UBL/XML généré ? | ✅ / ☐ |
| `sent_to_accountant` | Checkbox | Envoyé au comptable ? | ✅ / ☐ |
| `accountant_email` | Email | Email comptable | compta@cabinet.be |
| `created_at` | Date | Date upload | 07/11/2025 10:30 |
| `issues` | Long text | Problèmes détectés | "Pas de numéro TVA" |
| `notes` | Long text | Notes utilisateur | "Facture client ABC" |

**Vues utiles :**
- 📄 "À traiter" (status = uploaded)
- ✅ "Conformes" (conformity_score >= 80)
- ⚠️ "Problèmes" (conformity_score < 60)
- 📧 "Envoyées" (sent_to_accountant = true)

---

### 📋 Table 3 : Feedback (optionnelle - Phase 2)

**Description :** Retours utilisateurs pour amélioration produit

| Champ | Type | Description |
|-------|------|-------------|
| `feedback_id` | Autonumber | ID unique |
| `user_id` | Link to Users | Utilisateur |
| `type` | Single select | bug / feature / question |
| `message` | Long text | Contenu feedback |
| `status` | Single select | new / in_progress / resolved |
| `created_at` | Date | Date soumission |

---

## 🔗 API Airtable

### Authentification

**Variables d'environnement Replit :**
```
AIRTABLE_API_KEY=patXXXXXXXXXXXXXX
AIRTABLE_BASE_ID=appXXXXXXXXXXXXXX
```

### Exemple : Créer un utilisateur
```javascript
const Airtable = require('airtable');
const base = new Airtable({ apiKey: process.env.AIRTABLE_API_KEY })
  .base(process.env.AIRTABLE_BASE_ID);

// Créer un nouvel utilisateur
await base('Users').create({
  email: 'jean@entreprise.be',
  firebase_uid: 'abc123',
  plan: 'free',
  language: 'FR',
  company_name: 'Alpha SPRL',
  created_at: new Date().toISOString(),
  status: 'active'
});
```

### Exemple : Récupérer les factures d'un utilisateur
```javascript
const invoices = await base('Invoices')
  .select({
    filterByFormula: `{user_id} = ${userId}`,
    sort: [{ field: 'created_at', direction: 'desc' }]
  })
  .all();
```

---

## 🔄 Intégration n8n

**Workflows principaux :**

1. **Nouveau user Firebase** → Créer record dans Airtable Users
2. **Paiement Stripe** → Mettre à jour Users.plan
3. **Upload facture** → Créer record dans Airtable Invoices
4. **Facture convertie** → Mettre à jour Invoices.ubl_generated

**Authentification n8n :**
- Type : API Key
- Key : `AIRTABLE_API_KEY`
- Base ID : `AIRTABLE_BASE_ID`

---

## 🔐 Sécurité

**Bonnes pratiques :**
- ✅ Ne JAMAIS exposer l'API key côté frontend
- ✅ Toutes les requêtes passent par le backend
- ✅ Validation des données avant insertion
- ✅ Permissions Airtable : Editor (pas Owner)
- ✅ Backup automatique (export CSV hebdomadaire via n8n)

---

## 📊 Monitoring

**Métriques à suivre :**
- Nombre total d'utilisateurs
- Utilisateurs actifs (last_login < 7 jours)
- Factures traitées ce mois
- Taux de conformité moyen
- Taux de conversion UBL

**Dashboard :** Créer une vue "Analytics" dans Airtable avec formules

---

## 🧪 Environnements

| Environnement | Base Airtable |
|---------------|---------------|
| Développement | `Peppol Light - Dev` |
| Production | `Peppol Light - Production` |

**Important :** Utiliser des bases séparées pour éviter de polluer les données production.

---

## 🔗 Pages liées

- [[Architecture-Technique]]
- [[Integration-Stripe]]
- [[Roadmap-Technique]]