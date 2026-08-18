# SPEC.md — LE BRAS : Agent d'onboarding avec validation humaine

## Le problème (5 lignes)

Préparer l'arrivée d'un nouveau collaborateur demande d'enchaîner plusieurs actions manuelles dans des outils différents (tracker, base RH, messagerie, documents), ce qui est répétitif et source d'oubli. Un agent pourrait le faire à partir d'une seule intention en langage naturel, mais aucune action à effet de bord réel ne doit partir sans validation explicite de l'utilisateur, action par action. L'agent construit un plan, l'affiche, exécute uniquement ce qui est approuvé, et journalise tout de façon annulable. L'enjeu technique n'est pas l'IA générative en elle-même, mais la fiabilité de l'exécution : idempotence, traçabilité, réversibilité.

## User stories (3 max)

1. **En tant que manager**, je veux décrire l'arrivée d'un stagiaire en langage naturel et recevoir un plan d'actions concret, afin de ne pas avoir à utiliser 4 outils différents à la main.
2. **En tant que manager**, je veux approuver ou refuser chaque action individuellement avant toute exécution, afin de garder le contrôle sur les effets de bord réels (création de ticket, écriture en base, envoi de message, génération de document).
3. **En tant que manager**, je veux consulter un journal d'audit des actions exécutées et pouvoir annuler la dernière, afin de corriger une erreur sans tout recommencer.

## Hors scope (au moins 5 items)

1. Pas de vrai envoi d'email — un mock qui écrit dans un dossier local est utilisé, pour ne jamais risquer d'envoyer un message réel pendant les tests ou la démo. *(candidat carte bonus « non argumenté »)*
2. Pas de création de compte système/OS réel — uniquement une fiche employé en base locale, aucune interaction avec un vrai annuaire ou serveur.
3. Pas de gestion multi-utilisateurs ni de permissions fines sur qui a le droit d'approuver — un seul rôle "manager" pour toute la démo.
4. Pas de re-planification automatique après un refus — si une action est refusée, l'agent ne propose pas de plan B (peut devenir un bonus si le temps le permet).
5. Pas de connecteur externe réel (pas de vraie API Jira/Google Calendar) — tracker et calendrier restent mockés ou en base locale, documenté comme tel.
6. Pas de traduction / support multilingue de l'interface.
7. Pas d'authentification utilisateur (login/mot de passe) — l'agent tourne en environnement de démo à un seul utilisateur.

## Architecture

Voir le schéma joint (diagramme + éventuelle photo de tableau blanc).

Flux : **Utilisateur → Agent (planificateur) → Interface d'approbation → Agent (exécuteur) → 4 outils à effet de bord → Journal d'audit**.

- **Front** : interface d'approbation (liste des actions proposées, boutons approuver/refuser par action, vue du journal d'audit).
- **Back / Agent** : un module planificateur (intention → liste d'actions typées) et un module exécuteur (actions approuvées → appels aux tools, idempotents).
- **Outils** : 4 tools à effet de bord (voir tableau ci-dessous), chacun avec vérification d'idempotence avant écriture.
- **Stockage** : base locale (SQLite ou JSON) pour la fiche employé, le tracker mocké, et le journal d'audit.

## Liste des outils

| Nom | Signature typée | Effet de bord |
|---|---|---|
| `create_onboarding_issue` | `create_onboarding_issue(employee_name: str, role: str, start_date: date) -> IssueID` | Oui — écriture tracker |
| `create_employee_record` | `create_employee_record(name: str, role: str, start_date: date, manager: str, intention_id: str) -> EmployeeID` | Oui — écriture DB (idempotent sur `intention_id`) |
| `send_welcome_message` | `send_welcome_message(team_channel: str, employee_id: EmployeeID, message: str) -> MessageID` | Oui — écriture mailbox mockée (fichier) |
| `generate_handbook` | `generate_handbook(employee_id: EmployeeID, role: str) -> FilePath` | Oui — écriture disque |
| `list_audit_log` | `list_audit_log(limit: int = 50) -> list[AuditEntry]` | Non — lecture seule |
| `cancel_action` | `cancel_action(audit_id: AuditID) -> bool` | Oui — annulation/suppression |

## Happy path de la démo finale (6 étapes)

1. L'utilisateur saisit : *« Prépare l'arrivée de Léa, dev backend, lundi prochain »*.
2. L'agent affiche un plan de 4 actions (issue, fiche employé, message équipe, livret d'accueil), chacune en attente de décision.
3. L'utilisateur approuve 3 actions et refuse l'envoi du message équipe (« l'équipe est déjà au courant »).
4. L'agent exécute uniquement les 3 actions approuvées, dans l'ordre (fiche employé en premier, car les autres actions référencent son ID).
5. L'agent affiche le journal d'audit avec le statut de chaque action (exécutée / refusée) et un horodatage.
6. L'utilisateur annule la génération du livret d'accueil ; l'agent le supprime et journalise l'annulation.

## Partage du travail

*(à remplir avec ton binôme — exemple de répartition à adapter)*

- **Personne A** : cœur de l'agent — planificateur (intention → plan), exécuteur, gestion de l'idempotence, journal d'audit et logique d'annulation.
- **Personne B** : interface d'approbation, implémentation des 4 tools mockés (tracker, DB, mailbox, document), script de démo et jeu de données de test.
- Point de synchronisation prévu à chaque fin de palier pour vérifier l'intégration des deux parties.
