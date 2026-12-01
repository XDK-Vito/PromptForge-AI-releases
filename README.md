# ⚒️ PromptForge AI — ton idée de logiciel devient un prompt maître pour Claude Code

Logiciel Windows (10 et 11) de **XDK TEAM DEV** : tu décris ton idée en une phrase, PromptForge AI l'analyse, propose
une architecture, choisit les Skills et les agents utiles, puis écrit un **prompt maître** complet, prêt à coller dans
Claude Code.

Tout se fait **sur ton PC**, par des règles et des modèles écrits à la main : pas de compte, pas de clé API, aucun
modèle d'IA distant. Tes idées et tes projets ne quittent pas ton ordinateur.

## Ce qu'il fait

- **Projet** : tu décris l'idée, et tu précises si tu veux (type de logiciel, plateforme, fonctionnalités, contraintes).
- **Analyse** : domaine, utilisateurs, modules, risques. Chaque élément se garde, s'écarte ou se réécrit.
- **Architecture** : stack proposée et justifiée, modèle de données, dossiers. Tout se modifie.
- **Skills** : il lit les Skills **vraiment installés** sur ton PC (`~/.claude/skills` et le dossier de ton projet) et
  propose ceux qui servent. Un Skill pas installé n'est jamais donné comme disponible.
- **Agents** : une équipe proposée parmi 11 profils, tes agents installés, et ceux que tu crées.
- **Prompt Studio** : 16 sections, 3 niveaux de détail. Édition, verrou des sections, versions, comparaison, recherche.
- **Export** : prompt en `.md` ou `.txt`, projet en `.json`, ou dossier complet.
- **Templates** (un par type de logiciel), **historique** et **journal** des actions.
- Une **sauvegarde** de tes projets par jour d'utilisation (les 7 dernières sont gardées).

## Ce qu'il faut

- Windows 10 ou 11 (64 bits). Rien d'autre à installer.
- Claude Code n'est pas obligatoire pour écrire le prompt : il sert ensuite, pour s'en servir.

## Télécharger

Le plus simple : installe-le depuis **XDK Hub** (il le met à jour tout seul).

Sinon :

1. Ouvre la [dernière version](https://github.com/XDK-Vito/PromptForge-AI-releases/releases/latest).
2. Télécharge **`PromptForge-AI.exe`** : il se lance directement, sans installation.
   Tu préfères l'installer (raccourcis, démarrage plus rapide) ? Prends **`PromptForge-AI-Setup.exe`**.
   Les fichiers `.sha256` servent à vérifier le téléchargement.
3. Lance-le. Windows peut afficher « Windows a protégé votre ordinateur » : *Informations complémentaires* ›
   *Exécuter quand même*.

## Clé (essai gratuit de 24 h)

Il faut une **clé** pour utiliser le logiciel : essai gratuit de 24 h, puis **1 mois (5 €)** ou **à vie (15 €)**.

1. Ouvre le logiciel : il affiche le **code de ton PC** (par exemple `ABCD-EFGH-JKLM`). Copie-le.
2. Rejoins le **Discord XDK TEAM DEV** : https://discord.gg/zEC35KSuxt, choisis ta langue, puis va dans la catégorie
   ⚒️ PROMPTFORGE AI, salon 🔑・demande-de-clé.
3. Clique sur « Essai gratuit » (ou « J'ai acheté » après l'achat) et colle ton code PC : le bot t'envoie ta clé tout
   de suite en **message privé**.
4. Colle la clé dans le logiciel et clique sur « Activer la clé ».

Une clé ne marche que sur le PC de son code. Elle est vérifiée sur ton PC : ni ta clé ni ton code ne sont envoyés.

## Ce que le logiciel fait sur Internet

Une seule chose : il lit la liste publique des clés retirées (un fichier de ce compte GitHub). Il n'envoie rien.
Sans connexion, il marche pareil.

## Limites à connaître

- Les prompts sont écrits par des règles, pas par une IA : relis-les avant de t'en servir.
- L'exe n'est pas signé : d'où l'alerte de Windows au premier lancement.
- Supprimer un projet est définitif (seule la sauvegarde du jour permet de revenir en arrière).

## Licences

PromptForge AI utilise des logiciels libres : Electron et Chromium (MIT / BSD), React (MIT), Drizzle ORM (Apache-2.0),
Zod (MIT), Radix UI (MIT), Lucide (ISC), Tailwind CSS (MIT), et les polices Bricolage Grotesque, Geist et JetBrains Mono
(SIL Open Font License). Les prompts que tu crées sont à toi.
