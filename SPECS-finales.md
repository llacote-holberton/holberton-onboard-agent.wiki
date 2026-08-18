# SPEC.md — Agent d'aide à l'intégration d'un nouveau collaborateur

## Le problème

Préparer l'arrivée d'un nouveau collaborateur mobilise plusieurs actions dispersées entre plusieurs outils : ticket RH, message d'accueil, dossier employé, documents d'intégration, événement d'agenda. Ces tâches sont souvent oubliées, dupliquées ou mal coordonnées entre les personnes impliquées (manager, RH, IT). Nous construisons un agent qui transforme une intention exprimée en langage naturel en un plan d'actions concrètes sur des outils réels (tracker, base de données, messagerie, générateur de documents, calendrier). Chaque action du plan est soumise individuellement à validation humaine avant toute exécution : rien ne s'exécute sans accord explicite. Toute action exécutée est journalisée, horodatée et annulable, pour garder un contrôle total et une traçabilité complète du processus.

## User stories

1. **En tant que manager**, je décris en une phrase l'arrivée d'un nouveau collaborateur et j'obtiens un plan d'actions détaillé, affiché avant toute exécution, plutôt que de devoir penser moi-même à chaque outil à mettre à jour..
2. **En tant que manager**, j'approuve ou je refuse chaque action du plan individuellement, et seules les actions approuvées sont exécutées.
3. **En tant que manager**, je peux consulter le journal d'audit de toutes les actions (proposées, approuvées, refusées, exécutées, annulées) et annuler la dernière action exécutée si nécessaire.

## Hors scope

