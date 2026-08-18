# Guide — abaisser le plancher de contexte d'un projet avec ccsnoop

Ce guide reproduit, pas à pas, l'optimisation du **plancher de tour 1** d'un projet qui
n'a jamais entendu parler de ccsnoop. Le plancher, c'est ce que Claude Code expédie
*avant* que tu aies dit quoi que ce soit d'utile : le préambule du harness, les schémas
d'outils, les catalogues (skills, agents, outils différés), ton CLAUDE.md. Tu le paies
intégralement sur un simple « coucou », et tu le repaies à chaque rupture de cache.

Il a été écrit à partir d'une exécution réelle sur un projet tiers (`~/revue`,
Claude Code 2.1.234, `claude-opus-5`). Les chiffres cités sont ceux mesurés, y compris
ceux des quatre fois où la *mesure* s'est trompée : deux verdicts faux, une preuve
formellement valide et vide de sens, une dérive impossible à neutraliser. Ces passages
sont les plus utiles du guide.

> **Ordre de grandeur constaté** : un « coucou » dans un projet non optimisé coûtait
> **55 009 tokens, soit 28 % d'une fenêtre de 200 000**. Dont 21,1 ko pour un seul outil
> (`Workflow`) que l'utilisateur avait déjà interdit par consigne. Après un tour de
> boucle — six refus d'outils, rien d'autre, dont **cinq** ont effectivement payé — le même
> « coucou » coûte **23 689 tokens, 12 % de la fenêtre**. Le réglage isolé et vérifié vaut
> **−18 674 tokens (−44 %)**.

---

## 0. Prérequis

- **Node.js 22+** (`node --version`).
- **ccsnoop sur le PATH.** Pas encore sur npm : clone puis `npm install -g .` depuis le
  clone. Sinon, remplace partout `ccsnoop <cmd>` par `node /chemin/vers/ccsnoop/bin/ccsnoop.js <cmd>`.
- Le projet cible n'a **rien** à installer, et n'a pas besoin de connaître ccsnoop.

Vérifie :

```console
$ ccsnoop --help        # doit lister init / start / floor / fine-tune / apply / verify
```

---

## 1. Démarrer le daemon d'enregistrement

```console
$ ccsnoop start
ccsnoop start: pid 695528, port 41377
$ ccsnoop status
running — pid 695528, port 41377, 1 routes, up 1s
```

Un seul daemon suffit pour **toute** la machine : il est partagé entre tous les projets
câblés, et il route chaque requête vers le bon dossier de capture. S'il tourne déjà, ne
le relance pas.

---

## 2. Câbler le projet cible

```console
$ cd ~/mon-projet
$ ccsnoop init
ccsnoop init: capturing /home/moi/mon-projet
  route a1b2c3d4 → /home/moi/mon-projet/.ccsnoop/sessions/
  ANTHROPIC_BASE_URL=http://localhost:41377/a1b2c3d4, ENABLE_TOOL_SEARCH=true → .claude/settings.local.json
  restart Claude Code for the new env to take effect
```

Le token de route est `sha256(<racine de capture absolue>)[:8]` — il sera différent chez
toi, et c'est normal. Ce n'est pas un secret : le daemon n'écoute que sur `localhost`.

Ce que `init` a écrit, exactement :

| Fichier | Contenu ajouté | Pourquoi |
|---|---|---|
| `.claude/settings.local.json` | `env.ANTHROPIC_BASE_URL` | fait passer le trafic par le daemon local |
| `.claude/settings.local.json` | `env.ENABLE_TOOL_SEARCH=true` | Claude Code change de comportement quand il ne parle pas directement à Anthropic ; ce drapeau restaure la fidélité de la capture |
| `.gitignore` | `.ccsnoop/` (+ `settings.local.json` s'il l'a créé) | les captures ne doivent jamais être commitées |
| `~/.ccsnoop/routes.json` | `route → dossier de capture` | comment le daemon partagé sait à quel projet appartient une requête |

