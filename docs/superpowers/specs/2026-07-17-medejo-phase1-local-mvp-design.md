# Phase 1 — Jeu local MVP (design)

Statut : validé avec l'utilisateur le 2026-07-17.
Contexte global : voir [2026-07-17-medejo-roadmap.md](2026-07-17-medejo-roadmap.md).

## Objectif

Livrer une première version jouable et testable entre amis : un seul téléphone qui tourne entre
les joueurs, saisie au clavier ou à l'oral, arbitrage assisté par un score de similarité
sémantique (ML) avec repli sur vote humain pour tout cas non-évident. Pas de mode réseau
multijoueur dans cette phase (voir Phase 3 de la roadmap).

## Non-objectifs (explicitement hors périmètre de la Phase 1)

- Mode multijoueur réseau (chacun sur son propre téléphone).
- Entraînement/fine-tuning du modèle ML sur des données de jeu réelles (Phase 2).
- Comptes utilisateurs, profils, historique cross-session, cloud sync.
- Liste de gages personnalisable (l'app affiche juste le nom du perdant ; le gage reste décidé
  IRL par le groupe).
- Publication sur les stores (Phase 4).

## Architecture

```
┌─────────────────────────────┐         ┌──────────────────────────────┐
│   App mobile (Expo/RN)      │  HTTPS  │   ml-service (Python/FastAPI) │
│   - Moteur de jeu (local)   │────────▶│   - Sentence-CamemBERT        │
│   - Reco vocale (on-device) │◀────────│   - POST /similarity          │
│   - Stockage local (log)    │         │   - POST /log-turn            │
└──────────────────────────────┘         └──────────────────────────────┘
```

La reconnaissance vocale est entièrement on-device (API natives), elle ne transite jamais par
`ml-service` — seul le texte transcrit y est éventuellement envoyé pour le scoring/logging.

## Structure de dossiers (monorepo)

```
medejo/
├── app/                             ← app Expo/React Native
│   └── src/
│       ├── screens/                 (Setup, PlayerEntry, Game, Vote, Result)
│       ├── components/              (WordInput, Timer, VoiceButton, ThemeSelector)
│       ├── game/                    ← moteur de jeu pur (aucune dépendance UI/réseau)
│       │   ├── gameEngine.ts
│       │   ├── rules.ts
│       │   └── types.ts
│       ├── ml/similarityClient.ts   ← client HTTP vers ml-service
│       ├── voice/speechRecognition.ts
│       └── storage/gameLogStore.ts  ← historique local (AsyncStorage/SQLite)
└── ml-service/                      ← backend Python auto-hébergé (gratuit)
    ├── app.py (FastAPI)
    ├── model.py
    └── requirements.txt
```

## Composants

### Moteur de jeu (`app/src/game/`)

Module TypeScript pur, sans dépendance UI ni réseau, testable isolément. État : liste des
joueurs (ordre de passage), mot courant, historique des mots (Set, pour détection de répétition
en O(1)), index du joueur courant, thème optionnel, état du chrono, compteur de pertes par
joueur. Actions exposées : `submitWord(word)`, `tick()`, `forceLose(playerId, reason)`,
`nextRound(newStartingWord)`.

Validation locale immédiate avant tout appel réseau :
- Rejet si le texte contient un espace/plusieurs mots (phrase).
- Rejet si le mot correspond à une liste heuristique de prénoms courants (best-effort, pas
  garanti à 100% — limite connue et acceptée).
- Rejet immédiat (sans appel ML) si le mot est déjà dans l'historique de la partie.

### Flux de résolution d'un mot

1. Validation locale (ci-dessus). Échec → perte immédiate, pas d'appel réseau.
2. Appel `POST /similarity {mot_precedent, nouveau_mot}` → score entre 0 et 1.
3. **Score ≥ seuil haut → validation automatique instantanée**, on passe au joueur suivant sans
   interruption. Un joueur peut toutefois contester dans une courte fenêtre après validation pour
   forcer un vote (garde-fou humain en dernier recours).
4. **Score < seuil haut → jamais de rejet automatique.** Le chrono se met en pause et le vote
   collectif (déjà prévu dans les règles du jeu) est déclenché.