- Reconnaissance d'intentions hors du domaine "arrivée d'un collaborateur" (pas d'agent généraliste capable de traiter n'importe quelle demande)
- Envoi réel d'emails vers de vraies adresses (Gmail, Outlook...) — remplacé par un service de messagerie local simulé et documenté (dossier `mailbox/`)
- Vraie intégration calendrier avec OAuth (Google Calendar, Outlook API) — remplacée par la génération de fichiers `.ics` standards, importables manuellement dans un vrai calendrier
- Authentification, gestion multi-utilisateurs et droits d'accès différenciés
- Modification d'un plan déjà partiellement exécuté (seule une re-planification complète après refus est supportée)
- Annulation en cascade de plusieurs actions (seule la dernière action exécutée est annulable au palier 4)
- Support d'autres langues que le français pour la compréhension d'intention
- Déploiement en ligne public / hébergement (démonstration en local uniquement pendant la soutenance)
- Interface mobile ou accès distant sécurisé (l'application est prévue pour un usage local/démo via docker-compose, pas pour un déploiement en production exposé sur Internet).
- Gestion des conflits concurrents (deux managers qui soumettent des intentions en même temps sur le même collaborateur).

## Schéma d'architecture

<img width="1580" height="950" alt="architecture" src="https://github.com/user-attachments/assets/fe44fbe3-8be3-4bcf-a619-b5bf5d7629f3" />

# Outils de l'agent

Deux catégories : les **tools exposés au LLM** (ceux que l'agent peut choisir d'inclure dans un plan), et les **outils internes** (utilisés par le backend pour orchestrer, mais jamais proposés au LLM comme actions du plan).

Les types `IssueRef`, `EmployeeRef`, `MessageRef`, `DocumentRef`, `EventRef` sont de simples objets (dataclass/Pydantic) contenant a minima un identifiant et les métadonnées nécessaires à l'annulation (ex. `IssueRef.number`, `DocumentRef.file_path`).

## Tools exposés au LLM (function-calling)

| # | Nom | Signature typée | Effet de bord |
|---|---|---|---|
| 1 | `create_onboarding_issue` | `create_onboarding_issue(employee_name: str, start_date: date, checklist: list[str]) -> IssueRef` | **Oui** — crée une issue sur GitHub Issues (API réelle) |
| 2 | `create_employee_record` | `create_employee_record(name: str, role: str, team: str, start_date: date) -> EmployeeRef` | **Oui** — insère une ligne en base SQLite |
| 3 | `send_welcome_message` | `send_welcome_message(recipient: str, employee_name: str, channel: Literal["team", "manager", "it"]) -> MessageRef` | **Oui** — envoie un e-mail SMTP réel vers MailHog |
| 4 | `generate_handbook` | `generate_handbook(employee_id: str, template: Literal["welcome_pack", "mission_letter"]) -> DocumentRef` | **Oui** — génère un fichier PDF sur le volume (Jinja2 + WeasyPrint) |
| 5 | `create_calendar_event` | `create_calendar_event(title: str, event_date: date, duration_minutes: int, attendees: list[str]) -> EventRef` | **Oui** — génère un fichier `.ics` sur le volume |

Chaque tool ci-dessus a une fonction de compensation associée (voir plus bas), appelée lors d'une annulation.

## Outils internes (non exposés au LLM)

| Nom | Signature typée | Effet de bord |
|---|---|---|
| `check_idempotency` | `check_idempotency(action_key: str) -> bool` | **Non** — lecture seule, vérifie si `action_key` existe déjà dans `AuditLog`/`Action` |
| `log_audit_event` | `log_audit_event(action_id: str, status: Literal["proposed", "approved", "refused", "executed", "undone"]) -> None` | **Oui** — écrit une entrée horodatée dans le journal d'audit |
| `execute_action` | `execute_action(action_id: str) -> ExecutionResult` | **Oui** (indirect) — dispatche vers le bon tool si non déjà exécuté (vérifie `check_idempotency` avant) |
| `undo_last_action` | `undo_last_action(action_id: str) -> bool` | **Oui** — appelle la fonction de compensation du dernier tool exécuté pour cette action |

## Fonctions de compensation (`undo`), une par tool

| Tool exécuté | Fonction de compensation | Signature | Effet de bord |
|---|---|---|---|
| `close_onboarding_issue` | `close_onboarding_issue` | `close_onboarding_issue(issue: IssueRef) -> bool` | **Oui** — ferme l'issue sur GitHub (ne la supprime pas, l'API GitHub ne permet pas la suppression d'issue) |
| `delete_employee_record` | `delete_employee_record` | `delete_employee_record(employee: EmployeeRef) -> bool` | **Oui** — supprime la ligne en base |
| `mark_message_undone` | `mark_message_undone` | `mark_message_undone(message: MessageRef) -> bool` | **Oui, partiel** — marque le message comme "annulé" dans l'audit ; ne peut pas rappeler un e-mail déjà envoyé à MailHog (limite documentée, cf. `SPEC.md`) |
| `remove_handbook` | `remove_handbook` | `remove_handbook(document: DocumentRef) -> bool` | **Oui** — supprime le fichier PDF du volume |
| `remove_calendar_event` | `remove_calendar_event` | `remove_calendar_event(event: EventRef) -> bool` | **Oui** — supprime le fichier `.ics` du volume |

> **Note** : `send_welcome_message` est volontairement écarté du scénario de démonstration d'annulation (`HAPPY_PATH.md`) car son "undo" ne peut être que partiel — c'est documenté ici plutôt que dissimulé.

## Partage du travail


- **Hugo** : cœur de l'agent — planificateur (intention → plan), exécuteur, gestion de l'idempotence, journal d'audit et logique d'annulation.
- **Laurent** : interface d'approbation, connexions Agent, génération requête, génération du PDF, intégration Github Issues, intégration MailHog.
- Ensemble : validation du docker compose (priorité), du contrat d'interface API (priorité), jeu de données de test
- Point de synchronisation prévu à chaque fin de palier pour vérifier l'intégration des deux parties.

# Happy path — démo finale (6 étapes)

À rejouer tel quel au palier 4 et en soutenance.

1. **Saisie de l'intention.** Le manager ouvre le frontend (Streamlit, `localhost:8501`) et saisit : *« On accueille Camille, nouvelle développeuse, elle arrive le 3 mars dans l'équipe Backend. »*, puis clique sur **Générer le plan**.

2. **Génération du plan.** Le frontend envoie le prompt au backend (`POST /plans`). L'agent/orchestrateur appelle le LLM (A déterminer) en mode tool-calling, qui retourne un plan structuré de 5 actions : créer l'issue GitHub, créer la fiche employé, envoyer le message d'accueil, générer le livret PDF, créer l'événement `.ics`. Le frontend affiche les 5 actions sous forme de cases à cocher, toutes pré-cochées.

3. **Validation sélective.** Le manager décoche l'action *« Envoyer le message d'accueil à l'équipe »* (« l'équipe est déjà prévenue en réunion ») et clique sur **Exécuter la sélection**.

4. **Exécution réelle.** Le backend exécute les 4 actions approuvées : l'issue apparaît réellement sur le repo GitHub de démo, la fiche employé est insérée en base SQLite, le PDF du livret d'accueil est généré et téléchargeable, le fichier `.ics` est créé. Chaque exécution est horodatée et journalisée avec sa clé d'idempotence. Le suivi d'exécution passe de `⏳ en attente` à `✅ exécutée` en direct.

5. **Consultation et annulation.** Le manager consulte le journal d'audit (4 actions exécutées, 1 refusée, chacune horodatée) puis clique sur **Annuler** en face de la génération du livret d'accueil.

