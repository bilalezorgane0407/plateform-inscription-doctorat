# Étude et amélioration du processus de candidature au doctorat

## Analyse du portail GCD et proposition d’un parcours numérique adapté à l’USMBA

**Étudiant : Bilale Zprganr**  
**Filière : IL-G4**  
**Rapport de projet — Usabilité et dématérialisation**

## Résumé

Ce rapport analyse les difficultés d’accès à l’information et de traitement des dossiers de candidature au doctorat, à partir du processus décrit dans les documents GCD fournis et des essais du prototype USMBA Doctorat. Les constats portent notamment sur l’inscription exigée avant la consultation des sujets, la recherche peu guidée, la répétition des saisies, le maintien des échanges papier après le dépôt numérique et les passages successifs entre candidat, service de scolarité, directeur de thèse, laboratoire et CEDoc.

Le prototype étudié améliore plusieurs points du parcours candidat : consultation publique des sujets, recherche multicritère, panier de trois sujets non classés, création du compte après le choix, formulaire adapté au parcours académique, aperçu des pièces et extraction OCR locale. Il sépare également les interfaces de contrôle administratif, d’encadrement, de laboratoire, de CEDoc et d’administration. Ces fonctions rendent le processus plus compréhensible à tester. Elles ne constituent toutefois pas encore un service de production : les comptes et décisions sont de démonstration, les fichiers sont stockés dans le navigateur et aucune authentification externe de document ou notification institutionnelle n’est réalisée.

> **Périmètre et prudence.** Le présent rapport reformule des constats qualitatifs tirés des documents de travail et du prototype. Il ne présente pas de mesure comparative chronométrée, d’audit de sécurité, de validation réglementaire ni de confirmation de la procédure officielle par l’USMBA.

## 1. Contexte et problématique

La candidature au doctorat mobilise plusieurs acteurs et des pièces justificatives nombreuses. Pour une personne qui connaît peu les outils informatiques, l’enchaînement des écrans, des formulaires et des validations peut rendre le parcours difficile à comprendre. Cette difficulté peut décourager une candidature avant même que la personne ait pu examiner les sujets disponibles.

Les documents du processus GCD étudiés dans le projet font apparaître une tension entre le dépôt numérique et l’instruction encore largement manuelle du dossier : le candidat saisit et transmet des informations, puis les pièces doivent être examinées par différents acteurs. Lorsque les mêmes informations sont ressaisies ou que le dossier circule entre plusieurs services, les retards et les goulots d’étranglement deviennent possibles.

### Question de recherche

**Comment faciliter la compréhension et le suivi d’une candidature au doctorat tout en réduisant les saisies répétées et les ruptures entre dépôt numérique, contrôle administratif et décisions des acteurs ?**

### Objectifs du rapport

- Décrire le processus métier et les difficultés observées dans les documents GCD.
- Comparer ce processus avec le parcours proposé et effectivement présent dans le prototype.
- Expliquer la valeur ajoutée attendue pour chaque tâche numérique.
- Présenter les activités UML au niveau conceptuel et au niveau implémenté.
- Préciser les conditions nécessaires pour envisager une intégration réelle.

## 2. Démarche d’analyse

L’analyse suit quatre étapes : lecture des documents de processus fournis dans le ZIP, description du parcours manuel et de ses acteurs, examen des interfaces du prototype, puis comparaison des tâches et des données. La comparaison est fonctionnelle et qualitative : elle identifie ce qui est documenté ou visible dans les interfaces, mais ne mesure pas les temps de traitement ni le taux d’erreur.

Deux niveaux sont distingués dans tout le rapport :

1. **Processus métier conceptuel** : les tâches et décisions nécessaires, indépendamment d’un logiciel.
2. **Processus applicatif implémenté** : les écrans et comportements effectivement présents dans le prototype local.

## 3. Processus étudié et problèmes relevés

### Parcours métier résumé

Le processus étudié comprend la consultation des sujets, le choix par le candidat, la constitution et le contrôle du dossier, l’évaluation scientifique par l’encadrant, l’examen de la capacité d’accueil par le laboratoire, puis les opérations du CEDoc telles que la programmation des entretiens et la délibération. En cas de pièce incomplète, une correction doit revenir au candidat avant la poursuite de l’instruction.

### Problèmes et effets possibles

