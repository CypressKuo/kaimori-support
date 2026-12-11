# Kaimori — Politique de confidentialité

[English](./PRIVACY_POLICY.md) | [繁體中文](./PRIVACY_POLICY.zh-TW.md) | [日本語](./PRIVACY_POLICY.ja.md) | [한국어](./PRIVACY_POLICY.ko.md) | [Español](./PRIVACY_POLICY.es.md) | [Português (Brasil)](./PRIVACY_POLICY.pt-BR.md) | [Deutsch](./PRIVACY_POLICY.de.md) | **Français**

**Dernière mise à jour :** 2026-12-08

---

## Vos données n'appartiennent qu'à vous

**Kaimori** repose sur une architecture **Local-First** (priorité au stockage local). Nous respectons votre vie privée et concevons notre application autour de la minimisation des données, de l'absence totale de suivi et de l'absence de publicité.

### 1. Mode strictement local (sans connexion)
- Si vous ne vous connectez pas, l'ensemble des catégories, noms de produits, marques, photos, évaluations, notes, historiques de prix et articles de liste de courses (y compris les notes de source et liens de référence) que vous créez dans Kaimori restent **exclusivement sur votre appareil** et ne sont jamais transmis à des serveurs externes.

### 2. Connexion facultative et synchronisation cloud (Kaimori Pro)
- **Informations de compte (minimisation des données) :** Si vous choisissez de vous connecter avec Apple ou Google, nous stockons uniquement votre identifiant utilisateur (User ID) et votre adresse e-mail facultative (la fonctionnalité « Masquer mon adresse e-mail » d'Apple est prise en charge) dans Google Firebase. Nous **ne collectons ni ne stockons** votre nom réel dans notre base de données.
- **Synchronisation cloud multi-appareils :** Lorsque vous êtes connecté et abonné à **Kaimori Pro**, vos catégories, fiches produits, historiques de prix, articles de liste de courses (y compris notes de source et URL de référence) et miniatures compressées sont synchronisés via des connexions chiffrées vers votre espace isolé Google Firebase (Cloud Firestore et Cloud Storage), exclusivement pour votre propre accès multi-appareils et votre sauvegarde.
- **Vérification d'abonnement :** Lors de la souscription ou de la restauration d'un abonnement, les reçus de transaction de la boutique sont vérifiés côté serveur afin de confirmer votre statut Kaimori Pro et votre quota mensuel de crédits IA.

### 3. Saisie intelligente par IA et importation par partage facultatives (emballages, tickets de caisse, liens et captures d'écran)
- **Pré-vérification sur l'appareil et extraction de métadonnées :** Lorsque vous déclenchez explicitement un scan IA ou une importation par partage, les images sont d'abord analysées hors ligne sur votre appareil pour vérifier leur netteté et les caractéristiques de ticket de caisse. Pour les liens de produits partagés, le titre et la description publics de la page web sont récupérés directement depuis votre appareil (sans collecte côté serveur).
- **Reconnaissance cloud sans entraînement de modèle :** Uniquement après que vous avez explicitement déclenché la reconnaissance par IA et passé la pré-vérification, l'image compressée et/ou le texte partagé, le titre/la description de la page web ainsi que l'URL de référence sont transmis de manière sécurisée à Google Cloud Vertex AI (Gemini) pour extraire le nom du produit, la marque, la catégorie, le prix, la note de source ou les lignes du ticket de caisse. **Vos images et contenus partagés sont utilisés exclusivement pour renvoyer les résultats de reconnaissance et ne sont jamais utilisés pour entraîner des modèles d'IA.**
- **Journal des crédits IA et prévention des abus :** Afin de maintenir un solde exact de crédits IA et de prévenir les abus, le serveur conserve sous votre compte un journal de crédits accessible en lecture seule par vous seul (supprimé lors de la suppression de votre compte) ainsi que des journaux système anonymisés (ne contenant aucun détail produit, photo ni donnée personnelle) pendant une durée limitée (30 jours). Pour empêcher l'utilisation répétée de l'essai gratuit unique, un hachage cryptographique irréversible (ne contenant aucune donnée personnelle récupérable) est enregistré lors de son attribution.

### 4. Aucun suivi, aucun SDK publicitaire, aucune vente de données
- Kaimori **ne vous suit pas** à travers d'autres applications ou sites web (Tracking = Non) et **n'inclut aucun** SDK publicitaire tiers ni outil de suivi comportemental.
- Nous ne vendons ni ne louons jamais vos données personnelles ou vos historiques d'achats à des tiers.

### 5. Autorisations de l'appareil
- **Appareil photo et photothèque (facultatif) :** Utilisés uniquement lorsque vous prenez ou sélectionnez des miniatures de produits ou lancez un scan IA d'emballage ou de ticket de caisse.
- **Notifications locales (facultatif) :** Utilisées uniquement lorsque vous activez l'option « Rappel d'avis en attente après 3 jours », programmée localement sans serveur de notifications push externe.
- **Exportation et importation de fichiers (facultatif) :** Lors de l'exportation ou de l'importation de sauvegardes JSON, les fichiers sont gérés directement via l'interface système Fichiers sous votre contrôle.

### 6. Suppression du compte et des données
- Vous pouvez supprimer définitivement votre compte ainsi que toutes les catégories, produits, historiques de prix, articles de liste de courses, entrées du journal de crédits et photos stockés dans le cloud à tout moment depuis l'application via **Menu et réglages → Gestion du compte → Supprimer le compte et les données cloud**, tout en choisissant de conserver ou d'effacer vos données locales sur l'appareil.

### 7. Nous contacter
Si vous avez des questions concernant la présente Politique de confidentialité, veuillez nous contacter via [Kaimori Support Issues](https://github.com/CypressKuo/kaimori-support/issues).