6. **Preuve d'idempotence.** Le fichier PDF est supprimé, l'action passe au statut `annulée` dans le journal. Le manager ressaisit exactement la même intention initiale : le plan est régénéré à l'identique, mais lors de l'exécution, l'issue GitHub et la fiche employé déjà créées **ne sont pas dupliquées** (clé d'idempotence détectée, action journalisée comme *« déjà exécutée »*) — démontrant à la fois l'annulation et l'idempotence du système.


# Wireframe — interface (une seule page)

Écran unique : prompt de chat, plan sous forme de cases à cocher, bouton d'exécution avec suivi, et annulation, tout visible sans navigation.

```
┌────────────────────────────────────────────────────────────────────────┐
│  Agent d'onboarding                                                     │
├────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Décrivez l'arrivée du collaborateur                                    │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │ On accueille Camille, nouvelle développeuse, elle arrive le      │    │
│  │ 3 mars dans l'équipe Backend.                                    │    │
│  └────────────────────────────────────────────────────────────────┘    │
│                                                    [ Générer le plan ]  │
│                                                                          │
├────────────────────────────────────────────────────────────────────────┤
│  Plan proposé (5 actions)                                               │
│                                                                          │
│  [x]  Créer l'issue d'onboarding "Camille — Backend"      ⏳ en attente │
│  [x]  Créer la fiche employé (Camille, Backend, 03/03)    ⏳ en attente │
│  [ ]  Envoyer le message d'accueil à l'équipe             ⏳ en attente │
│  [x]  Générer le livret d'accueil (PDF)                   ⏳ en attente │
│  [x]  Créer l'événement calendrier "Journée d'intégration"⏳ en attente │
│                                                                          │
│  4 action(s) sélectionnée(s) sur 5                                      │
│                                              [ Exécuter la sélection ]  │
│                                                                          │
├────────────────────────────────────────────────────────────────────────┤
│  Suivi d'exécution                                                      │
│                                                                          │
│  [x]  Créer l'issue d'onboarding                 ✅ exécutée            │
│  [x]  Créer la fiche employé                     ✅ exécutée            │
│  [ ]  Envoyer le message d'accueil               ⛔ refusée             │
│  [x]  Générer le livret d'accueil (PDF)          ✅ exécutée [Annuler] │
│  [x]  Créer l'événement calendrier               ✅ exécutée            │
│                                                                          │
│  Progression : ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓░░░░  4 / 5 exécutées                   │
│                                                                          │
├────────────────────────────────────────────────────────────────────────┤
│  Journal d'audit                                                        │
│                                                                          │
│  10:32:01  Créer l'issue d'onboarding        exécutée                   │
│  10:32:01  Créer la fiche employé            exécutée                   │
│  10:32:01  Envoyer le message d'accueil      refusée                    │
│  10:32:02  Générer le livret d'accueil       exécutée                   │
│  10:32:02  Créer l'événement calendrier      exécutée                   │
│  10:33:15  Générer le livret d'accueil       annulée                    │
│                                                                          │
└────────────────────────────────────────────────────────────────────────┘
```

## Notes de comportement

- La zone **Plan proposé** n'apparaît qu'après la génération du plan (`Générer le plan`) ; les cases sont pré-cochées, le manager peut décocher avant d'exécuter.
- Le bouton **Exécuter la sélection** est désactivé tant qu'aucune action n'est cochée ; une fois cliqué, chaque ligne passe de `⏳ en attente` à `✅ exécutée` / `❌ échec`, en temps réel (polling simple ou réponse synchrone selon la latence des outils).
- Le bouton **[Annuler]** n'apparaît qu'en face d'une action au statut `✅ exécutée`, et disparaît une fois l'action passée à `↩️ annulée`.
- Le **journal d'audit** est un flux chronologique en lecture seule de tous les événements (proposée, approuvée, refusée, exécutée, annulée), et sert de preuve de traçabilité en soutenance.
- Une seule page, un seul écran : pas de navigation, tout l'état (`plan_id`, statuts des actions) est conservé côté frontend le temps de la session (`st.session_state` si Streamlit) et recalculé depuis le backend au besoin.

# Diagrammes de séquence

Notation : chaque ligne est un message `Émetteur → Destinataire : contenu`, dans l'ordre chronologique. Les blocs `[alt ...]` / `[loop ...]` indiquent une branche conditionnelle ou une boucle, avec le contenu indenté.

Participants communs :

