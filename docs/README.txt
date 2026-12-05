PARADISE STOCK 1.0

Version de stabilisation locale.
- Conservation de la base IndexedDB paradise-stock et des magasins existants.
- Sauvegarde JSON versionnée et restauration avec vérification structurelle préalable.
- Téléchargement d’une sauvegarde de sécurité avant toute restauration.
- Contrôles locaux en lecture seule : identifiants, stocks, références, commandes, inventaires et catégories.
- Cache PWA renouvelé pour forcer le chargement des fichiers 1.0.

Installation : remplacer le contenu du dossier PARADISE_STOCK dans GitHub par les fichiers de cette archive, commit sur main, attendre Cloudflare Pages puis recharger l’application.

Important : les données restent sur l’appareil et ne sont pas synchronisées. Exporter régulièrement une sauvegarde JSON. Les tests de cohérence sont des contrôles de données, pas une certification complète de toutes les opérations. Tester d’abord avec des données fictives.

Version 1.2 : gestion de l'arborescence catégories/sous-catégories, sélection par cases à cocher dans les fiches produits, inventaires regroupés par catégorie et sous-catégorie. Arborescence enregistrée localement et incluse dans les sauvegardes JSON.

Module Checklists 1.2 : modèles par poste et emplacement, sélection individuelle, responsable unique, suivi des tâches, réattribution et clôture.
