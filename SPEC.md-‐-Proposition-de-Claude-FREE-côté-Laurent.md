# SPEC.md — Agent d'aide à l'intégration d'un nouveau collaborateur

## Le problème

Préparer l'arrivée d'un nouveau collaborateur mobilise plusieurs actions dispersées entre plusieurs outils : ticket RH, message d'accueil, dossier employé, documents d'intégration, événement d'agenda. Ces tâches sont souvent oubliées, dupliquées ou mal coordonnées entre les personnes impliquées (manager, RH, IT). Nous construisons un agent qui transforme une intention exprimée en langage naturel en un plan d'actions concrètes sur des outils réels (tracker, base de données, messagerie, générateur de documents, calendrier). Chaque action du plan est soumise individuellement à validation humaine avant toute exécution : rien ne s'exécute sans accord explicite. Toute action exécutée est journalisée, horodatée et annulable, pour garder un contrôle total et une traçabilité complète du processus.

## User stories

1. **En tant que manager**, je décris en une phrase l'arrivée d'un nouveau collaborateur et j'obtiens un plan d'actions détaillé, affiché avant toute exécution.
2. **En tant que manager**, j'approuve ou je refuse chaque action du plan individuellement, et seules les actions approuvées sont exécutées.
3. **En tant que manager**, je consulte le journal d'audit de toutes les actions exécutées et je peux annuler la dernière action si besoin.

## Hors scope

- Reconnaissance d'intentions hors du domaine "arrivée d'un collaborateur" (pas d'agent généraliste capable de traiter n'importe quelle demande)
- Envoi réel d'emails vers de vraies adresses (Gmail, Outlook...) — remplacé par un service de messagerie local simulé et documenté (dossier `mailbox/`)
- Vraie intégration calendrier avec OAuth (Google Calendar, Outlook API) — remplacée par la génération de fichiers `.ics` standards, importables manuellement dans un vrai calendrier
- Authentification, gestion multi-utilisateurs et droits d'accès différenciés
- Modification d'un plan déjà partiellement exécuté (seule une re-planification complète après refus est supportée)
- Annulation en cascade de plusieurs actions (seule la dernière action exécutée est annulable au palier 4)
- Support d'autres langues que le français pour la compréhension d'intention
- Déploiement en ligne public / hébergement (démonstration en local uniquement pendant la soutenance)
- Génération de contenu juridique ou contractuel réel (contrat de travail, NDA) — les documents générés sont des gabarits factices, non opposables
- Gestion réelle de la paie, des accès systèmes (Active Directory, badges) ou du matériel physique