- **M** = Manager (utilisateur)
- **F** = Frontend (Streamlit, container séparé)
- **B** = Backend API (FastAPI)
- **A** = Agent / Orchestrateur (dans le backend)
- **L** = LLM (External API, externe)
- **X** = Moteur d'exécution (dans le backend)
- **T** = Couche Outils (FastMCP)
- **S** = Service externe / Volume (GitHub, MailHog, fichiers)
- **D** = Base de données (SQLite via SQLAlchemy)

---

## 1. Envoi du prompt

```
M → F : saisit "On accueille Camille, nouvelle développeuse, elle arrive
         le 3 mars dans l'équipe Backend."
M → F : clique sur "Générer le plan"
F → F : valide le champ (non vide, longueur raisonnable)
F → F : affiche un indicateur de chargement, désactive le bouton
F → B : POST /plans  { prompt: "..." }
```

Ce diagramme s'arrête à l'émission de la requête HTTP : la suite (traitement côté backend) fait l'objet du diagramme 2.

---

## 2. Génération des tâches

```
B → A : generate_plan(prompt)
A → A : construit le prompt système + le schéma JSON des 5 tools
         (create_onboarding_issue, create_employee_record,
          send_welcome_message, generate_handbook, create_calendar_event)
A → L : appel LLM en mode tool-calling / JSON strict
L → A : renvoie un JSON structuré { actions: [ {tool, params}, ... ] }

  [alt L indisponible ou réponse invalide]
    A → A : bascule sur le fallback par règles/mots-clés
             (couvre 2-3 intentions types documentées)
  [fin alt]

A → A : valide/normalise le JSON (types, champs requis, dates)
A → D : persiste Plan (status="en_cours") + une ligne Action par tâche
         (status="proposée", idempotency_key = hash(plan_id, tool, params))
A → B : renvoie la liste des actions proposées
B → F : 200 OK  { plan_id, actions: [ {id, tool, résumé, statut}, ... ] }
F → F : affiche les 5 actions sous forme de cases à cocher,
         toutes cochées par défaut
F → M : affiche le plan à valider
```

---

## 3. Exécution des tâches

```
M → F : décoche l'action "envoyer le message d'accueil"
M → F : clique sur "Exécuter les actions sélectionnées"

F → B : PATCH /actions/{id}  { decision: "approved" }   (répété par action)
F → B : PATCH /actions/{id}  { decision: "refused" }    (pour l'action décochée)
B → D : met à jour le statut de chaque action + log_audit_event(...)

F → B : POST /plans/{plan_id}/execute
B → X : execute_approved_actions(plan_id)

  [loop pour chaque action au statut "approved"]
    X → D : check_idempotency(action.idempotency_key)

    [alt clé déjà présente en base]
      X → D : log_audit_event(action_id, status="executed",
                                note="déjà exécutée, non rejouée")
    [else clé absente — première exécution]
      X → T : appelle le tool correspondant, ex.
               create_onboarding_issue(employee_name, start_date, checklist)
      T → S : effet de bord réel (création issue GitHub /
               envoi SMTP vers MailHog / écriture fichier PDF ou .ics /
               insertion SQLAlchemy)
      S → T : confirmation (ex. IssueRef{number, url})
      T → X : résultat de l'exécution
      X → D : enregistre idempotency_key + log_audit_event(status="executed")
    [fin alt]
  [fin loop]

X → B : résultats agrégés (succès/échec par action)
B → F : 200 OK  { results: [ {action_id, status}, ... ] }
F → F : coche ✅ les actions exécutées, met à jour le journal affiché
F → M : affiche le résultat final (4 exécutées, 1 refusée)
```

---

## 4. Annulation d'une tâche

```
M → F : clique sur "Annuler" en face de "génération du livret d'accueil"
F → B : POST /actions/{action_id}/undo

B → D : charge l'action, vérifie status == "executed"

  [alt action non annulable — déjà "undone" ou compensation impossible]
    B → F : 409 Conflict  { reason: "action déjà annulée" | "non annulable" }
    F → M : affiche un message d'erreur, aucun changement dans le journal
  [else action annulable]
    B → T : appelle la fonction de compensation associée au tool,
             ex. remove_handbook(document_ref)
    T → S : supprime/compense l'effet de bord (ex. suppression du fichier PDF
             sur le volume ; pour un e-mail déjà envoyé à MailHog,
             compensation partielle documentée dans TOOLS.md)
    S → T : confirmation
    T → B : résultat de l'annulation
    B → D : met à jour status="undone" + log_audit_event(action_id, "undone")
    B → F : 200 OK  { action_id, status: "undone", undone_at: <timestamp> }
    F → M : affiche l'action comme "annulée" dans le journal, horodatée
  [fin alt]
```





RESSOURCES

 https://claude.ai/chat/8be67db4-0fd0-4632-8352-3baab1472190
