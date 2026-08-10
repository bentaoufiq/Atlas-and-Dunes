# Conception de la Landing Page de Précommande & Système de Dépôt

Ce document détaille la structure, le contenu rédactionnel (en français) de la landing page de précommande pour le "Module", ainsi que l'infrastructure technique requise pour gérer le dépôt remboursable de 25 $ et les seuils de validation du projet.

---

## PARTIE 1 : STRUCTURE & CONTENU DE LA LANDING PAGE

La landing page doit allier l'esthétique épurée du luxe marocain (inspire d'Aman et Four Seasons) avec l'efficacité de conversion d'un site e-commerce direct-to-consumer (DTC) moderne.

### 1. Palette de Couleurs & Design Visuel
* **Fond principal :** #121212 (Noir profond) pour un aspect premium, luxe de nuit, mettant en valeur les photos du cuir.
* **Touches et accents :** #D9B382 (Or Sable) pour les boutons de commande principaux et les titres importants, #B65A3A (Terracotta) pour les badges de statut ou détails.
* **Typographies :** Playfair Display (élégante et éditoriale pour les grands titres) et Inter/Open Sans (sobre et ultra-lisible pour les descriptions).

### 2. Séquence de Sections (Arborescence)

#### Section 1 : Hero Section (La Découverte Immersive)
* **Visuel de fond :** Vidéo d'ambiance en boucle (sans son) montrant le "Module" en cours d'utilisation dans les rues de Marrakech ou Montréal, puis la transformation rapide (porte-cartes ➔ crossbody).
* **Grand Titre (H1) :** Un porte-cartes. Trois façons de le porter. Fait main au Maroc.
* **Sous-titre :** Découvrez **Le Module** par Atlas & Dunes. L'alliance de l'artisanat d'art et du design convertible. Conçu en cuir pleine fleur à tannage végétal.
* **Bouton d'Appel à l'Action (CTA) :** Réserver mon Module (Dépôt de 25 $)
* **Texte rassurant sous le bouton :** *Dépôt de 25 $ CA entièrement remboursable à tout moment. Quantités limitées pour la première série.*

#### Section 2 : La Promesse Modulaire (Comment ça marche ?)
* **Titre (H2) :** Une flexibilité totale, sans compromis.
* **Mise en page :** Grille de 3 colonnes avec des icônes minimalistes en or sable et des rendus de haute qualité :
  1. **Mode 1 : Le Porte-Cartes & Téléphone.** Fin et compact, il se glisse dans votre poche ou s'emporte à la main avec vos cartes essentielles et votre smartphone.
  2. **Mode 2 : Le Crossbody Chic.** Enclipsez la bandoulière en cuir assortie ou l'une de nos sangles ethniques pour le porter à l'épaule, tout en gardant les mains libres.
  3. **Mode 3 : Le Sac-Ceinture (Belt Bag).** Glissez-le sur votre ceinture ou portez-le à la taille pour un style résolument moderne, idéal pour voyager léger.

#### Section 3 : L'Histoire & L'Artisanat (Le Storytelling de Niche)
* **Titre (H2) :** Des tanneries de Fès aux ruelles de Marrakech.
* **Contenu :** Photos chaleureuses de cuir tanné à la main, de l'atelier de couture et des artisans à l'œuvre.
* **Texte :** *Chaque pièce est unique. Nous collaborons directement avec de petits ateliers familiaux au Maroc pour préserver un savoir-faire ancestral. Notre cuir de vachette pleine fleur est issu d'un tannage végétal écoresponsable, garantissant une patine dorée et unique qui s'embellit au fil du temps et de vos voyages.*

#### Section 4 : Le Configurateur de Demain (La Signature IA)
* **Titre (H2) :** Créez une pièce qui vous ressemble.
* **Contenu :** Un mock-up visuel épuré du futur configurateur graphique. L'utilisateur voit qu'il pourra personnaliser :
  * Le type et la couleur du cuir (Noir, Terracotta, Camel, Bleu Majorelle).
  * Le style de sangle (Cuir fin, Sangle jacquard tissée main, Corde saharienne).
  * L'embossage à chaud de ses initiales.
* **Bouton secondaire :** Essayer le configurateur virtuel

