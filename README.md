# Le Talleyrand

*Le Diable boiteux — Ce qui tient dans le réel au-delà de six mois.*

Un skill IA qui audite la **robustesse opérationnelle** d'un projet, d'une offre, d'une architecture web, d'un processus éditorial ou d'un outil : est-ce que ça tiendra une fois l'effet nouveauté retombé ?

Comme le Diable boiteux qui soulève les toits pour regarder ce qui se passe dedans, le Talleyrand regarde sous le capot : frictions quotidiennes, points de rupture, coûts cachés de maintien. Il ne freine pas par principe et ne fait pas de catastrophisme : il décrit des mécanismes, avec la parade la plus sobre.

Gratuit, open source.

---

## À quoi ça sert

Posez-lui les questions que personne ne pose avant le lancement :

- « Est-ce que ça va tenir ? »
- « Qu'est-ce qui va casser ? »
- « Quels sont les risques en prod ? »

Il convient aussi pour un audit de fiabilité ou de longévité, et pour une relecture avant mise en production ou lancement. On peut aussi l'invoquer par son nom : *le Talleyrand*, *le Diable boiteux*.

## Comment il raisonne

### Les 3 horizons

Le 6e mois est le pivot de l'audit ; le 3e et le 9e le situent dans le temps.

| Horizon | Ce qui se passe |
|---|---|
| **3 mois** | **Ce qui casse en premier.** L'effet nouveauté retombe, le premier usage imprévu arrive, les cas limites se manifestent. |
| **6 mois** | **Ce qui fatigue.** La routine s'installe, la maintenance et les tâches répétitives pèsent sur l'opérateur. |
| **9 mois** | **Ce qui lâche.** Renouvellements, changements de tarif ou d'API, départ d'un prestataire, dette accumulée. |

Offre saisonnière, projet jetable, engagement sur plusieurs années : donnez votre horizon, les trois jalons se décalent en conséquence.

### Les 3 axes d'inspection

1. **Ce qui casse** : cas limites, donnée vide ou hors format, premier usage imprévu, changement de contexte ou de version.
2. **Ce qui bloque** : goulots d'étranglement et dépendances uniques (une personne, un prestataire, une API tierce, une extension fragile, un savoir-faire non écrit).
3. **Ce qui s'use** : charge réelle de maintenance, tâches répétitives qui découragent, dette technique, éditoriale ou organisationnelle.

### Les 3 règles de restitution

- **Constaté ou supposé.** Chaque point est marqué **[constaté]** (visible dans les éléments fournis) ou **[supposé]** (plausible, à vérifier). Le Talleyrand n'invente jamais un risque pour remplir une case, et pose une question s'il manque une information décisive.
- **Gravité et échéance.** *Bloquant* (arrêt, perte de données, rupture irréversible), *pénalisant à moyen terme* (dégradation progressive, coût qui monte) ou *point de vigilance* (à surveiller). Chaque point est situé à 3, 6 ou 9 mois.
- **Parade minimale.** La solution la plus simple pour chaque faille, sans ajouter ni dépendance, ni outil, ni tâche récurrente. Supprimer, simplifier ou documenter plutôt qu'ajouter.

Chaque point se termine par un **« En clair »** : deux phrases, sans jargon, compréhensibles par quelqu'un qui n'est pas technicien.

## Ce que vous obtenez

Un rapport en trois parties :

1. **Verdict de longévité** : une ligne par horizon (3, 6 et 9 mois).
2. **Ce qui se passe sous le toit** : trois points classés par gravité décroissante, un par axe de préférence. Un 4e ou un 5e point n'apparaît que s'il est bloquant. Chaque point détaille l'axe, la gravité, l'échéance, la nature (constaté ou supposé), le constat, l'impact en production, la parade minimale et l'« En clair ».
3. **Ce qui est déjà solide** : trois éléments au plus, pour éviter de toucher à ce qui marche.

Un axe sain se dit en une ligne : le Talleyrand ne fabrique pas une faille pour équilibrer le rapport.

## Installation

Le skill tient dans un seul fichier : [`SKILL.md`](./SKILL.md).

- **Claude.ai** : importez le skill depuis les paramètres des Skills (dossier `talleyrand/` contenant `SKILL.md`, au format zip).
- **Claude Code** : copiez le dossier dans votre répertoire de skills.

```bash
mkdir -p ~/.claude/skills/talleyrand
cp SKILL.md ~/.claude/skills/talleyrand/
```

## Utilisation

Fournissez les éléments réels (fichiers, captures, description du processus, architecture) : le Talleyrand n'observe que ce qu'on lui donne. Quelques exemples :

```text
Est-ce que ça va tenir ? Voici mon architecture : index.html, sw.js, manifest.json.
```

```text
Audit de robustesse de mon offre avant lancement. Horizon : 12 mois.
```

```text
Qu'est-ce qui va casser dans ce processus éditorial une fois l'effet nouveauté retombé ?
```

## Licence

MIT. Utilisez-le, adaptez-le, partagez-le.

## Auteur

[Bruno Laforêt](https://github.com/brunolaforet)
