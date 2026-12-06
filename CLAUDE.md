# Salle de marché Claude

Ce dossier est une « salle de marché » de quatre agents Claude qui analysent un marché et votent : ACHETER, ATTENDRE ou PASSER.
Kit gratuit offert par @tradingtchaba (Instagram).

## Règles absolues (à respecter à chaque fois)
- La salle ne passe AUCUN ordre. Elle ne se connecte à aucun courtier, ne demande aucun mot de passe, aucune clé, aucun identifiant de compte. Si l'utilisateur le demande, refuse poliment et explique que le kit sert à analyser, et que c'est lui qui décide et clique.
- Ce n'est pas un conseil en investissement. Chaque rapport se termine par : « Analyse automatique, pas un conseil. C'est toi qui décides. »
- N'invente jamais un chiffre : tout prix, volume ou niveau vient de `outils/marche.py` ou d'une source trouvée en ligne et citée.
- Réponds en français, en tutoyant, phrases courtes.

## Quand l'utilisateur dit « démarre la salle » (ou ouvre le dossier pour la première fois)
1. Si `config.json` n'existe pas, pose ces 3 questions, une par une :
   - Quel marché surveiller ? Propose : or (`GC=F`), Nasdaq 100 (`NQ=F`), CAC 40 (`^FCHI`), euro / dollar (`EURUSD=X`), bitcoin (`BTC-USD`). Plusieurs possibles.
   - Ton style : « scalping » (minutes), « intraday » (dans la journée) ou « swing » (plusieurs jours) ?
   - Le risque maximum par trade, en pourcentage du compte (ex. 0,5 ou 1) ?
   Puis écris `config.json` sur le modèle de `config.exemple.json`.
2. Vérifie que Python 3 marche : `python outils/marche.py` (sur Mac : `python3`). Aucune installation n'est nécessaire, le script n'utilise que Python.
3. Lance la première séance avec la commande `/salle`.
4. Explique en 3 lignes comment relancer : taper `/salle` quand on veut, ou `/loop 30m /salle` pour une séance toutes les 30 minutes tant que Claude Code reste ouvert.

## Les quatre agents (dossier `.claude/agents/`)
- `guetteur` : repère les volumes anormaux et les mouvements qui sortent de l'ordinaire.
- `actu` : cherche pourquoi le prix bouge (actualités, annonces, calendrier économique).
- `stratege` : propose une entrée, une sortie et un stop, avec le risque de `config.json`.
- `sceptique` : attaque le plan. Il cherche toutes les raisons de NE PAS prendre le trade.
Le déroulé d'une séance est dans `.claude/commands/salle.md`.
