# Syllabus — Culture Geek

## 1. Fiche signalétique

| Champ | Valeur |
|---|---|
| Intitulé | Culture Geek |
| Durée | 3 h 30 (0,5 jour) |
| Titres RNCP visés | RNCP37873, RNCP37674, RNCP40573, RNCP41879, RNCP42463, RNCP37680 |
| Blocs optionnels visés | Aucun |
| Version du cours | v1.4.0 |
| Dernière mise à jour | 3 décembre 2026 |

Les titres RNCP visés sont les suivants :

| Code | Titre | Fiche France Compétences |
|---|---|---|
| RNCP37873 | TP - Concepteur développeur d'applications | [fiche](https://www.francecompetences.fr/recherche/rncp/37873/) |
| RNCP37674 | TP - Développeur web et web mobile | [fiche](https://www.francecompetences.fr/recherche/rncp/37674/) |
| RNCP40573 | Expert en informatique et systèmes d'information | [fiche](https://www.francecompetences.fr/recherche/rncp/40573/) |
| RNCP41879 | Consultant en assistance à maîtrise d'ouvrage informatique | [fiche](https://www.francecompetences.fr/recherche/rncp/41879/) |
| RNCP42463 | TP - Technicien supérieur systèmes et réseaux | [fiche](https://www.francecompetences.fr/recherche/rncp/42463/) |
| RNCP37680 | TP - Administrateur d'infrastructures sécurisées | [fiche](https://www.francecompetences.fr/recherche/rncp/37680/) |

## 2. Public visé

Apprenant·e·s inscrit·e·s à l'une des formations préparant l'un des six titres RNCP déclarés ci-dessus. Le module est commun à ces formations ; il ne vise aucun autre public.

## 3. Prérequis

Aucun prérequis technique n'est posé. Le module définit les notions qu'il emploie — ordinateur, documentation, LLM, hacking, hygiène numérique — et part de situations du quotidien.

## 4. Objectifs pédagogiques et contribution au bloc

### 4.1 Objectifs pédagogiques

À l'issue du module, l'apprenant·e est capable de :

- citer des femmes qui ont façonné l'informatique, et expliquer pourquoi elles restent méconnues ;
- définir ce qu'est un ordinateur et reconnaître les ordinateurs qui l'entourent ;
- trouver et lire une documentation, décoder un message d'erreur et poser une bonne question ;
- utiliser l'IA comme un assistant sans nuire à son apprentissage ni à la confidentialité ;
- situer le hacking entre compétence, éthique et loi ;
- appliquer les règles de base de l'hygiène numérique, pour soi et dans son code ;
- adopter les bonnes pratiques qui rendent un développeur fiable.

### 4.2 Contribution aux référentiels RNCP

`config.yaml` ne déclare aucun bloc optionnel (`RNCPBloc: []`). Le module ne couvre aucun bloc dans son intégralité ; il travaille les compétences suivantes, reprises de `RNCP.yaml` :

| Titre | Bloc | Compétence travaillée |
|---|---|---|
| RNCP41879 — Consultant en assistance à maîtrise d'ouvrage informatique | BC03 — Coordination et gestion de projet | Évaluer la pertinence d'une IA générative pour une tâche, les risques et la qualité des résultats |
| RNCP42463 — TP - Technicien supérieur systèmes et réseaux | BC01 — Assurer le support aux utilisateurs | Exploiter l'intelligence artificielle et encadrer son usage |

Pour les autres titres déclarés, le module ne travaille aucune compétence du référentiel.

## 5. Programme minuté

Demi-journée de 3 h 30, pause comprise.

| Horaire | Durée | Séquence | Contenu |
|---|---|---|---|
| 0:00 | 10 min | Accueil et introduction | Présentation des objectifs et du programme ; recueil des représentations initiales. |
| 0:10 | 20 min | Partie 0 — La tech n'existerait pas sans les femmes | Pionnières de l'informatique, contributions, effet Matilda, raisons de leur invisibilité. |
| 0:30 | 20 min | Partie 1 — C'est quoi un ordinateur ? | Concept d'ordinateur, architecture de von Neumann, unités SI et binaires, couches et abstraction. |
| 0:50 | 35 min | Partie 2 — RTFM : la doc, c'est la base | Documentation officielle et Diátaxis, lecture d'une page `man`, décodage des messages d'erreur, recherche efficace, formulation d'une question, canard en plastique. |
| 1:25 | 25 min | Partie 3 — L'IA n'est pas votre amie (mais peut le devenir) | Fonctionnement d'un LLM, limites et risques, usages pertinents, confidentialité, vérification des résultats, règle « d'abord comprendre, ensuite accélérer ». |
| 1:50 | 15 min | Pause | |
| 2:05 | 20 min | Partie 4 — Le hacking : une histoire de chapeaux | Définition du hacker, white/grey/black hat, ingénierie sociale, cadre légal, pratiques légales, OWASP Top 10. |
| 2:25 | 30 min | Partie 5 — Sécurité et hygiène numérique | Mots de passe, gestionnaire, MFA, phishing, mises à jour, sauvegardes 3-2-1, traces et RGPD, secrets, dépendances, moindre privilège, hachage. |
| 2:55 | 20 min | Partie 6 — Bonnes pratiques | Lisibilité et nommage, KISS/DRY/YAGNI, Git, tests, outils, veille, soin de soi, lexique. |
| 3:15 | 15 min | Auto-évaluation et synthèse | Onze questions d'auto-évaluation, retour sur les objectifs, questions ouvertes. |
| **Total** | **3 h 30** | | |

## 6. Méthodes pédagogiques

- Apports interactifs appuyés sur le diaporama, avec alternance de questions et de réponses.
- Questions « 🤔 À vous » posées en séance : les apprenant·e·s cherchent avant que la réponse soit donnée.
- Lecture guidée de pages de manuel et de messages d'erreur, pour apprendre à chercher dans la documentation.
- Exercices de décision : choisir un mot de passe, qualifier un chapeau, décider de l'usage d'une IA.
- Auto-évaluation individuelle en fin de module, suivie d'une correction commentée.

## 7. Moyens

- Support de cours `Readme.md`, qui contient l'intégralité du contenu et les questions.
- Diaporama `slides.md` au format Marp.
- Terminal bash pour rejouer les exemples de documentation en ligne de commande (`man`, `--help`, `git help`).
- Accès aux ressources en ligne citées dans le support (documentation Git, OWASP, haveibeenpwned, etc.).

## 8. Modalités d'évaluation

- Évaluation formative continue : questions « 🤔 À vous » et échanges en séance.
- Auto-évaluation finale : onze questions avec réponses commentées, pour vérifier les acquis.
- Le support ne prévoit pas d'épreuve certificative.

## 9. Accessibilité

- Le support de cours est un document Markdown : texte structuré, lisible par un lecteur d'écran et agrandissable sans perte d'information.
- Le diaporama est fourni au format Marp.
- Les termes techniques anglais sont explicités dans le support (RTFM, LLM, white hat, etc.).

## 10. Ressources

- **Documentation** : [git-scm.com/docs](https://git-scm.com/docs), *Pro Git* (gratuit et traduit en français), [manuel de Bash](https://www.gnu.org/software/bash/manual/).
- **Sécurité** : [cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/), [ANSSI — Guide d'hygiène informatique](https://cyber.gouv.fr/), [haveibeenpwned.com](https://haveibeenpwned.com/), [OWASP](https://owasp.org/).
- **Pratique du hacking légal** : [Root-Me](https://www.root-me.org/), [TryHackMe](https://tryhackme.com/), [Hack The Box](https://www.hackthebox.com/), [YesWeHack](https://www.yeswehack.com/), [HackerOne](https://www.hackerone.com/).
- **Film** : *Les Figures de l'ombre* (2016).

## 11. Mise à jour

Ce syllabus décrit la version **v1.4.0** du cours [Culture Geek](https://github.com/DiginamicAcademy/Cours---Introduction---Culture-Geek). Il est régénéré à chaque version publiée du cours. Dernière mise à jour : 3 décembre 2026.
