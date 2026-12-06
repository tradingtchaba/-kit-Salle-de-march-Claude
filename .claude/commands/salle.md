---
description: Lance une séance de la salle de marché (4 agents, puis vote ACHETER / ATTENDRE / PASSER)
---

Lance une séance de la salle de marché. Suis ces étapes dans l'ordre.

1. **Données.** Lance `python outils/marche.py` (sur Mac : `python3`). Garde le JSON. Si `marche_ferme` est vrai pour un marché, dis-le tout de suite : la séance analyse alors la dernière séance connue et le vote ne peut pas être ACHETER.
2. **Guetteur et actu en même temps.** Lance les agents `guetteur` et `actu` en parallèle (outil Task / Agent), en leur donnant le JSON complet et le contenu de `config.json`.
3. **Stratège.** Donne au `stratege` le JSON, `config.json` et les deux rapports précédents.
4. **Sceptique.** Donne au `sceptique` TOUT ce qui précède, plan du stratège compris. Il doit attaquer.
5. **Le vote.** Chaque agent a donné un vote final (ACHETER, ATTENDRE ou PASSER) avec une raison d'une phrase. Règle de décision :
   - ACHETER (ou VENDRE à découvert si le stratège propose une vente) seulement si au moins 3 agents sur 4 sont d'accord ET que le sceptique n'a pas trouvé d'objection « bloquante ».
   - Sinon ATTENDRE si au moins 2 agents voient un intérêt, sinon PASSER.
6. **Le rapport.** Écris `rapports/AAAA-MM-JJ_HHMM.md` (heure locale) et affiche-le :

```
# Salle de marché · <marché> · <date heure>
## Décision : <ACHETER | VENDRE | ATTENDRE | PASSER>
| Agent | Vote | Pourquoi |
|---|---|---|
| Guetteur | ... | ... |
| Actu | ... | ... |
| Stratège | ... | ... |
| Sceptique | ... | ... |
## Le plan (si ACHETER ou VENDRE)
Entrée ... · Stop ... · Objectif ... · Risque ... % du compte
## Ce qui ferait changer d'avis
- ...
Analyse automatique, pas un conseil. C'est toi qui décides.
```

N'envoie jamais d'ordre, ne te connecte à aucun courtier. Un marché à la fois si `config.json` en contient plusieurs : un tableau par marché.
