# 🧱 Architecture Technique — Peppol Light

## 🎯 Vue d'ensemble

L'architecture de Peppol Light repose sur **4 blocs principaux** :

1. **Frontend** (React/Vite/Tailwind)
2. **Backend** (Node.js/Express)
3. **Base de données** (Airtable)
4. **Automatisation** (n8n)

---

## 🧩 Schéma de flux
```
Utilisateur → Frontend React → Backend Node.js → Airtable
                    ↓
                  Stripe ←→ n8n → SendGrid
```

---

## 🔷 1. Frontend (React + Vite)

**Hébergement :** Replit  
**Domaine :** https://peppollight.com  
**Langues :** FR, NL, EN

**Pages principales :**
- Landing page (marketing)
- Dashboard utilisateur
- Page "Upload facture"
- Page "Mes factures" (historique)
- Page "Mon compte" (plan, facturation)

**Librairies :**
- React Router (navigation)
- Tailwind CSS (styling)
- Axios (API calls)

---

## 🔷 2. Backend (Node.js + Express)

**Hébergement :** Replit  
**Framework :** Express.js

**Endpoints principaux :**

| Route | Méthode | Description |
|-------|---------|-------------|
| `/api/auth/signup` | POST | Inscription utilisateur |
| `/api/auth/login` | POST | Connexion utilisateur |
| `/api/invoices/upload` | POST | Upload facture PDF |
| `/api/invoices/check` | POST | Vérifier conformité |
| `/api/invoices/convert` | POST | Convertir en UBL/XML (payant) |
| `/api/invoices/send` | POST | Envoyer au comptable (payant) |
| `/api/webhooks/stripe` | POST | Webhooks Stripe |

---

## 🔷 3. Authentification (JWT Custom)

**Méthode :** JSON Web Tokens (JWT) + bcrypt

**Pourquoi pas Firebase ?**
- ✅ Plus simple (un outil en moins)
- ✅ Contrôle total sur l'auth
- ✅ Cohérence stack low-code
- ✅ Pas de dépendance externe

**Implémentation :**
```javascript
// Signup
const bcrypt = require('bcrypt');
const hashedPassword = await bcrypt.hash(password, 10);
await airtable('Users').create({
  email,
  password_hash: hashedPassword,
  created_at: new Date().toISOString()
});

// Login
const jwt = require('jsonwebtoken');
const user = await airtable('Users').select({
  filterByFormula: `{email} = '${email}'`
}).firstPage();

const isValid = await bcrypt.compare(password, user.password_hash);
if (isValid) {
  const token = jwt.sign(
    { userId: user.id, email: user.email },
    process.env.JWT_SECRET,
    { expiresIn: '7d' }
  );
  res.json({ token });
}

// Middleware de protection
const verifyToken = (req, res, next) => {
  const token = req.headers['authorization'];
  if (!token) return res.status(401).json({ error: 'No token' });
  
  jwt.verify(token, process.env.JWT_SECRET, (err, decoded) => {
    if (err) return res.status(403).json({ error: 'Invalid token' });
    req.userId = decoded.userId;
    next();
  });
};
```

**Stockage :**
- Tokens JWT côté client (localStorage ou cookies httpOnly)
- User data dans Airtable (`Users.email` + `Users.password_hash`)

**Sécurité :**
- ✅ Passwords hashés (bcrypt, 10 rounds)
- ✅ Tokens expiration 7 jours
- ✅ HTTPS (SSL Replit)
- ✅ Rate limiting (anti brute-force)

---

## 🔷 4. Base de données (Airtable)

Voir page dédiée : [[Base-Airtable]]

**2 tables principales :**
- `Users` (utilisateurs)
- `Invoices` (factures)

---

## 🔷 5. Paiements (Stripe )

Voir page dédiée : [[Integration-Stripe]]

**Plans :**
- Gratuit : 1 facture/mois
- Starter (29€/mois) : 10 factures + export UBL + email
- Pro (99€/mois) : Illimité + API

---

## 🔷 6. Emails (SendGrid)

**Types d'emails :**
- Bienvenue (inscription)
- Confirmation upload facture
- Notification comptable (avec UBL/XML en PJ)
- Relance abonnement
- Facture mensuelle

**Automatisation :** Via n8n (webhooks)

---

## 🔷 7. Automatisation (n8n)

**Workflows principaux :**

1. **Nouveau paiement Stripe** → Mise à jour Airtable → Email bienvenue
2. **Upload facture** → Vérification → Email confirmation
3. **Conversion UBL** → Envoi comptable → Log Airtable
4. **Abonnement annulé** → Mise à jour statut → Email notification

---

## 🔐 Sécurité

- ✅ HTTPS (SSL automatique Replit)
- ✅ Authentification JWT
- ✅ Variables d'environnement (secrets Replit)
- ✅ Validation côté serveur
- ✅ Rate limiting (anti-spam)

---

## 📦 Déploiement

**Environnement :** Replit Always-On  
**CI/CD :** Automatique (push GitHub → Replit)  
**Monitoring :** Logs Replit + n8n

---

## 🔗 Pages liées

- [[Integration-Stripe]]
- [[Base-Airtable]]
- [[Roadmap-Technique]]