Welcome to the peppol-light-saas wiki!
# 🧠 Peppol Light — Documentation Technique

Bienvenue dans la documentation technique du projet **Peppol Light**, un SaaS de **préparation** à la facturation électronique Peppol pour PME belges.

---

## 🎯 Objectif du projet

**Positionnement : PRÉPARATEUR (pas émetteur Peppol)**

Fournir un outil simple pour aider les PME belges à :
1. **Vérifier** la conformité de leurs factures (score 0-100%)
2. **Convertir** leurs factures en format UBL/XML conforme Peppol
3. **Transmettre** automatiquement le fichier à leur comptable

**Important :** Peppol Light ne remplace pas un Access Point certifié. Nous préparons les fichiers, le comptable ou un Access Point les envoie via le réseau Peppol.

---

## 🧩 Stack Technique (Validée v1.2)

| Domaine | Outil | Rôle |
|---------|-------|------|
| Frontend | React + Vite | Interface trilingue (FR/NL/EN) |
| Backend | Node.js (Replit) | API + traitement factures |
| Authentification | Firebase Auth | Gestion utilisateurs |
| Base de données | Airtable | Stockage users + factures |
| Paiement | Stripe (via Hightekers) | Abonnements 29€/99€ |
| Email | SendGrid | Notifications automatiques |
| Automatisation | n8n | Webhooks Stripe + SendGrid |
| Design | Figma | UI/UX composants |
| Hébergement | Replit | Domaine peppollight.com |

---

## 📅 Roadmap

| Phase | Description | Statut |
|-------|-------------|--------|
| Phase 0 | Landing page + 50 inscriptions | ✅ En cours |
| Phase 1 | Design UI/UX Figma | 🔜 S1-S2 |
| Phase 2 | MVP (Checker + Export UBL + Email) | 🔜 S3-S5 |
| Phase 3 | Monétisation Stripe + Tests | 🔜 S6-S8 |
| Phase 4 | Lancement public | 🎯 Février 2026 |

---

## 🔗 Liens Utiles

- 🌐 **Site :** https://peppollight.com
- 📋 **Formulaire beta :** https://tally.so/forms/wdLo9A
- 💻 **Replit :** https://replit.com/@rapideagency72/PeppolLightLanding
- 🧠 **Notion Command Center :** (lien privé)
- 🎨 **Figma :** (à ajouter)
- 💾 **Airtable :** (à ajouter)

---

## 📖 Navigation Wiki

- [[Architecture-Technique]]
- [[Integration-Stripe]]
- [[Base-Airtable]]
- [[Roadmap-Technique]]

---

**Version :** 1.2 – Novembre 2025  
**Contact :** contact@rapideagency.com