Tout est annulable en une commande (§ 9).

### Optionnel — installer le skill qui pilote la boucle

```console
$ ccsnoop skill install     # → .claude/skills/context-tuning/
```

Le skill ne mesure rien lui-même : il détecte l'état de ccsnoop et enchaîne les
commandes ci-dessous. Utile si tu veux dire « règle mon contexte » plutôt que de taper
les commandes. Le guide, lui, les tape.

---

## 3. Capturer l'ouverture

**Redémarre complètement Claude Code dans le projet.** L'`ANTHROPIC_BASE_URL` n'est lu
qu'au démarrage — c'est la cause n°1 des rapports vides.

Puis, dans cette session neuve :

```
coucou
```

**Un seul tour, rien d'autre.** Un message trivial suffit : ccsnoop retient comme
« ouverture » la première requête portant un `tools[]` ou un catalogue, pas la première
requête au message long. Ton « coucou » embarque le plancher complet.

> ⚠ **Interactif, pas `claude -p`.** En mode `-p`, Claude Code injecte CLAUDE.md, les
> hooks et le listing MCP dans le *premier message utilisateur* au lieu de `system[]`.
> `floor` facture par levier et non par position, donc les totaux restent comparables,
> mais la surface n'est pas mot-pour-mot celle d'une session interactive — et c'est la
> session interactive que tu paies au quotidien. De plus l'ouverture d'une session `-p`
> est précédée d'un aller-retour auxiliaire de ~2,3 ko qu'il a fallu apprendre à écarter
> (issue #120).

Vérifie que la capture a atterri — **par les métadonnées seulement** :

```console
$ ls -la .ccsnoop/sessions/*/
```

> ### 🔒 Discipline de lecture — non négociable
> `.ccsnoop/sessions/<id>/` contient les corps HTTP **bruts** : la clé d'API est
> masquée, **le contenu de la conversation ne l'est pas**. Ne `cat` jamais un
> `.request.http`, un `.response.sse` ou un `manifest.jsonl`, ni pour toi, ni pour un
> agent, ni pour un rapport. Ne consomme que les sorties dérivées : `floor`,
> `fine-tune`, `verify`, `report`. Elles ne portent que des sommes d'octets/tokens et
> des *noms* d'outils.

---

## 4. Mesurer le plancher

```console
$ ccsnoop floor
```

Sortie réelle sur `~/revue` :

```
Headline
  floor: 55,009 tokens  (28% of a 200,000-token window)
  proxy: 121.3K bytes — the turn-1 prompt's static blocks

  block                                          bytes  % floor
  tool: Workflow                                 21.1K      17%
  tool: Artifact                                 19.0K      16%
  skills — Skill tool catalog                    16.7K      14%
  CLAUDE.md .../issue-20-suivi-texte/CLAUDE.md   15.7K      13%
  harness — system[] preamble                    15.2K      13%
  tool: AskUserQuestion                           4.8K       4%
  tool: ScheduleWakeup                            4.6K       4%
  tool: EnterWorktree                             4.0K       3%
  agent types — Agent tool catalog                3.1K       3%
  ...
```

Deux chiffres, deux natures — ne les confonds jamais :

- **`floor: … tokens`** — des **vrais tokens**, lus dans le champ `usage` de la réponse
  capturée. Jamais re-tokenisés. C'est le chiffre à citer.
- **`proxy: … bytes`** — la longueur en octets des blocs statiques. C'est ce qui permet
  d'**attribuer** le coût bloc par bloc, ce que les tokens ne permettent pas. Un proxy :
  le rapport octets→tokens n'est pas constant d'un bloc à l'autre.

`--detail` ouvre les catalogues entrée par entrée : quel skill coûte combien, quel type
d'agent, quel outil différé. Sur `~/revue`, 51 entrées de catalogue pour 16,7 ko, dont
`dataviz` à 1,1 ko et `visual-plan` à 84 o.

> Ne t'étonne pas si `fine-tune` annonce **52 skills** là où `floor --detail` en compte
> **51** : ce sont deux compteurs distincts — `floor` découpe le bloc de catalogue
> réellement expédié, `fine-tune` énumère la population de skills qu'il a diagnostiquée
> (elle inclut les skills hors de portée d'un `skillOverrides`). L'écart n'est pas une
> erreur, mais ne fais pas d'arithmétique entre les deux.

```console
$ ccsnoop floor --detail
```

---

## 5. Diagnostiquer les leviers

```console
$ ccsnoop fine-tune
$ ccsnoop fine-tune --json > report.json     # le contrat machine, pour `apply`
```

`fine-tune` range chaque levier dans l'un de **deux étages**, et cet étage est une
propriété de la **preuve**, pas un réglage :

| Levier | Preuve | Étage | Clé écrite |
|---|---|---|---|
| outils intégrés | nom ∩ denylist pré-validée **et** jamais appelé | **safe** | `permissions.deny` |
| serveurs MCP | expédié sur ≥ 3 sessions, jamais appelé | **safe** | `disabledMcpjsonServers` |
| catalogue de skills | ≥ 3 sessions le listent, jamais invoqué *par le modèle* | **safe** | `skillOverrides` (toujours `name-only`) |
| hooks `SessionStart` | aucune — injecté à chaque session | **advice** | `hooks.SessionStart` |
| CLAUDE.md | aucune — injecté à chaque session | **advice** | `claudeMdExcludes` |
| skills de plugin | dynamique, mais l'action déborde | **advice** | aucune — `enabledPlugins` est signalé, jamais émis |
| lot des skills fournis | ≥ 3 sessions et pas *un seul* invoqué | **advice** | `disableBundledSkills` |

**safe** = écrit uniquement après un diff présenté et un `--yes` explicite.
**advice** = affiché en copier-coller, **jamais** écrit.

`skillOverrides` écrit `name-only`, jamais `off` : le skill reste listé et invocable
(`/nom` marche, « utilise le skill X » marche), seule sa description cesse d'être
expédiée. Ce qu'on récupère est une description ; ce qu'on perd est la découvrabilité
spontanée.

### Le défaut est le corpus, pas la dernière session

**`fine-tune` diagnostique par défaut *toutes* les sessions du dossier de capture**, pas
seulement la dernière. Deux conséquences qu'on oublie vite :

- **Son verdict dérive avec le temps.** Chaque session que tu captures entre dans la
  preuve. Le même `ccsnoop fine-tune` peut se taire aujourd'hui et proposer 41
  `name-only` la semaine prochaine, sans que rien d'autre n'ait changé.
- **Tes sessions de mesure polluent la preuve.** Les « coucou » que ce guide te fait
  capturer comptent comme des sessions où aucun skill n'a été invoqué — évidemment,
  tu n'as rien fait. Sur cette exécution, la garde des ≥ 3 sessions a été franchie par
  **trois « coucou » triviaux plus une seule vraie session**, et `fine-tune` a aussitôt
  proposé `name-only` sur 41 skills et offert `disableBundledSkills` pour 15 autres. La
  preuve était formellement satisfaite et vide de sens.

**La parade**, dans l'ordre de préférence :

1. **Sors les sessions de mesure du dossier avant de diagnostiquer.** Déplace-les
   ailleurs (`mv .ccsnoop/sessions/<id> /quelque/part/`), lance `fine-tune`, remets-les.
   Elles restent disponibles pour `verify`, qui les prend par id.
2. **Restreins explicitement la portée** avec `--session <id>` ou `--latest`. Attention :
   c'est une portée *mono-session*, donc les leviers MCP et skills se taisent par
   construction — utile pour lire un coût, inutile pour obtenir un verdict.
3. **N'assainis pas jusqu'à moins de trois vraies sessions.** En dessous, le levier skills
   ne devient pas « faiblement prouvé », il **disparaît** :
   `skills-catalog … cost only (no lever yet)`. Il n'y a pas de demi-mesure ici — soit tu
   as trois sessions de vrai travail, soit tu n'as pas ce levier.

### Quelle stratégie de corpus choisir

Sur une capture unique, la garde s'annonce en clair :

```
Skills: 52 listed, none qualifies for name-only (1/3 sessions of evidence)
```

Deux voies, selon ce que tu cherches :

- **Tu veux juste le plancher** : une capture suffit. Tu obtiens `floor` et le levier
  outils (borné par la denylist pré-validée), et tu laisses le catalogue de skills
  tranquille. **C'est la voie de ce guide**, et celle du § 3.
- **Tu veux le catalogue de skills** — souvent le plus gros poste après les outils
  (14–15 % du plancher ici, 28 % après le tour 1) : capture **≥ 3 sessions de vrai
  travail**, et applique la parade ci-dessus pour que tes « coucou » de mesure n'entrent
  pas dans la preuve.

---

## 6. Décider — l'étape que ccsnoop ne peut pas faire pour toi

`deny ✓` veut dire « dans la denylist pré-validée **et** jamais appelé dans ce corpus ».
Sur un « coucou », la seconde moitié est vide de sens. **Relis la liste avec ton usage
réel en tête** ; sur `~/revue`, trois des six outils proposés étaient utilisés par les
skills du projet lui-même :

| Outil | Coût | Ce que le refus casse réellement |
|---|---|---|
| `Workflow` | 21,1 ko | rien — le CLAUDE.md global interdisait déjà les workflows. 21 ko/tour pour un outil proscrit. |
| `Artifact` | 19,0 ko | `comparatif-avant-apres`, `visual-plan`, `visual-recap`, `show-me` |
| `AskUserQuestion` | 4,8 ko | les questions à choix multiples ; repli sur la prose |
| `ScheduleWakeup` | 4,6 ko | l'auto-cadencement de `/loop` |
| `EnterWorktree` | 4,0 ko | rien — mais son refus n'a **rien rapporté** ici, voir § 8 |
| `ReportFindings` | 2,2 ko | la sortie typée de `code-review` |

Même prudence sur le bloc `advice`. ccsnoop proposait :

```json
{ "claudeMdExcludes": ["/home/chris/revue/.claude/worktrees/issue-20-suivi-texte/CLAUDE.md"] }
```

15,7 ko, 30 % du `system` — mais c'était le **seul** CLAUDE.md chargé. L'exclure ne le
raccourcit pas : il supprime les instructions du projet. Le vrai levier était de
**l'écrire plus court**. C'est exactement pour ça que cet étage est en copier-coller :
la clé est juste, l'intention ne peut pas être devinée.

---

## 7. Appliquer

Toujours le diff d'abord :

````console
$ ccsnoop apply --from report.json --dry-run
ccsnoop apply — proposed safe-subset changes to .claude/settings.json:
  + permissions.deny: add Workflow, Artifact, AskUserQuestion, ScheduleWakeup, ReportFindings, EnterWorktree

Advice (paste-only — never auto-written):
```json
{ "claudeMdExcludes": [ "..." ] }
```
````

Puis, sur décision explicite :

```console
$ ccsnoop apply --from report.json --yes
```

La fusion est idempotente : appliquer deux fois vaut appliquer une fois, les clés
étrangères sont refusées, `skillOverrides` est une *map* dont les entrées déjà posées à
la main survivent, et `.ccsnoop/` n'est jamais touché.

> ⚠ **`settings.json` est le fichier *partagé* du projet** — il sera commité, et les
> refus s'appliqueront à quiconque clone le dépôt. Pour un réglage strictement personnel,
> déplace le bloc dans `.claude/settings.local.json` (gitigné par `init`).
>
> ⚠ **Appliquer casse le cache de prompt** : `tools[]` et `system` changent, donc le
> préfixe mis en cache est invalidé. Le tour suivant repaie une écriture de cache. C'est
> un coût unique, à ne pas confondre avec une régression.

**Redémarre Claude Code.** L'ensemble d'outils expédié n'est recompilé qu'au démarrage.

---

## 8. Vérifier — sinon ce n'est pas du réglage, c'est de la conjecture

```console
$ ccsnoop verify --before <id-avant> --after <id-après>
```

`verify` recalcule `floor` des deux côtés et prononce `lowered` / `raised` / `flat`. Le
titre est en **vrais tokens** ; le détail par bloc est le proxy octets.

Le résultat réel sur `~/revue`, une fois la paire correctement appariée :

```
Headline — real turn-1 tokens from captured usage
  before: 42,363 tokens  (21% of window)
  after:  23,689 tokens  (12% of window)
  delta:  -18,674 tokens  (-44% of the before floor)

  block                                          before    after      Δbytes
  tool: Workflow                                  21.0K        0      -21.0K
  tool: Artifact                                  19.0K        0      -19.0K
  tool: AskUserQuestion                            4.8K        0       -4.8K
  tool: ScheduleWakeup                             4.6K        0       -4.6K
  tool: ReportFindings                             2.1K        0       -2.1K
  deferred tools — ToolSearch listing               562      547         -15
  skills — Skill tool catalog                     17.5K    17.5K           0
  CLAUDE.md /home/chris/revue/CLAUDE.md           15.7K    15.7K           0
  harness — system[] preamble                     11.6K    11.6K           0
  ... (tous les autres blocs : 0)
  total                                          114.2K    62.7K      -51.5K

verdict: FLOOR LOWERED — 18,674 tokens (44% of the before floor)
```

**Lis ce tableau comme un contrôle de qualité de ta propre mesure**, pas seulement comme
un résultat. Les outils refusés sont à **zéro** — ils ont disparu, ils n'ont pas maigri.

Ils ne sont que **cinq** alors que six noms ont été refusés : `EnterWorktree` n'apparaît
pas, parce qu'il n'était **pas expédié** dans la session « avant ». Cet outil est
contextuel — Claude Code l'embarque quand tu travailles depuis la racine d'un dépôt et
le retire quand tu es déjà dans un worktree. Le refuser était donc un no-op ici.
**Attends-toi à ce qu'une partie de tes refus ne rapporte rien** : `deny` ne peut retirer
que ce qui était sur le fil, et le rapport `fine-tune` liste ce qu'*une* capture a vu.

Et *tous* les autres blocs sont à **Δ 0 exactement** : le catalogue de skills, le
CLAUDE.md, le préambule du harness, à l'octet près. C'est la signature d'une paire
comparable. Si un bloc que ton réglage ne touchait pas bouge, ta paire est confondue et
le verdict ne vaut rien — voir les deux règles ci-dessous.

Octets et tokens concordent ici (−45 % / −44 %), ce qui n'est pas garanti : le rapport
octets→tokens varie d'un bloc à l'autre.

Contre la toute première capture — celle du « coucou » d'origine, avant tout réglage —
le trajet complet est **55 009 → 23 689 tokens, soit −31 320 (−57 %), de 28 % à 12 % de
la fenêtre**. Ce chiffre-là répond à la question posée (« que coûte mon ouverture ? »)
mais il n'est **pas** une mesure propre du réglage : cette session tournait dans un
worktree, donc elle viole la règle 2. Les deux chiffres sont vrais, ils ne répondent pas
à la même question.

### Les deux règles de comparabilité — j'ai violé les deux, voici le prix

**Règle 1 — la capture *après* doit être postérieure à l'écriture des settings.**

```console
$ stat -c '%y %n' .claude/settings.json .ccsnoop/sessions/*/0001.request.http
2026-08-18 07:59:18  .claude/settings.json
2026-08-18 07:57:44  .../081d7bfb.../0001.request.http     ← 94 s AVANT
```

J'ai pris pour capture « après » une session antérieure de 94 secondes au `apply`.
`verify` a comparé deux captures pré-tuning et prononcé, avec assurance,
**`FLOOR LOWERED — -12 646 tokens (-23 %)`**. Un verdict entièrement faux. `verify` ne
sait pas quand tes settings ont été écrits : c'est à toi de le savoir.

**Corollaire pratique** : décide *où* tu captureras l'« après » **avant** de capturer
l'« avant », et prends les deux dans les mêmes conditions. Sur cette exécution la
première baseline a dû être écartée — elle tournait dans un worktree — et la paire
exploitable a été une *seconde* session pré-tuning, prise par hasard à la racine. Si ta
seule baseline n'a pas la forme de ta future re-capture, refais-en une **avant**
d'appliquer : après le `apply`, il est trop tard, le plancher d'origine n'est plus
observable.

**Règle 2 — les deux sessions doivent avoir la même forme.** Même répertoire de travail,
même prompt, même modèle. Dans le faux verdict ci-dessus, l'« avant » tournait dans un
worktree et l'« après » à la racine : le CLAUDE.md changeait de chemin à taille égale
(`-15,7 ko` puis `+15,7 ko`, net nul) et le préambule du harness perdait 3,7 ko. Un
`cwd` différent a suffi à fabriquer 12 646 tokens de gain imaginaire.

**Le contre-indice qui m'a sauvé** : dans la colonne `after`, cinq des six outils refusés
étaient toujours là — `Workflow` 21,0 ko, `Artifact` 19,0 ko, et un dérisoire `−29 o`
chacun. (Le sixième, `EnterWorktree`, avait bien disparu — mais à cause du changement de
`cwd`, pas du refus : raison de plus de ne pas se fier à une seule ligne.) Un deny
appliqué fait **disparaître** la ligne, pas maigrir de 29 octets. **Lis toujours le tableau par bloc,
jamais le seul verdict.** Le titre en tokens peut bouger pour des raisons qui n'ont rien
à voir avec ton réglage ; les lignes par bloc, elles, ne mentent pas sur ce qui a été
retiré du fil.

> Que le deny fonctionne est établi indépendamment : la sonde #52 du dépôt l'a mesuré
> sur le fil — un nom nu dans `permissions.deny` retire vraiment le schéma de `tools[]`
> (bucket outils 57 522 → 21 603 o, −62,5 %), sans résidu dans `system[]` ni dans le
> listing différé. Elle documente aussi deux **remboursements** : dénier `Bash` fait
> apparaître `Glob` (981 o) et `Grep` (3 640 o), ramenant son gain net de 11 694 à
> 7 073 o ; et le préambule du harness n'est **pas invariant** d'un bras à l'autre.
> Attends-toi donc à un gain net inférieur à la somme des lignes supprimées.

---

## 8 bis. Où s'arrête ce tour, et quel est le levier suivant

Après le réglage, la composition du plancher a changé de nature — les outils ne le
dominent plus :

```
  skills — Skill tool catalog                    17.5K      28%
  CLAUDE.md /home/chris/revue/CLAUDE.md          15.7K      25%
  harness — system[] preamble                    11.6K      18%
  agent types — Agent tool catalog                3.1K       5%
  ... (les 10 outils restants : ~14,3 ko au total, 23 %)
```

Trois postes valent 71 % de ce qui reste, et chacun demande autre chose que ce tour de
boucle :

- **Catalogue de skills (28 %)** — le plus gros poste, et le seul encore mécanisable.
  Il faut franchir la garde des ≥ 3 sessions **de vrai travail** (§ 5), puis `apply`
  écrira des `skillOverrides: name-only`. Attention : un skill de plugin porte la même
  preuve mais reste hors de portée de `skillOverrides`, ccsnoop le signale sans jamais
  proposer de clé.

  **Mesuré** — au prix d'une entorse assumée, à lire avant d'en tirer une conclusion.
  41 `name-only` écrits, et le bloc passe de **17,5 ko à 4,1 ko — −13,5 ko, soit 77 % du
  bloc**. Ce qui subsiste, ce sont les noms (que `name-only` conserve par construction)
  plus les descriptions des skills de plugin qu'aucune clé n'atteint. C'est le levier le
  plus rentable après les outils, et de loin.

  L'entorse : la preuve derrière ces 41 verdicts était **exactement le corpus vide que le
  § 5 t'apprend à refuser** — trois « coucou » plus une seule vraie session. Le réglage a
  donc été appliqué pour valider la *mécanique*, puis **révoqué** ; il n'a jamais été
  gardé. Ce que ce chiffre établit, c'est combien le levier récupère quand il s'applique,
  pas qu'il fallait l'appliquer là. Pour la décision, il te faut trois vraies sessions.

  Sauf que le `verify` de ce tour-là a titré **−3 048 tokens (−13 %)**, pas −13,5 ko :

  ```
  skills — Skill tool catalog     17.5K → 4.1K    -13.5K   ← le levier
  CLAUDE.md /home/…/CLAUDE.md     15.7K → 19.7K   +4.0K    ← rien à voir
  harness — system[] preamble     11.6K → 11.6K   -12      (bruit)
  tous les autres blocs                              0
  ```

  Le CLAUDE.md du projet avait grossi de 4,0 ko entre les deux captures, pour des raisons
  étrangères au réglage. **Deuxième démonstration de la règle 2**, et la plus instructive :
  ici la paire ne pouvait pas être rendue comparable — un CLAUDE.md vit sa vie. Le tableau
  par bloc est ce qui permet malgré tout d'attribuer −13,5 ko au levier et +4,0 ko à la
  dérive. Le titre en tokens, seul, t'aurait fait sous-estimer le levier d'un facteur 4.

- **CLAUDE.md (25 %)** — aucun levier mécanique. Ce sont tes octets ; la seule action est
  de l'écrire plus court. `claudeMdExcludes` supprime, il ne raccourcit pas.
- **Préambule du harness (18 %)** — le plancher incompressible. Rien à faire. Il n'est pas
  strictement invariant non plus : la sonde #52 a vu 45 octets de contenu bouger en
  déniant `Bash` (le prompt cesse de recommander `Bash` et recommande `Glob`/`Grep`). Mais
  sur cette exécution il est resté **à l'octet près identique** (11,6 ko → 11,6 ko) — ce
  qui a bougé de 15,2 à 11,6 ko, c'est le changement de `cwd`, pas les refus.

Refaire un tour de boucle n'a d'intérêt que si tu changes de levier. Relancer `apply`
sur le même corpus est idempotent et ne rendra rien de plus.

---

## 9. Refermer la boucle — dérouter, puis tout défaire

**L'ordre compte, et il n'est pas intuitif.** Tant qu'un dépôt est init'é, le daemon est
une **dépendance dure** de ce dépôt : `ANTHROPIC_BASE_URL` est dans son
`settings.local.json`, donc Claude Code n'y atteint plus Anthropic du tout si le daemon
est arrêté. Reste donc init'é seulement pendant que tu captures.

```console
$ cd ~/mon-projet && ccsnoop init --undo   # 1. dé-router le dépôt
#                                            2. REDÉMARRER les sessions ouvertes dessus
$ ccsnoop stop                             # 3. seulement maintenant, arrêter le daemon
```

Dans l'autre sens — `stop` d'abord — toutes les sessions vivantes partent en boucle de
`ConnectionRefused`, et **`init --undo` ne les sauve pas** : elles ont mis l'URL en cache
au démarrage, seul un redémarrage l'efface. Si c'est déjà arrivé, la réparation la plus
rapide est de rallumer :

```console
$ ccsnoop start            # même port, mêmes routes — les retries en vol aboutissent
```

`ccsnoop stop --clean` fusionne les étapes 1 et 3, mais il n'atteint que les dépôts
listés dans `~/.ccsnoop/routes.json`, et il ne peut pas redémarrer une session à ta place.

`init --undo` ne touche pas à `.claude/settings.json` : les refus que tu as appliqués
sont ton réglage, pas de l'instrumentation. Pour les retirer, édite la liste
`permissions.deny` — c'est réversible sans état caché.

Les captures restent dans `.ccsnoop/` : supprime-le à la main si tu ne veux plus des
corps de conversation sur ton disque.

---

## Aide-mémoire

```console
ccsnoop start                                  # 1. daemon (une fois par machine)
cd ~/mon-projet && ccsnoop init                # 2. câbler le projet
#    → redémarrer Claude Code, taper « coucou », un seul tour
ccsnoop floor                                  # 3. le plancher + son attribution
ccsnoop floor --detail                         # 3b. catalogues, entrée par entrée
#    → si tu vises le levier skills : sors d'abord les « coucou » de mesure du dossier,
#      sinon ils entrent dans la preuve (§ 5)
ccsnoop fine-tune --json > report.json         # 4. les leviers, en contrat machine
ccsnoop apply --from report.json --dry-run     # 5. lire le diff
#    → décider avec ton usage réel en tête, pas seulement le rapport
ccsnoop apply --from report.json --yes         # 6. écrire le sous-ensemble safe
#    → redémarrer Claude Code, RE-taper « coucou », même cwd
stat -c '%y %n' .claude/settings.json .ccsnoop/sessions/*/0001.request.http
#    → confirmer que l'« après » est POSTÉRIEUR à l'écriture
ccsnoop verify --before <avant> --after <après> # 7. prouver que le plancher a bougé
cd ~/mon-projet && ccsnoop init --undo         # 8. dérouter — ne reste pas init'é « au cas où »
#    → redémarrer les sessions ouvertes sur le projet
ccsnoop stop                                   # 9. seulement maintenant, arrêter le daemon
```

Les étapes 8 et 9 ne sont pas optionnelles : tant que le projet est init'é, il ne
fonctionne plus sans le daemon. Tes réglages (`permissions.deny`, `skillOverrides`)
survivent au déroutage — c'est de la configuration, pas de l'instrumentation.

## Les pièges, en un tableau

| Piège | Symptôme | Parade |
|---|---|---|
| Pas de redémarrage après `init` | rapport vide, aucune session | quitter *complètement* Claude Code |
| Pas de redémarrage après `apply` | le plancher ne bouge pas | l'ensemble d'outils n'est recompilé qu'au démarrage |
| Capture « après » antérieure au `apply` | verdict faux et péremptoire | comparer les `stat -c %y` |
| `cwd` différent entre avant/après | blocs CLAUDE.md/harness qui bougent seuls | même répertoire, même prompt |
| Lire le verdict sans le tableau | on croit un gain qui n'existe pas | une ligne retirée disparaît ; elle ne maigrit pas de 29 o |
| Corpus d'une session pour les skills | `1/3 sessions of evidence` | ≥ 3 sessions de **vrai travail** |
| Oublier que `fine-tune` lit tout le dossier | verdict qui dérive tout seul entre deux runs | sortir les sessions de mesure avant de diagnostiquer |
| Trois « coucou » pour franchir la garde | `name-only` sur tout le catalogue | « jamais invoqué » y est vrai par construction |
| Appliquer le bloc `advice` sans réfléchir | instructions projet perdues | `claudeMdExcludes` supprime, il ne raccourcit pas |
| `cat` d'un fichier de capture | contenu de conversation exposé | seulement `floor` / `fine-tune` / `verify` / `report` |
| Refus mis dans `settings.json` | s'applique à tous les cloneurs du dépôt | `settings.local.json` pour du personnel |
| `stop` avant d'avoir dérouté | sessions vivantes en `ConnectionRefused` | `ccsnoop start` répare tout de suite ; dérouter *puis* stopper |
| Rester init'é « au cas où » | le projet ne marche plus sans le daemon | `init --undo` dès la fin de la mesure |
| Attendre un gain sur chaque refus | des lignes absentes du tableau | `deny` ne retire que ce qui était sur le fil (ex. `EnterWorktree`) |