| Constat de l’analyse | Difficulté pour l’utilisateur ou l’acteur | Conséquence possible |
|---|---|---|
| La création de compte intervient avant que le candidat puisse explorer les sujets dans le parcours initial étudié. | L’utilisateur doit fournir des données sans avoir encore confirmé son intérêt. | Abandon précoce et création de comptes sans candidature. |
| La recherche exige de connaître des noms ou des périmètres précis. | Un candidat novice ne sait pas nécessairement quel laboratoire, établissement ou encadrant rechercher. | Sujets pertinents difficiles à découvrir. |
| Le dépôt numérique coexiste avec des pièces papier et des vérifications successives. | Le candidat ne sait pas toujours si le fichier transmis suffit ou s’il doit encore remettre un dossier physique. | Doubles démarches et déplacements évitables. |
| Plusieurs acteurs interviennent sans vue commune facilement lisible. | L’état du dossier et l’action attendue peuvent être difficiles à repérer. | Relances, files d’attente et goulots d’étranglement. |
| Les dossiers peuvent contenir de nombreuses pièces. | Ouvrir et comparer chaque pièce demande du temps au vérificateur. | Contrôle manuel long et risque d’oubli. |
| Les parcours LMD, ingénieur et diplômes étrangers ne suivent pas exactement la même logique documentaire. | Une liste uniforme peut demander des pièces non pertinentes ou omettre une pièce nécessaire. | Dossier incomplet ou charge inutile pour le candidat et le service. |

Ces éléments sont des constats de conception issus de l’analyse menée pour le projet. Leur fréquence et leur impact réel doivent être mesurés auprès des utilisateurs et des services concernés avant toute décision institutionnelle.

## 4. Comparaison avec le parcours existant

Le tableau distingue les éléments relevés dans les documents et les fonctions visibles dans le prototype. La colonne « effet attendu » formule une hypothèse d’amélioration, et non un résultat mesuré.

| Dimension | Processus GCD/documenté et pratique décrite | Prototype de démonstration | Effet attendu / point à vérifier |
|---|---|---|---|
| Découverte des sujets | Accès à l’information conditionné par l’inscription dans le parcours étudié. | Catalogue accessible en mode visiteur. | Permettre d’examiner les possibilités avant de créer un compte ; tester si les candidats trouvent plus vite un sujet adapté. |
| Recherche | Repérage dépendant de connaissances préalables sur l’université, le laboratoire ou l’encadrant. | Recherche textuelle dans les informations présentées sur les sujets, avec filtres. | Réduire les recherches infructueuses ; vérifier la qualité des filtres auprès de novices. |
| Sélection | Le candidat doit comprendre les modalités de choix avant de débuter sa candidature. | Panier jusqu’à trois sujets, choix simultané et sans classement ; compte proposé après le panier. | Clarifier l’intention de candidature et éviter une inscription sans objectif. |
| Pièces | Dépôt numérique et contrôle par plusieurs acteurs ; des étapes papier sont décrites dans la procédure étudiée. | Téléversement, aperçu navigateur et état de contrôle par pièce. | Rendre visible ce qui a été reçu et ce qui reste à faire ; la suppression réelle du papier nécessite une validation officielle. |
| Lecture des documents | Vérification principalement humaine. | OCR dans le navigateur sur image ou pages PDF, avec texte extrait à comparer à l’original. | Aider à lire et à repérer l’information ; ne confirme pas l’authenticité et ne remplace pas l’agent. |
| Décisions | Les opérations sont réparties entre candidat, scolarité, encadrant, laboratoire et CEDoc. | Espaces distincts et actions de démonstration par rôle. | Clarifier la responsabilité de chaque étape ; tester les droits et les périmètres avant une version réelle. |
| Suivi et retours | Le suivi peut dépendre de transmissions et échanges entre services. | Statuts, historique et messages visibles dans le prototype. | Donner une meilleure visibilité au candidat ; les notifications institutionnelles ne sont pas connectées. |

La comparaison fait ressortir une amélioration de conception de l’accès et de la visibilité des tâches. Elle ne prouve pas encore une diminution effective des délais : cette conclusion nécessite un test utilisateur comparatif avec des tâches définies, des participants et des mesures consignées.

## 5. Tâches proposées et valeur ajoutée

Pour chaque fonctionnalité, la question reste : **« Que résout cette tâche et quelle est sa valeur ajoutée ? »**

