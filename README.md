# Salle de marché Claude

**Quatre agents Claude analysent ton marché, se contredisent, puis votent : ACHETER, ATTENDRE ou PASSER.** Tu tapes « démarre la salle », et elle tourne.
Outil gratuit de [@tradingtchaba](https://www.instagram.com/tradingtchaba/).

| Agent | Son travail |
|---|---|
| 🔭 Le guetteur | repère les volumes anormaux |
| 📰 L'actu | comprend pourquoi le prix bouge |
| 🎯 Le stratège | propose l'entrée, la sortie et le stop |
| 🛑 Le sceptique | attaque chaque trade, cherche toutes les raisons de ne pas le prendre |

## 1. Avant de commencer (une seule fois)

**Claude Code**, l'outil d'Anthropic qui fait tourner tout ça. Il demande un abonnement Claude payant (Pro ou plus).

- **Windows** : ouvre PowerShell (menu Démarrer, tape « PowerShell ») et colle cette ligne :
  ```
  irm https://claude.ai/install.ps1 | iex
  ```
- **Mac** : ouvre Terminal et colle cette ligne :
  ```
  curl -fsSL https://claude.ai/install.sh | bash
  ```

**Python 3** : installe-le depuis [python.org/downloads](https://www.python.org/downloads/). Sur Windows, coche **« Add python.exe to PATH »** au début de l'installation.

## 2. Démarrer

1. **Télécharge l'outil** : bouton vert **Code** en haut de cette page, puis **Download ZIP**. Dézippe le dossier où tu veux.
2. **Lance-le** :
   - **Windows** : double-clique sur **DEMARRER** (le fichier `DEMARRER.bat`), dans le dossier.
   - **Mac** : ouvre Terminal, tape `cd ` (avec l'espace), glisse le dossier dans la fenêtre, Entrée. Puis tape `claude "démarre la salle"` et Entrée.
3. **La première fois**, Claude demande si tu fais confiance à ce dossier : réponds oui.

C'est tout. La salle démarre sur l'or (journée, risque 0,5 % par trade) et lance sa première séance. Compte une à trois minutes : les quatre agents travaillent l'un après l'autre.

## 3. Ce que tu peux taper

| Tu tapes | Tu obtiens |
|---|---|
| `/salle` | une nouvelle séance |
| `/loop 30m /salle` | une séance toutes les 30 minutes, tant que la fenêtre reste ouverte |
| `passe sur le Nasdaq` | la salle change de marché (or, Nasdaq, CAC 40, euro / dollar, bitcoin...) |
| `style swing, risque 1 %` | la salle change ton style (scalping, intraday, swing) et ton risque par trade |

## Ce que tu reçois

À chaque séance : ce que le guetteur a vu, ce que dit l'actu, le plan du stratège (entrée, sortie, stop), les objections du sceptique, puis le vote : **ACHETER, ATTENDRE ou PASSER**. Le rapport est enregistré dans `rapports/`.

## Un souci ?

- **« claude n'est pas reconnu »** : Claude Code n'est pas installé, ou la fenêtre était déjà ouverte pendant l'installation. Refais la partie 1, ferme tout, relance.
- **« Python est introuvable »** : installe Python (partie 1) en cochant « Add python.exe to PATH », puis relance.
- **Windows affiche un avertissement sur `DEMARRER.bat`** : c'est un simple fichier texte, tu peux l'ouvrir avec le Bloc-notes pour le lire. Tu peux aussi t'en passer : dans le dossier, clique dans la barre d'adresse, tape `cmd`, Entrée, puis tape `claude`.
- **Claude demande une autorisation** : il veut lancer `outils/marche.py` ou enregistrer un fichier dans ce dossier. Réponds oui.
- **Pas de données pour un marché** : il est peut-être fermé, ou le nom n'est pas reconnu. Essaie un autre nom, ou son symbole.
- **Autre chose** : écris ton problème à Claude, tel quel. Il connaît ce dossier.

## À savoir

- Aucun abonnement de données, aucune clé, aucun compte de courtier : les prix viennent de Yahoo Finance, publics et gratuits, parfois en retard de quelques minutes.
- L'outil **ne passe aucun ordre** et ne se connecte à aucun courtier.
- **Ce n'est pas un conseil en investissement.** Le trading peut faire perdre de l'argent. C'est toi qui décides, toujours.

## Ce qu'il y a dedans

| Fichier ou dossier | À quoi il sert | Tu y touches ? |
|---|---|---|
| `DEMARRER.bat` | lance l'outil sur Windows, en double-cliquant | oui, pour démarrer |
| `README.md` | cette page | à lire |
| `CLAUDE.md` | les règles que Claude suit dans ce dossier | non |
| `.claude/` | les 4 agents, la commande `/salle` et les autorisations ([détail](.claude/README.md)) | non |
| `outils/` | récupère prix et volumes ([détail](outils/README.md)) | non |
| `rapports/` | chaque séance y est enregistrée ([détail](rapports/README.md)) | à lire |
| `config.exemple.json` | modèle de réglages. Claude crée ton `config.json` au premier démarrage | non |
| `LICENSE` | licence MIT : tu peux modifier et partager | non |

Licence MIT.
