# 💳 Intégration Stripe — Peppol Light

## 🎯 Objectif

Permettre aux utilisateurs de s'abonner aux plans **Starter (29€/mois)** ou **Pro (99€/mois)** via Stripe Checkout, avec gestion automatique des webhooks.

---

## 💰 Modèle de Tarification

| Plan | Prix | Factures/mois | Fonctionnalités |
|------|------|---------------|-----------------|
| **Gratuit** | 0€ | 1 | Checker conformité uniquement |
| **Starter** | 29€/mois | 10 | ✅ Export UBL/XML<br>✅ Email comptable auto<br>✅ Support email |
| **Pro** | 99€/mois | Illimité | ✅ Tout Starter<br>✅ API access<br>✅ Dashboard avancé<br>✅ Support prioritaire |

---

## 🔧 Configuration Stripe

### 1. Créer les produits

**Dans le Dashboard Stripe :**

1. **Produit 1 : Peppol Light Starter**
   - Prix : 29€/mois
   - Récurrent : Mensuel
   - ID Prix : `price_starter_xxx` (à noter)

2. **Produit 2 : Peppol Light Pro**
   - Prix : 99€/mois
   - Récurrent : Mensuel
   - ID Prix : `price_pro_xxx` (à noter)

### 2. Clés API

**Variables à stocker dans Replit :**
```
STRIPE_PUBLIC_KEY=pk_live_xxx
STRIPE_SECRET_KEY=sk_live_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx
```

---

## 🔗 Compte Stripe Personnel

**Peppol Light utilise un compte Stripe direct sous la structure légale de Jean Louis Kinndjock.**

**Configuration :**
1. Créer un compte Stripe Business
2. Vérifier l'identité (KYC)
3. Ajouter les informations bancaires
4. Activer les paiements en EUR
5. Configurer les webhooks vers Replit

**Temps d'activation :** 24-48h après soumission documents
---

## 💻 Code Backend

### Endpoint : Créer une session de paiement
```javascript
// Route : POST /api/checkout/create-session
const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

app.post('/api/checkout/create-session', async (req, res) => {
  const { priceId, userEmail } = req.body;
  
  try {
    const session = await stripe.checkout.sessions.create({
      mode: 'subscription',
      line_items: [{
        price: priceId, // price_starter_xxx ou price_pro_xxx
        quantity: 1,
      }],
      customer_email: userEmail,
      success_url: 'https://peppollight.com/success',
      cancel_url: 'https://peppollight.com/pricing',
      metadata: {
        user_email: userEmail
      }
    });
    
    res.json({ url: session.url });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});
```

### Endpoint : Webhooks Stripe
```javascript
// Route : POST /api/webhooks/stripe
app.post('/api/webhooks/stripe', 
  express.raw({ type: 'application/json' }),
  async (req, res) => {
    const sig = req.headers['stripe-signature'];
    let event;
    
    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        sig,
        process.env.STRIPE_WEBHOOK_SECRET
      );
    } catch (err) {
      return res.status(400).send(`Webhook Error: ${err.message}`);
    }
    
    // Traiter l'événement
    switch (event.type) {
      case 'checkout.session.completed':
        // Activer l'abonnement dans Airtable
        await activateSubscription(event.data.object);
        break;
      case 'customer.subscription.deleted':
        // Désactiver l'abonnement
        await deactivateSubscription(event.data.object);
        break;
    }
    
    res.json({ received: true });
  }
);
```

---

## 🔄 Automatisation n8n

**Workflow 1 : Nouveau paiement**
```
Webhook Stripe (checkout.session.completed)
    ↓
Extraire email & plan
    ↓
Mettre à jour Airtable (Users.plan = "starter" ou "pro")
    ↓
Envoyer email bienvenue via SendGrid
```

**Workflow 2 : Abonnement annulé**
```
Webhook Stripe (customer.subscription.deleted)
    ↓
Extraire email
    ↓
Mettre à jour Airtable (Users.plan = "free")
    ↓
Envoyer email notification via SendGrid
```

---

## 📧 Emails automatiques (SendGrid)

**Déclencheurs :**

| Événement Stripe | Email envoyé |
|------------------|--------------|
| `checkout.session.completed` | Email de bienvenue + facture |
| `invoice.payment_succeeded` | Confirmation paiement mensuel |
| `customer.subscription.deleted` | Confirmation annulation |
| `invoice.payment_failed` | Relance paiement échoué |

---

## 🧪 Tests

### Mode Test Stripe

**Cartes de test :**
```
Succès : 4242 4242 4242 4242
Échec : 4000 0000 0000 0002
3D Secure : 4000 0025 0000 3155
```

**Date :** 12/30  
**CVC :** 123

### URL Webhook Test
```
https://peppollight.replit.app/api/webhooks/stripe
```

---

## 📊 Suivi

**Métriques à suivre :**
- Nombre d'abonnements actifs (Starter/Pro)
- MRR (Monthly Recurring Revenue)
- Taux de conversion (gratuit → payant)
- Taux de churn (annulations)

**Dashboard :** Airtable + Stripe Dashboard

---

## 🔗 Pages liées

- [[Architecture-Technique]]
- [[Base-Airtable]]
- [[Roadmap-Technique]]