| Tâche | Problème traité | Valeur attendue | Comment l’évaluer |
|---|---|---|---|
| Consulter les sujets en visiteur | Inscription trop précoce pour découvrir l’offre. | Décision de poursuivre prise avec plus d’information. | Observer si un nouvel utilisateur trouve et comprend un sujet sans aide. |
| Rechercher par plusieurs critères | Dépendance à la connaissance préalable des structures. | Découverte plus simple des sujets par domaine, établissement, laboratoire ou encadrant. | Donner une tâche de recherche à des étudiants novices et noter réussite, erreurs et temps. |
| Mettre les sujets dans le panier | Difficulté à garder en mémoire les choix pendant l’exploration. | Sélection claire, limitée à trois sujets, avant l’ouverture du compte. | Vérifier si les utilisateurs comprennent le nombre maximum et l’absence de classement. |
| Adapter la liste de pièces au parcours | Différences entre LMD, ingénieur et diplômes étrangers. | Dossier plus pertinent pour le parcours sélectionné. | Faire valider chaque liste par les responsables administratifs et des candidats concernés. |
| Lire une pièce avec OCR et aperçu | Temps consacré à repérer manuellement des informations dans chaque fichier. | Aide à la lecture et comparaison plus rapide par l’agent. | Comparer l’extraction à un corpus anonymisé, relever erreurs, pages non lues et corrections humaines. |
| Enregistrer une correction avec motif | Le candidat peut recevoir une consigne imprécise ou incomplète. | Demande de correction compréhensible et actionnable. | Vérifier que le candidat sait précisément quelle pièce remplacer et comment. |
| Séparer les espaces d’acteurs | Confusion des responsabilités et des décisions. | Chaque acteur voit les actions de son rôle. | Tester les droits d’accès, les dossiers visibles et l’enregistrement des décisions. |
| Afficher le statut et l’étape suivante | Manque de visibilité sur l’avancement du dossier. | Réduire l’incertitude et les demandes de renseignement. | Vérifier que les utilisateurs comprennent l’état et savent quelle action vient ensuite. |

## 6. Améliorations d’utilisabilité et guide visuel

Le prototype met en œuvre plusieurs choix destinés à faciliter l’usage : démarrage visiteur, filtres, panier visible, étapes de candidature, listes de pièces adaptées au parcours, aperçus des fichiers, erreurs formulées en langage simple, statut par document et espaces séparés. Ces choix doivent être évalués auprès d’étudiants ayant différents niveaux de maîtrise numérique, notamment sur téléphone et petit écran.

### Guide visuel du parcours et des espaces

Les captures ci-dessous proviennent du prototype fourni. Les données d’identité et de dossier visibles sur les écrans ont été masquées dans les copies insérées. L’OCR aide à lire un document, mais ne certifie ni son origine ni son authenticité.

#### Catalogue public des sujets

Le catalogue présente les sujets ouverts avec une recherche libre et un filtre par domaine. La consultation est possible en mode visiteur. Le candidat explore les sujets avant de créer un compte et recherche sans connaître le nom exact d’un laboratoire ou d’un professeur.

![Catalogue public des sujets](captures-guide/01-catalogue-sujets.png)

#### Fiche détaillée d’un sujet

La fiche rassemble le résumé, le laboratoire, les places disponibles et les prérequis. Le candidat vérifie si le sujet correspond à son parcours avant de le sélectionner.

![Fiche détaillée d’un sujet](captures-guide/02-fiche-sujet.png)

#### Panier de trois sujets

Le panier récapitule trois sujets sélectionnés simultanément, sans classement par préférence. Le candidat vérifie ses choix avant de poursuivre.

![Panier de trois sujets](captures-guide/03-panier-trois-sujets.png)

#### Création du compte candidat

Le formulaire présente les informations demandées et rappelle que le panier est conservé. La création du compte intervient après la sélection des sujets. Il s’agit d’un écran de démonstration.

![Création du compte candidat](captures-guide/04-creation-compte-candidat.png)

#### Profil et parcours académique

L’étape distingue les parcours LMD, ingénieur et diplôme étranger, puis demande les informations correspondantes. La liste des pièces peut être adaptée au parcours déclaré. L’identité dans l’en-tête a été masquée.

![Profil et parcours académique](captures-guide/05-profil-parcours-academique.png)

#### Checklist personnalisée des pièces

La checklist affiche les pièces attendues, leur caractère obligatoire et les options de dépôt ou d’aide OCR. Le candidat voit ce qui manque et agit pièce par pièce. L’identité de démonstration a été masquée.

![Checklist personnalisée des pièces](captures-guide/06-checklist-pieces.png)

#### Lecture OCR assistée

