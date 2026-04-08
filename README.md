# claude-droids

Kit qualité pour [Claude Code](https://claude.ai/claude-code). Installe un ensemble de skills qui structurent le développement : clarification du besoin, challenge des décisions, implémentation step-based, et revue qualité automatique.

## Pourquoi

Claude Code est puissant mais sans garde-fous il peut :
- **Halluciner** des APIs, des imports ou des signatures qui n'existent pas
- **Dupliquer** du code alors qu'un utilitaire existe déjà dans le projet
- **Ignorer** les conventions et patterns existants du projet

claude-droids installe un assistant nommé **R2-D2** qui applique systématiquement des règles anti-hallucination, anti-duplication et clean code.

## Installation

```bash
npx claude-droids
```

Puis dans Claude Code :

```
/init_droids
```

R2-D2 scanne le projet (stack, conventions, structure) et configure le `CLAUDE.md` automatiquement.

## Commandes

| Commande | Description |
|---|---|
| `npx claude-droids` | Installer R2-D2 |
| `npx claude-droids reload` | Supprimer et réinstaller proprement |
| `npx claude-droids uninstall` | Supprimer tous les fichiers claude-droids |

## Skills

Une fois installé, 6 skills sont disponibles dans Claude Code :

| Skill | Rôle | Quand l'utiliser |
|---|---|---|
| `/init_droids` | Configure R2-D2 pour le projet | Après installation, ou pour reconfigurer |
| `/elicit` | Clarifie le besoin (posture PM) | Demande floue, choix fonctionnel |
| `/challenge` | Challenge les décisions (avocat du diable) | Avant toute implémentation avec un choix technique |
| `/dev` | Implémente par sous-tâches avec checkpoints | Toute modification de code significative |
| `/review` | Revue qualité sur 4 axes | Après toute implémentation |
| `/quick` | Fix rapide (1-3 fichiers) | Typos, CSS, renommages |

## Workflow automatique

R2-D2 route automatiquement les demandes selon leur nature :

```
Demande avec choix technique → /elicit → /challenge → /dev → /review
Demande claire               → /dev → /review
Fix simple                   → /quick
Question / explication        → Réponse directe
```

L'utilisateur n'a pas besoin de connaître les commandes — R2-D2 les exécute automatiquement. Les skills restent invocables manuellement si besoin.

## Fonctionnement du /dev

Le skill `/dev` utilise un workflow step-based pour éviter la perte de contexte sur les features importantes :

```
step-01-analyze     Cartographier le code existant avant d'écrire
step-02-plan        Découper en sous-tâches ≤ 3 fichiers, valider avec l'utilisateur
step-03-implement   Implémenter UNE sous-tâche
step-04-checkpoint  Sauver l'état, boucler ou terminer
```

L'état est persisté dans `docs/features/FEAT-*.md` (frontmatter YAML), ce qui permet :
- La reprise d'une feature interrompue (même le lendemain, dans une nouvelle session)
- La traçabilité des décisions prises
- La cohérence entre ce qui a été demandé et ce qui a été implémenté

## Règles intégrées

### Anti-hallucination
- Toujours chercher (Glob/Grep) avant de créer un fichier, une fonction ou un composant
- Toujours lire la source avant d'utiliser une API ou une fonction
- Ne jamais deviner une interface ou un import

### Anti-duplication
- Vérifier l'existant avant chaque création
- Le step-01 du /dev cartographie le code existant dans le frontmatter
- Le /review vérifie spécifiquement les duplications

### Clean code
- Fonctions < 20 lignes, un seul niveau d'abstraction
- Nommage explicite, types stricts, zéro `any`
- Pas de code mort, pas de code commenté

## Structure générée

```
CLAUDE.md                              ← Identité R2-D2, règles, routage
.claude/
├── settings.json                      ← Permissions
└── skills/
    ├── init_droids/SKILL.md           ← /init_droids
    ├── elicit/SKILL.md                ← /elicit
    ├── challenge/SKILL.md             ← /challenge
    ├── dev/                           ← /dev
    │   ├── SKILL.md
    │   └── steps/
    │       ├── step-01-analyze.md
    │       ├── step-02-plan.md
    │       ├── step-03-implement.md
    │       └── step-04-checkpoint.md
    ├── review/                        ← /review
    │   ├── SKILL.md
    │   └── steps/
    │       ├── step-01-gather.md
    │       └── step-02-verdict.md
    └── quick/SKILL.md                 ← /quick
docs/
└── features/                          ← Fichiers de suivi par feature
```

## Compatibilité

Fonctionne avec tout projet, toute stack. Le `/init_droids` détecte automatiquement :
- **Langages** : TypeScript, JavaScript, Python, Go, Rust, Java...
- **Frameworks** : Next.js, React, Vue/Nuxt, Django, FastAPI, Express...
- **ORM/BDD** : Prisma (SQL Server, PostgreSQL, MySQL), Drizzle, SQLAlchemy...
- **UI** : shadcn/ui, Tailwind, CSS Modules...
- **Auth, validation, tests** : détectés et documentés dans le CLAUDE.md

## Licence

MIT
