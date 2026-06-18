# Brief de Développement Technique - Atlas & Dunes

**Destinataire :** Équipe de Développement / Antigravity
**Projet :** Système complet de vente et d'exploitation (Phase 1, 2 & 3)
**Date :** 31 Mai 2026

---

## 1. Vision du Projet
Atlas & Dunes est une agence de voyage de luxe spécialisée dans le Maroc. L'objectif est de déployer un système automatisé à 80% permettant de gérer le flux client de l'acquisition à l'exploitation logistique sans friction manuelle majeure.

## 2. Stack Technique Imposée
- **Frontend :** Framer (pour le SEO et la rapidité d'édition).
- **Formulaires :** Tally Forms.
- **Paiements :** Stripe.
- **CRM :** HubSpot (Version gratuite).
- **Automation :** n8n (Orchestrateur central).
- **Base de Données Opérationnelle :** Airtable.
- **Communication :** Google Workspace (Gmail), WhatsApp Business API.
- **Signature :** PandaDoc ou DocuSign.

---

## 3. Architecture des Données (Airtable)
Le développeur doit configurer une base Airtable avec les tables suivantes :
- **Chauffeurs :** Nom, Tel, Type véhicule, Localisation, Disponibilité, Tarif.
- **Hôtels :** Nom, Ville, Catégorie (Standard/Luxe), Tarif négocié, Commission.
- **Camps Désert :** Nom, Localisation, Capacité, Prix/personne.
- **Guides :** Nom, Langues, Spécialité, Tarif.
- **Circuits :** Nom, Durée, Itinéraire (Long Text), Prix de base, Liens vers Hôtels/Chauffeurs.

---

## 4. Workflows d'Automatisation (n8n)
Trois workflows critiques sont à implémenter :

### WF1 : Capture de Leads
*Trigger :* Webhook Tally Forms.
*Actions :*
1. Créer/Mettre à jour contact dans HubSpot.
2. Créer une opportunité (Deal) dans le pipeline HubSpot.
3. Envoyer email de confirmation automatique via Gmail.

### WF2 : Confirmation de Réservation
*Trigger :* Webhook Stripe (Paiement réussi).
*Actions :*
1. Passer le Deal HubSpot en "Closed Won".
2. Créer un dossier client dans Google Drive.
3. Envoyer une notification WhatsApp au partenaire au Maroc.
4. Ajouter l'événement dans Google Calendar.

### WF3 : Marketing IA
*Trigger :* Chron (Quotidien).
*Actions :*
1. Recherche de tendances via OpenAI.
2. Génération de scripts de contenu (Reels/TikTok).
3. Programmation via API Metricool/Buffer.

---

## 5. Brief Site Web (Framer)
- **Style :** Luxe discret, éditorial (Inspiration : Aman, Four Seasons).
- **Palette :** #121212 (Noir), #D9B382 (Or Sable), #B65A3A (Terracotta).
- **Structure :**
  - Home (Hero avec vidéo immersive).
  - Catalogue de Circuits (Intégré via CMS Framer).
  - Page "About" et "Contact".
  - Bouton WhatsApp flottant.
- **Conversion :** Intégration native des formulaires Tally.

---

## 6. Logique Tarifaire (CMS)
Les circuits doivent être affichés avec trois paliers de prix (Essentials, Signature, Prestige) calculés sur une marge brute cible de 45-55%.

---

## 7. Livrables Attendus
1. Instance n8n configurée avec les 3 workflows fonctionnels.
2. Base Airtable structurée avec données de test.
3. Pipeline HubSpot configuré.
4. Site Framer publié et lié aux automations.
5. Documentation de passation technique.