5. Ce choix est délibéré : un modèle pré-entraîné généraliste ne connaît pas encore l'argot ou
   les références du groupe au démarrage — le laisser rejeter seul créerait de fausses pertes.
   Il n'accélère que ce dont il est sûr ; le reste retombe sur l'arbitrage humain déjà prévu.

### Vote collectif

Déclenché automatiquement (score ambigu) ou manuellement (contestation). Le chrono est en pause.
Le score ML est affiché pour transparence. Chaque joueur vote oui/non sur l'écran partagé
(interface de tap séquentiel puisqu'il n'y a qu'un téléphone). La majorité tranche ; le résultat
est appliqué immédiatement (rejet → le joueur courant perd le tour).

### Chrono

10 secondes par tour, décompte visuel, perte automatique en cas de dépassement. En pause pendant
un vote ou une confirmation de saisie vocale.

### Mode vocal (`app/src/voice/`)

Bouton "maintenir pour parler" (push-to-talk). À la relâche, reconnaissance vocale on-device
(ex. `expo-speech-recognition` ou `@react-native-voice/voice`, s'appuyant sur les moteurs natifs
iOS Speech framework / Android SpeechRecognizer). Le texte détecté est affiché pour confirmation
avant validation — évite qu'une erreur de reconnaissance ne coûte un tour injustement. Si la
confiance est basse, nouvelle tentative proposée (max 2 essais), puis repli automatique sur la
saisie clavier pour ne jamais bloquer durablement la partie.

### Écran de gage

Après une perte : affichage simple "X a perdu !". Le contenu du gage reste décidé par le groupe
IRL. Aucune fonctionnalité de liste de gages en Phase 1 (voir Non-objectifs).

### Logging (bootstrap de la Phase 2)

Chaque tour résolu (mot précédent, nouveau mot, score ML, mode de résolution
auto/vote/contestation, verdict final) est :
- persisté localement (SQLite via `expo-sqlite`, pour un historique de session) ;
- envoyé anonymement à `ml-service` via `POST /log-turn` (uniquement les mots et le résultat,
  jamais de nom de joueur) pour construire le futur dataset de la Phase 2.

### `ml-service`

Service FastAPI minimal chargeant un modèle d'embeddings de phrases en français au démarrage
(candidat : `dangvantuan/sentence-camembert-base`, open-source, Hugging Face). Endpoints :
- `POST /similarity {word_a, word_b} -> {score}` : similarité cosinus entre les deux embeddings.
- `POST /log-turn {word_a, word_b, score, resolution, verdict}` : append au dataset brut.

Hébergement gratuit visé : Hugging Face Spaces (tier CPU gratuit) ou équivalent — à valider au
moment de l'implémentation.

## Gestion des erreurs

- `ml-service` injoignable, timeout, ou cold start trop lent → repli direct sur le vote humain,
  aucun tour ne reste bloqué en attente du réseau.
- Reconnaissance vocale : texte affiché avant validation (voir ci-dessus), jamais de validation
  automatique d'un mot mal transcrit.
- Saisie invalide (phrase détectée) : message d'erreur inline immédiat, sans consommer tout le
  chrono — le joueur peut retenter dans le temps restant.

## Tests

- `game/rules.ts` : tests unitaires (Jest) — détection de répétition, expiration du chrono,
  application de la contrainte de thème, transitions d'état.
- `ml-service` : tests unitaires sur l'endpoint (modèle mocké), plus un jeu de référence d'environ
  50 à 100 paires de mots annotées manuellement (liées / non liées) pour valider le choix du
  modèle et du seuil avant de s'y fier en jeu.
- Le ressenti "fun / fluide" ne se teste pas automatiquement : les parties test avec les amis de
  l'utilisateur restent la validation principale de cette phase.

## Décisions à calibrer empiriquement (non bloquantes pour le design)

- Valeurs exactes des seuils de score ML (validation auto vs vote) : à ajuster après les
  premières parties test.
- Choix final du modèle d'embeddings (`sentence-camembert-base` vs une alternative multilingue
  plus légère) selon la latence observée sur l'hébergement gratuit retenu.