La fenêtre présente un texte reconnu et un indicateur de confiance. L’écran précise que l’OCR ne prouve pas l’authenticité. Le texte peut être relu et corrigé avant enregistrement ; les données OCR ont été masquées.

![Lecture OCR assistée](captures-guide/07-lecture-ocr.png)

#### États de vérification d’une pièce

Après le dépôt, l’interface distingue le texte OCR, la confirmation du candidat, la vérification de l’émetteur et l’examen humain. Le candidat voit les contrôles qui restent à effectuer ; les données identifiantes ont été masquées.

![États de vérification d’une pièce](captures-guide/08-etats-verification-piece.png)

#### Contrôle administratif des pièces

L’agent ouvre un dossier, examine l’aperçu du document et peut valider, demander une correction ou transmettre pour examen complémentaire. Cette vue montre le rôle du contrôle humain. L’identité, les numéros et l’image de la pièce ont été masqués.

![Contrôle administratif des pièces](captures-guide/09-controle-administratif.png)

#### Aide à l’adéquation aux critères

L’écran compare le profil déclaré et les critères publiés pour les sujets. Il indique les informations manquantes sans rejet automatique. Le diagnostic aide à compléter le dossier, sans remplacer la décision humaine.

![Aide à l’adéquation aux critères](captures-guide/10-aide-adequation.png)

#### Récépissé numérique de dépôt

Le récépissé récapitule le dépôt et les sujets choisis. Les données personnelles et le code QR ont été masqués. Un accusé visible facilite le suivi de la candidature.

![Récépissé numérique de dépôt](captures-guide/11-recu-depot.png)

#### Suivi de la candidature

La page affiche l’étape en cours, la prochaine action et la chronologie d’instruction. Le candidat comprend qui doit agir et peut suivre l’avancement.

![Suivi de la candidature](captures-guide/12-suivi-candidature.png)

#### Espace de l’encadrant

L’encadrant consulte les candidatures liées à son sujet et formule un avis scientifique motivé. L’action et la responsabilité du rôle sont visibles ; les identifiants sont masqués.

![Espace de l’encadrant](captures-guide/13-espace-encadrant.png)

#### Espace du laboratoire

Le laboratoire examine la capacité d’accueil sujet par sujet et peut confirmer une place, déclarer une indisponibilité ou demander un complément. Une décision sur un sujet n’empêche pas nécessairement l’examen des autres choix.

![Espace du laboratoire](captures-guide/14-espace-laboratoire.png)

#### Espace du CEDoc

Le CEDoc prépare un entretien en choisissant une date, une heure et un lieu, puis peut notifier le candidat. Les champs guidés limitent les erreurs et l’état de convocation est visible.

![Espace du CEDoc](captures-guide/15-espace-cedoc.png)

#### Tableau de bord administratif

Le tableau de bord présente des indicateurs et les règles de campagne configurables. Les valeurs sont celles d’une démonstration et ne constituent pas des résultats mesurés.

![Tableau de bord administratif](captures-guide/16-tableau-de-bord-administration.png)
## 7. Processus métier et processus applicatif

### UML 1 — Activité métier conceptuelle

Ce diagramme décrit les tâches attendues sans imposer d’outil informatique. Il rend visible la boucle de correction et les responsabilités des acteurs.

```plantuml
@startuml
title Activité métier conceptuelle — candidature doctorale
|Candidat|
start
:Consulter les sujets;
:Choisir jusqu'à trois sujets;
if (Compte candidat existant ?) then (oui)
else (non)
  :Créer son compte après avoir choisi;
endif
:Déclarer son parcours académique;
:Constituer le dossier adapté au parcours;
|Service de scolarité|
:Contrôler chaque pièce;
while (Pièce à corriger ?) is (oui)
  :Indiquer le motif et la correction attendue;
  |Candidat|
  :Remplacer ou compléter la pièce;
  |Service de scolarité|
  :Contrôler à nouveau la pièce;
endwhile (non)
|Directeur de thèse|
:Examiner l'adéquation scientifique par sujet;
:Enregistrer un avis motivé;
|Laboratoire|
:Évaluer la capacité d'accueil par sujet;
|CEDoc|
:Organiser l'entretien et la délibération;
:Arrêter une décision;
|Candidat|
:Consulter la décision et la suite du parcours;
stop
@enduml
```

### UML 2 — Activité de l’application effectivement implémentée

Ce diagramme représente le prototype local livré. Il ne doit pas être confondu avec une application institutionnelle connectée.

