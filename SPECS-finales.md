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

## Schéma d'architecture

<img width="455" height="450" alt="architecture_bras_onboarding_ollama_mcp" src="https://github.com/user-attachments/assets/022e1c43-645f-4777-9ee6-61270f8e7df3" />


# Tools

```
def create_onboarding_issue(employee_name: str, start_date: date, checklist: list[str]) -> IssueRef:
    """Crée un ticket/epic d'onboarding sur le tracker (GitHub Issues)."""
    # side effect: OUI

def create_employee_record(name: str, role: str, team: str, start_date: date) -> EmployeeRef:
    """Écrit la fiche du nouveau collaborateur en base."""
    # side effect: OUI

def send_welcome_message(recipient: str, employee_name: str, channel: Literal["team", "manager", "it"]) -> MessageRef:
    """Envoie un message d'accueil (mailbox locale simulée)."""
    # side effect: OUI

def generate_handbook(employee_id: str, template: Literal["welcome_pack", "mission_letter"]) -> DocumentRef:
    """Génère un document PDF depuis un gabarit HTML (Jinja2 + WeasyPrint)."""
    # side effect: OUI

def create_calendar_event(title: str, event_date: date, duration_minutes: int, attendees: list[str]) -> EventRef:
    """Crée un événement calendrier au format .ics."""
    # side effect: OUI

```

## Outils internes systemes non exposés aux LLM

def check_idempotency(action_key: str) -> bool:
    """Vérifie si une action a déjà été exécutée avant de la rejouer."""
    # side effect: NON (lecture seule)

def log_audit_event(action_id: str, status: Literal["approved", "refused", "executed", "undone"]) -> None:
    """Écrit une entrée dans le journal d'audit."""
    # side effect: OUI

def undo_last_action(action_id: str) -> bool:
    """Exécute l'action compensatoire de la dernière action exécutée."""
    # side effect: OUI


Outils internes non exposés

def close_onboarding_issue(issue: IssueRef) -> bool: ...
def delete_employee_record(employee: EmployeeRef) -> bool: ...
def remove_handbook(document: DocumentRef) -> bool: ...
def remove_calendar_event(event: EventRef) -> bool: ...

## Partage du travail

*(à remplir avec ton binôme — exemple de répartition à adapter)*

- **Hugo** : cœur de l'agent — planificateur (intention → plan), exécuteur, gestion de l'idempotence, journal d'audit et logique d'annulation.
- **Laurent** : interface d'approbation, implémentation des 4 tools mockés (tracker, DB, mailbox, document), script de démo et jeu de données de test.
- Point de synchronisation prévu à chaque fin de palier pour vérifier l'intégration des deux parties.



RESSOURCES

 https://claude.ai/chat/8be67db4-0fd0-4632-8352-3baab1472190
