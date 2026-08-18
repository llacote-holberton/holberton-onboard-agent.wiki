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

# Tools

def create_issue(employee_name: str, start_date: date, checklist: list[str]) -> IssueRef:
    """Crée un ticket/epic d'onboarding sur le tracker (GitHub Issues)."""
    # side effect: OUI

def create_employee_record(name: str, role: str, team: str, start_date: date) -> EmployeeRef:
    """Écrit la fiche du nouveau collaborateur en base."""
    # side effect: OUI

def send_welcome_message(recipient: str, employee_name: str, channel: Literal["team", "manager", "it"]) -> MessageRef:
    """Envoie un message d'accueil (mailbox locale simulée)."""
    # side effect: OUI

def generate_document(employee_id: str, template: Literal["welcome_pack", "mission_letter"]) -> DocumentRef:
    """Génère un document PDF depuis un gabarit HTML (Jinja2 + WeasyPrint)."""
    # side effect: OUI

def create_calendar_event(title: str, event_date: date, duration_minutes: int, attendees: list[str]) -> EventRef:
    """Crée un événement calendrier au format .ics."""
    # side effect: OUI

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



<h3 dir="ltr" class="mt-3 -mb-1 text-[1.125rem] font-bold">Happy path (6 étapes)</h3>
<ol dir="ltr" class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3 print:block print:space-y-1">
<li class="font-claude-response-body whitespace-normal break-words pl-2">Le manager saisit : <em>"On accueille Camille, nouvelle développeuse, elle arrive le 3 mars dans l'équipe Backend."</em></li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">L'agent affiche un plan de 5 actions proposées (créer l'issue, créer la fiche employé, envoyer le message d'accueil à l'équipe, générer le livret d'accueil, poser l'événement calendrier).</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Le manager approuve 4 actions et refuse l'envoi du message ("l'équipe est déjà prévenue en réunion").</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Le système exécute uniquement les 4 actions approuvées : l'issue apparaît sur GitHub, la fiche employé est en base, le PDF est généré, le fichier <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">.ics</code> est créé.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Le manager consulte le journal d'audit (4 exécutées, 1 refusée, horodatées) et clique sur "Annuler" sur la génération du document.</li>
<li class="font-claude-response-body whitespace-normal break-words pl-2">Le document est supprimé, le journal affiche l'action comme "annulée", et rejouer la même intention initiale ne recrée pas de doublon sur les actions déjà en base — démonstration de l'idempotence.</li>
</ol>
<h3 dir="ltr" class="mt-3 -mb-1 text-[1.125rem] font-bold">Partage du travail (proposition à valider à deux)</h3>
<p class="font-claude-response-body break-words whitespace-normal" dir="ltr">Base commune (Jour 1, à deux) : schéma JSON du plan/action, schéma SQLite, interface commune <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">execute()</code> / <code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">undo()</code> par outil.</p>
<div dir="ltr" class="overflow-x-auto w-full pl-[var(--msg-block-inset,0.5rem)] pr-2 mb-6 print:overflow-x-visible">
  | Personne A | Personne B
-- | -- | --
Cœur | Agent : prompt système, appel Groq, parsing/validation du plan JSON, boucle approbation→exécution, idempotence | Interface Streamlit : affichage du plan, validation action par action, vue journal d'audit, bouton annuler
Outils | create_issue, create_employee_record | send_welcome_message, generate_document, create_calendar_event

</div>
<p class="font-claude-response-body break-words whitespace-normal" dir="ltr"></p>