#### Section 5 : Offre Spéciale de Précommande & Tarification
* **Titre (H2) :** Rejoignez la Phase 0.
* **Mise en page :** Tableau de prix comparatif clair mettant en avant le privilège d'être un "Early Adopter" :
  * **Prix de Lancement estimé :** 145 $ CA (Module seul) / 245 $ CA (Kit complet avec 2 sangles interchangeables).
  * **Prix de Vente Régulier post-lancement :** 180 $ CA (Module seul) / 280 $ CA (Kit complet).
  * **L'offre de précommande aujourd'hui :** Vous versez un dépôt remboursable de 25 $ aujourd'hui. Ce dépôt garantit votre place dans la première série limitée (limitée à 100 exemplaires) et vous donne droit à 20% de réduction immédiate à la livraison.

#### Section 6 : FAQ (Foire Aux Questions)
* **Q : Pourquoi un dépôt de 25 $ ?**
  * *R : Cela nous permet de valider la demande réelle avant de lancer la production auprès de nos artisans au Maroc, évitant ainsi le sur-stockage et garantissant une rémunération juste et planifiée pour nos ateliers partenaires.*
* **Q : Le dépôt est-il vraiment remboursable ?**
  * *R : Oui, absolument. Si vous changez d'avis avant l'envoi du produit, un simple e-mail suffit et nous vous remboursons vos 25 $ instantanément, sans poser de questions.*
* **Q : Quand recevrai-je mon Module ?**
  * *R : Dès que le seuil de 100 précommandes est atteint, nous lançons la production. Le délai estimé de fabrication et de livraison est de 8 à 10 semaines.*

---

## PARTIE 2 : INFRASTRUCTURE TECHNIQUE & SYSTÈME DE DÉPÔT

Pour récolter les dépôts de 25 $ de manière sécurisée et professionnelle, nous recommandons l'écosystème suivant :

### 1. Stack Technique Recommandée
* **Hébergement & CMS :** **Shopify** (idéal pour la transition future en boutique e-commerce complète) ou une landing page sur **Framer** connectée à Stripe.
* **Application de Précommande (si Shopify) :** **Bevy Commerce**, **PreOrder Me** ou **Crowdfunder**. Ces applications gèrent nativement les acomptes (partial payments) et l'autorisation de prélèvement du solde plus tard.
* **Processeur de Paiement :** **Stripe** ou **Shopify Payments**, garantissant la conformité PCI-DSS et facilitant le processus de remboursement en un clic.

### 2. Logique et Gestion de Base de Données (Airtable & n8n)
Dès qu'un client effectue son dépôt de 25 $, un webhook se déclenche pour automatiser le suivi :
1. **Trigger :** Nouveau paiement réussi sur Stripe (ou commande Shopify créée).
2. **Action n8n 1 (HubSpot CRM) :**
   * Création ou mise à jour du contact avec le tag `Precommande_Module`.
   * Création d'une opportunité (Deal) dans le pipeline au stade "Dépôt Payé - Phase Validation".
3. **Action n8n 2 (Airtable) :**
   * Ajout de la ligne dans une table `Précommandes` (Nom, Prénom, E-mail, Date, Choix de Couleur initial, Statut du Dépôt : *Actif*).
4. **Action n8n 3 (Communication) :**
   * Envoi d'un e-mail de confirmation ultra-personnalisé et chaleureux via Gmail/Hubspot, expliquant le statut de la production et le compteur de précommandes restant.

### 3. Seuils de Validation & Scénarios (Go / No-Go)
Nous fixons la période de précommande à **30 jours**.

| Volume de précommandes | Diagnostic | Décision opérationnelle |
| :--- | :--- | :--- |
| **Moins de 25 précommandes** | Intérêt insuffisant ou mauvais ciblage marketing. | **NO-GO :** Remboursement immédiat et intégral de tous les dépôts de 25 $ via Stripe. Pivot du produit ou fin de la phase de test. |
| **Entre 25 et 99 précommandes** | Intérêt modéré. Le produit plaît mais la notoriété est encore faible. | **PROLONGATION :** On prolonge la campagne de 2 semaines supplémentaires, on ajuste le ciblage des Ads TikTok et on contacte les clients indécis pour comprendre leurs freins. |
| **100 précommandes et plus** | **Validation validée (GO).** Signal fort du marché nord-américain. | **GO :** Déclenchement de la production de la série pilote auprès de l'atelier marocain sélectionné. Notification par e-mail aux clients avec le planning détaillé. |
