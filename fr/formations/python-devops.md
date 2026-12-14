# Python pour l'automatisation DevOps

> Écrire seul un outil Python en ligne de commande qui automatise une tâche d'exploitation, et le rendre fiable
> en intégration continue.

| | |
|---|---|
| **Public** | Développeurs, ingénieurs d'exploitation et DevOps, étudiants de cursus informatique |
| **Prérequis** | Utiliser un terminal et les bases de git. Aucune connaissance de Python exigée |
| **Durée** | 21 h (version donnée en 2026 en 3e année de bachelor DevOps), ajustable jusqu'à 35 h |
| **Format** | Intra : présentiel dans vos locaux, distanciel synchrone ou mixte. Séquences de 1 h 30 |
| **Tarif** | Sur devis |
| **Délai d'accès** | 15 jours ouvrés après votre accord, ou à la date fixée par le calendrier de l'école |

## Objectifs

À la fin de la formation, le participant sait :

- manipuler les structures de données, gérer les erreurs par exceptions et déboguer à partir d'une traceback ;
- lire et écrire des fichiers texte, JSON et CSV, sans piège d'encodage ;
- construire une interface en ligne de commande (`argparse`) avec journalisation et codes de sortie exploitables
  en CI ;
- isoler ses dépendances (`venv`), manipuler fichiers et dossiers, lancer des commandes système (`subprocess`) ;
- interroger une API REST avec délais d'attente, reprises sur erreur et alertes ;
- structurer, packager et tester son code (modules, annotations de type, `pyproject.toml`, `pytest`, `ruff`).

## Programme

| Module | Contenu |
|---|---|
| 1. Bases et exceptions | Types, structures de données, fonctions, exceptions, lecture d'une traceback |
| 2. Fichiers, JSON et CSV | Lecture et écriture, encodages, validation d'un fichier d'entrée |
| 3. Ligne de commande et journalisation | `argparse`, `logging`, codes de sortie lus par un pipeline |
| 4. Environnement et système | `venv`, `os`, `shutil`, `subprocess` |
| 5. API REST | `requests` : timeout, retry, codes HTTP, jeton, webhook d'alerte |
| 6. Structuration, packaging et tests | Modules, annotations de type, `pyproject.toml`, `pytest`, `ruff` |

## Un cas réel en fil rouge

Les participants construisent pas à pas un outil de contrôle de santé d'un parc de serveurs. Il lit un inventaire
CSV, interroge chaque service (`ping`, `GET /health`, version déployée), produit un rapport JSON, alerte sur
Discord ou Slack et renvoie un code de sortie qui bloque le pipeline si un service est KO. Il couvre quatre usages
du métier : smoke test après déploiement, inventaire versionné comme source de vérité, état du parc pendant
l'astreinte, écart entre la version en production et la dernière release.

## Méthode

- Deux tiers de pratique, un tiers de théorie, dans chaque séance.
- Chaque notion part d'un problème du métier, que les participants cherchent à résoudre avant qu'elle soit
  formalisée.
- Travaux pratiques en notebooks, découpés en étapes minutées ; chaque étape a sa vérification automatique
  (OK / KO).
- Une version de référence du fil rouge est étiquetée à chaque étape : un participant absent ou en retard repart du
  bon état.
- Une séance de programmation en direct construit une application complète à partir d'un dépôt vide.

## Évaluation

- Test de positionnement non noté à la première séance : il règle le niveau du cours.
- Contrôles continus en QCM, sur papier et sans machine, en deux sujets distribués en alternance.
- Projet de groupe (2 ou 3 participants) sur un autre cas d'entreprise que le fil rouge, rendu dans un dépôt git.
  Soutenance : présentation collective, démonstration, puis questions individuelles sur le code.
- Note sur 20 par participant. Attestation de fin de formation quand la formation est commandée en direct.

## Accessibilité

Le formateur est le référent handicap. Un échange préalable avec le participant, et avec le référent de
l'entreprise ou de l'école s'il existe, identifie les besoins. Adaptations possibles : rythme, supports transmis à
l'avance et lisibles par les outils d'accessibilité, temps majoré aux évaluations, distanciel. Quand une adaptation
dépasse ces moyens, le participant est orienté vers les ressources spécialisées (Agefiph, Ressource Handicap
Formation).

## Demander un devis

Écrivez à [pro.valentindumas@gmail.com](mailto:pro.valentindumas@gmail.com) en précisant le public, le nombre de
participants, le volume horaire souhaité et la période. Le programme est ajusté à votre besoin avant signature.

[Toutes les formations](../index.md) · [Conditions générales de vente](../cgv.md)
