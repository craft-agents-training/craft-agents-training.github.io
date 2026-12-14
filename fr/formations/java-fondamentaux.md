# Java et programmation orientée objet

> Modéliser un petit domaine en classes qui collaborent, l'écrire en Java, le tester avec JUnit et savoir
> l'expliquer sans IA.

| | |
|---|---|
| **Public** | Étudiants de 2e année de cursus informatique |
| **Prérequis** | Algorithmique dans un premier langage : variables, conditions, boucles, fonctions, tableaux |
| **Durée** | 30 h, dont 22 h de cours (conçue en 2026 pour un module de 2e année de bachelor), ajustable |
| **Format** | Intra : présentiel dans vos locaux, distanciel synchrone ou mixte |
| **Outils** | Java 25 (dernière version LTS), Maven, JUnit, Mockito, ArchUnit, git |
| **Tarif** | Sur devis |
| **Délai d'accès** | 15 jours ouvrés après votre accord, ou à la date fixée par le calendrier de l'école |

## Objectifs

À la fin de la formation, le participant sait :

- écrire, lancer et corriger un programme Java dans un projet Maven, en lisant l'erreur du compilateur ou la trace
  d'exception ;
- modéliser un petit domaine (5 à 8 classes) et le dessiner en diagramme de classes ;
- écrire une classe qui garde son état cohérent : constructeur, visibilité, invariants, objet valeur ;
- prédire, schéma mémoire à l'appui, l'effet d'une affectation, d'un passage en paramètre, de `==`, `equals`,
  `null` et `static` ;
- choisir entre composition, interface et héritage, et justifier ce choix ;
- écrire des tests JUnit qui vérifient un comportement, cas d'erreur compris ;
- améliorer un code sans changer son comportement, tests verts à chaque pas ;
- traiter une collection en style déclaratif (`Stream`, `Optional`) ;
- expliquer à l'oral, sans IA, n'importe quelle ligne de son code et le choix qu'elle porte.

## Programme

| Chapitre | Notions principales | Durée |
|---|---|---|
| Mise en route | Poste installé à l'avance et vérifié en séance, binômes pilote et copilote | 0,5 h |
| 1. De son premier langage à Java | JDK et JVM, types, conditions, boucles, tableaux, méthodes, projet Maven, erreurs du compilateur | 2 h |
| 2. Classes et instances | Objet, état et comportement, cartes CRC, constructeur, `this`, diagramme de classe | 2 h |
| 3. Références et mémoire | Pile et tas, référence, `null`, débogueur, `==` et `equals`, `static` | 2 h |
| 4. Encapsulation | Invariant, `private`, *tell, don't ask*, objet valeur, `record`, `enum` | 2 h |
| 5. Composition et collections | Composition, `List`, `Map`, génériques, loi de Déméter | 2 h |
| 6. Interfaces et polymorphisme | Interface, liaison dynamique, remplacer une cascade de `if` par des objets | 2,5 h |
| 7. Héritage | `extends`, classe abstraite, substitution de Liskov, composition plutôt qu'héritage | 1,5 h |
| 8. Exceptions | `try`-with-resources, exceptions vérifiées ou non, exception métier | 1 h |
| 9. Tester son code | JUnit, doublures de test, Mockito, démonstration du TDD | 2,5 h |
| 10. Code propre et refactoring | Nommer, extraire une méthode, odeurs de code, refactorer par petits pas | 1,5 h |
| 11. Cinq questions de conception | Principes SOLID, test d'architecture avec ArchUnit | 1 h |
| 12. `Stream` et `Optional` | `filter`, `map`, `sorted`, `toList`, référence de méthode, `Optional` | 1,5 h |
| 13. Style fonctionnel | Fonction pure, interfaces fonctionnelles, `groupingBy`, interfaces scellées | en autonomie |

Durées estimées, ajustées après les premières séances. Les 8 h hors cours couvrent la présentation, le test de
positionnement, les contrôles, le suivi du projet, une séance de programmation en direct et la soutenance.

## Méthode

- Séquences de 30 minutes : 10 minutes d'explication, pendant lesquelles le groupe prédit ce que le code va
  afficher, puis un exercice en binôme et sa correction. Jamais plus de 10 minutes sans coder.
- Chaque exercice est un petit projet Maven livré avec ses tests JUnit : le participant sait seul s'il a fini.
  Trois niveaux par exercice : un socle, une aide guidée, un « pour aller plus loin ».
- Des cas concrets connus de tous : le panier d'un site marchand, puis la livraison de repas.
- Les idées fausses (référence et valeur, `==` et `equals`, `null`, `static`) font l'objet de questions votées,
  débattues entre voisins, puis expliquées.

## Évaluation

- Test de positionnement non noté à la première séance.
- Deux contrôles continus de 30 minutes, sur papier et sans machine : un QCM et un exercice court (prédire une
  sortie, écrire une classe ou un test).
- Projet, puis soutenance avec questions individuelles sur une partie du code que le participant n'a pas présentée.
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