```plantuml
@startuml
title Activité applicative — prototype local USMBA Doctorat
|Visiteur / candidat|
start
:Ouvrir le catalogue public;
:Rechercher et sélectionner jusqu'à trois sujets;
:Continuer vers connexion ou création de compte candidat;
:Choisir un parcours et compléter le formulaire;
:Téléverser PDF ou image;
|Prototype navigateur|
:Conserver le panier et le dossier en stockage local;
:Conserver le fichier dans IndexedDB;
if (Lancer l'OCR ?) then (oui)
  :Rendre les pages PDF ou lire l'image;
  :Extraire du texte français/arabe;
  :Afficher le texte et la confiance OCR;
  |Candidat|
  :Comparer le résultat avec la pièce;
endif
:Soumettre le dossier de démonstration;
|Agent de scolarité|
:Ouvrir le dossier et l'aperçu disponible;
:Enregistrer validation ou demande de correction;
|Directeur / laboratoire / CEDoc|
:Enregistrer l'avis, la capacité ou la programmation;
|Prototype navigateur|
:Enregistrer statuts et décisions localement;
:Afficher la confirmation dans l'interface;
stop
note right
Comptes de test; pas de Firebase,
pas de notification réelle,
pas de vérification externe d'authenticité.
end note
@enduml
```

### Modèle conceptuel des données

| Entité conceptuelle | Données principales | Relations et règles métier |
|---|---|---|
| Candidat | Identité déclarée, coordonnées, parcours académique | Peut préparer plusieurs candidatures ; chaque candidature appartient à un candidat. |
| Sujet | Intitulé, domaine, établissement, laboratoire, encadrant, prérequis, capacité | Peut être choisi dans plusieurs candidatures ; le panier limite chaque sélection à trois sujets dans le prototype. |
| Candidature | Numéro, état, dates, historique | Associe un candidat à un ou plusieurs sujets ; comporte les validations des différentes étapes. |
| Document | Type, nom, fichier, état de contrôle, résultat OCR | Rattaché à une candidature ; peut être à déposer, reçu, à corriger ou vérifié. |
| Avis encadrant | Sujet, décision, motif, date | Un avis motivé est associé à un sujet choisi et à une candidature. |
| Décision laboratoire | Sujet, capacité d’accueil, motif/date éventuels | Évaluée sujet par sujet. |
| Étape CEDoc | Date, heure, lieu, statut, résultat de délibération | Associée à la candidature ; la convocation réelle doit être connectée à un service officiel. |
| Acteur et rôle | Identifiant, rôle, périmètre de responsabilité | Le rôle détermine les actions accessibles dans le modèle cible. |

### Traduction dans le prototype

Les types TypeScript `CandidateProfile`, `Topic`, `Application`, `CandidateDocument`, `AuditHistoryEntry` et `UserRole` représentent une partie de ces concepts. Les comptes d’essai et l’état du prototype sont enregistrés dans le navigateur ; les fichiers utilisent IndexedDB. Le code de démonstration ne fournit pas une base centralisée, des droits serveur, une authentification institutionnelle ni une piste d’audit inviolable. Le diagramme applicatif décrit ce qui existe, tandis que le modèle conceptuel représente les données métier attendues.

## Conclusion

La difficulté étudiée ne porte pas uniquement sur la présence d’un formulaire en ligne. Elle concerne l’enchaînement complet des tâches, la compréhension des exigences, la circulation des pièces et la visibilité des décisions. Le prototype apporte une réponse de conception en laissant consulter les sujets avant le compte, en guidant le choix et le dépôt, en séparant les espaces d’acteurs et en offrant l’OCR comme aide de lecture.

La démonstration confirme la faisabilité d’un parcours plus lisible à tester ; elle ne démontre pas encore une baisse des délais, l’authenticité des documents ou la conformité d’un déploiement réel. Le rapport présente les captures d’écran du parcours et les diagrammes UML. Des essais avec des utilisateurs restent nécessaires pour mesurer l’effet des choix d’interface sur les délais, les erreurs et l’autonomie des candidats.

## Références de travail

- Documents de processus et captures de la plateforme GCD contenus dans le ZIP de ressources de l’atelier O&M Dev Logiciel fourni par le groupe.
- Prototype USMBA Doctorat du dépôt de projet, version locale de démonstration examinée pour ce rapport.
- Commentaire de l’enseignant sur les corrections attendues du rapport, communiqué le 4 décembre 2026.
