# Salle de marché Claude

**Quatre agents Claude qui analysent l'or, le Nasdaq ou le CAC 40, se contredisent, puis votent : ACHETER, ATTENDRE ou PASSER.**
Kit gratuit de [@tradingtchaba](https://www.instagram.com/tradingtchaba/).

| Agent | Son travail |
|---|---|
| 🔭 Le guetteur | repère les volumes anormaux |
| 📰 L'actu | comprend pourquoi le prix bouge |
| 🎯 Le stratège | propose l'entrée, la sortie et le stop |
| 🛑 Le sceptique | attaque chaque trade, cherche toutes les raisons de ne pas le prendre |

## Démarrer en 3 étapes

1. **Télécharge le kit** : bouton vert **Code** en haut de cette page, puis **Download ZIP**. Dézippe le dossier.
2. **Ouvre le dossier avec [Claude Code](https://claude.com/claude-code)** : dans un terminal, va dans le dossier et tape `claude`. (Ou ouvre-le dans l'app Claude Code.)
3. **Tape : `démarre la salle`**. Claude te pose 3 questions (quel marché, ton style, ton risque) et lance la première séance.

Ensuite : `/salle` pour une nouvelle séance, ou `/loop 30m /salle` pour une séance toutes les 30 minutes.

Il te faut seulement Claude Code et Python 3 (déjà présent sur Mac ; sur Windows : [python.org](https://www.python.org/downloads/)). Aucune clé, aucun compte de courtier.

## Ce que la salle ne fait PAS

- Elle **ne passe aucun ordre** et ne se connecte à aucun courtier.
- Les données viennent de Yahoo Finance : publiques, gratuites, parfois en retard de quelques minutes.
- **Ce n'est pas un conseil en investissement.** Le trading peut faire perdre de l'argent. C'est toi qui décides, toujours.

## Ce qu'il y a dedans

```
CLAUDE.md                 les règles que Claude suit dans ce dossier
.claude/commands/salle.md le déroulé d'une séance et la règle du vote
.claude/agents/           les 4 agents (guetteur, actu, stratege, sceptique)
outils/marche.py          récupère prix et volumes (Python seul, rien à installer)
config.exemple.json       marchés, style, risque
rapports/                 chaque séance y est enregistrée
```

Licence MIT : modifie-le, améliore-le, partage-le.
