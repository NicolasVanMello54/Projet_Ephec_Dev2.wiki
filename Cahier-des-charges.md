# Cahier des charges


# Informations sur le document

- Cahier des chagres - Système de gestion de tournoi de tennis de table
- Ange, Sophie, Mateo, Nicolas
- Historique : v0.1 brouillon
- Date de validation par le client
- ...

## Conventions d'identification

| Élément | Format | Exemple |
| --- | --- | --- |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (xx = numéro de la fonctionnalité) | EF-03.2 |
| Exigence non fonctionnelle | ENF-xx | ENF-04 |

# 1. Contexte

## 1.1. Présentation du client / de l'entreprise

- Marc Delvaux, président du club TTC Les raquette du Bois
- Club de tennis de table qui encadre des entrainement et organise des tournois

## 1.2. Présentation du projet

- Actuellement, l'organisation et le déroulement des tournois reposent sur un tableur Excel. Ce qui pose de multiples problèmes :
- Risque élevé d'erreur
- manque de visibilité quant à l'attribution des tables
- organisation des poules chronophages.

#### Partie prenantes.

| Partie prenante | Rôle |
| --- | --- | 
| TTC Les raquettes du Bois, représenté par son président | Client. Valide le cahier des charges et prononce la réception. |
| Le comité (bénévoles / président) | Utilisateurs clés. Encodent les scores et gèrent les tables. |
| Groupe 2TL2-7 (Etudiants) | Prestataire. Réalise l'application |

#### Grandes lignes du projet. 
Une application web déployée sur réseau local (LAN), permettant aux organisateurs de configurer et gérer les poules
ainsi que le tableau final du tournoi. L'outil permet la saisie synchronisée des résultats depuis plusieurs postes
en direct afin de déterminer automatiquement le vainqueur de la compétition.

## 1.3. Objectifs du projet

#### 1. Calcul automatique et sans erreur
Remplacer le fichier Excel pour que l'application gère toute seule le classement des poules et calcule les égalités sans se tromper.

#### 2. Synchronisation des trois postes
Permettre aux trois organisateurs de travailler en même temps sur trois ordinateurs respectifs sans écraser les données des autres.

#### 3. Fiabilité avec beaucoup de joueurs
Garantir un système stable, capable de gérer une centaine de joueurs de manière fluide sans perte de données.

**Plus-value de la réalisation** : Gagner du temps le jour du tournoi, éviter les erreurs de calcul et réduire le stress des organisateurs.

**Risques en cas de non-réalisation** : Garder l'ancien fichier Excel, continuer à faire des erreurs dans les classements, et faire attendre les joueurs.

# 2. Description générale

## 2.1. Vue d'ensemble du produit et de son environnement

- L'application est utilisé depuis les pc de l'organisation, qui sont au nombre de trois
- le club ne possède aucun système informatique existant à integrer. La liste des membres est tenue dans un fichier
Excel.


## 2.2. Profils utilisateurs (acteurs)

| Acteur | Description |
| --- | --- | 
| Organisateur | A tous les droits. il encode les inscriptions, lance la génération des poules , modifie manuellement la composition des poules si besoin, et gère les cas exceptionnels|
| Encodeur | A des droits limités et une interface simplifiée au maximum. ce porfil ne peut que consulter les tableaux des matchs et encoder les scores au fur et à mesure de la journée. il ne peut pas modifier la structure du tournoi |

## 2.3. Périmètre

Ce qui est inclus, et ce qui est explicitement exclu. Cet élément est important à préciser afin d'éviter les dérives de périmètre et les débordements de budget !

Les exclusions doivent avoir été validées avec le client.

## 2.4. Règles métier


- **RM-01 — Taille des poules :** Une poule doit contenir 3 ou 4 joueurs. Le système doit créer un mélange de poules de 3 et de 4 si le nombre total d'inscrits ne permet pas de faire uniquement des poules de 4.
- **RM-02 — Création des poules :** Le système trie d'abord les joueurs selon leur classement. Il les place ensuite un par un dans les poules (poule A, B, C...) puis repart dans l'autre sens (C, B, A) pour équilibrer les niveaux.
- **RM-03 — Joueurs du même club :** Lors de la création automatique des poules, le système essaie de ne pas mettre deux joueurs du même club dans la même poule.
- **RM-04 — Modification manuelle :** L'organisateur garde toujours le droit de modifier les poules à la main après la répartition automatique, par exemple pour séparer des joueurs d'un même club.
- **RM-05 — Informations obligatoires :** Pour s'inscrire, un joueur doit obligatoirement fournir son nom, le numéro de licence, sa date de naissance, son club et son classement fédéral.
- **RM-06 — Départage en cas d'égalité :** S'il y a égalité de points dans une poule, on regarde d'abord qui a gagné le match entre les joueurs concernés. S'ils sont plus de deux à égalité, le système calcule la différence de sets, puis la différence de points, et propose un tirage au sort en dernier recours.
- **RM-07 — Passage en phase finale :** Seuls les joueurs qui terminent 1er et 2ème de leur poule sont qualifiés pour la suite du tournoi. Les autres sont éliminés.
- **RM-08 — Taille du tableau final :** Le tableau à élimination directe doit comporter 8, 16 ou 32 places selon le nombre de qualifiés.
- **RM-09 — Joueurs dispensés du 1er tour :** Si le tableau final n'est pas complètement rempli (par exemple 12 joueurs pour un tableau de 16), les meilleurs premiers de poules passent directement au deuxième tour sans jouer.
- **RM-11 — Les 4 tableaux :** Le tournoi propose 4 catégories : Jeunes (moins de 15 ans), Débutants (NC à E0), Intermédiaires (D6 à D0), et Confirmés (C6 et plus).
- **RM-12 — Ordre des classements :** Le système doit utiliser l'ordre officiel des classements belges, du plus faible au plus fort : NC, E6, E4, E2, E0, D6, D4, D2, D0, puis C6 et supérieurs.
- **RM-13 — Score d'un match :** Un match se joue en 3 sets gagnants. Pour gagner un set, il faut arriver à 11 points avec au moins 2 points d'écart. Le système ne doit pas accepter d'enregistrer un score qui ne respecte pas cette règle.
- **RM-14 — Limite d'inscription :** Un joueur ne peut pas s'inscrire dans plus de deux tableaux différents lors du tournoi.
- **RM-15 — Âge minimum :** Un joueur doit avoir au moins 7 ans pour pouvoir s'inscrire au tournoi.


## 2.5. Données


**D-01 Joueur**  
* **Contenu :** Nom, prénom, date de naissance, club d'appartenance, classement fédéral (en points et lettre), numéro de licence (identifiant unique officiel), tableau(x) choisi(s) (1 ou 2 maximum, voir RM-14), statut de paiement (Payé / Non payé, voir EF-02.1), statut de présence/tournoi (Inscrit, Présent, Forfait).  
* **Volume :** Environ 80 à 120 joueurs par édition du tournoi.  
* **Origine :** Saisie manuelle par l'organisateur à partir des e-mails et appels téléphoniques reçus.  
* **Conservation et confidentialité :** Conservé pendant la durée du tournoi et jusqu'à l'export des résultats officiels pour la fédération (EF-06.2). Données accessibles uniquement aux membres du comité à la table de marque.

 | Opération | Acteur | Fonctionnalité |
 | :--- | :--- | :--- |
 | **Inscrire** | Organisateur | F-01 |
 | **Modifier les informations** (correction de nom, changement de tableau) | Organisateur | F-01 | | **Désinscrire** (annulation de l'inscription avant le tournoi) | Organisateur | F-01 |
 | **Valider le paiement et l'accueil** (passage au statut « Payé ») | Organisateur | F-02 |
 | **Consulter** (recherche d'un joueur, vérification du statut) | Organisateur, Encodeur | F-01, F-02, F-03, F-04 |
 | **Déclarer forfait / abandon** (en cours de tournoi, voir EF-05.3) | Organisateur | F-04 |
 
 
 **D-02 Tableau (Catégorie)**  
* **Contenu :** Nom de la catégorie (Jeunes, Débutants, Intermédiaires, Confirmés), conditions d'éligibilité (âge < 15 ans ou fourchette de classements NC à C6+), montant de l'inscription (8 €), liste des joueurs inscrits.  
* **Volume :** Exactement 4 tableaux pour le tournoi.  
* **Origine :** Configuration initiale du tournoi (règlement officiel).  
* **Conservation et confidentialité :** Permanent pour la configuration du tournoi. Données publiques.

| Opération | Acteur | Fonctionnalité |
| :--- | :--- | :--- |
| **Consulter les inscriptions par tableau** | Organisateur, Encodeur | F-01, F-02 |
| **Clôturer les inscriptions du tableau** | Organisateur | F-03 |

**D-03 Poule**  
* **Contenu :** Identifiant (ex. Poule A, Poule B...), tableau de rattachement (D-02), liste des 3 ou 4 joueurs assignés (D-01), classement interne calculé (1er, 2e, 3e, 4e avec victoires, sets gagnés/perdus, points marqués/concédés).  
* **Volume :** Environ 25 à 30 poules au total sur les 4 tableaux.  
* **Origine :** Génération automatique par l'algorithme du serpentin (RM-02), puis ajustements manuels par l'organisateur (RM-04).  
* **Conservation et confidentialité :** Conservé durant le tournoi. Consultable par le comité.

| Opération | Acteur | Fonctionnalité |
| :--- | :--- | :--- |
| **Générer automatiquement** (répartition en serpentin) | Organisateur | F-03 |
| **Ajuster manuellement** (déplacer un joueur pour éviter un même club) | Organisateur | F-03 |
| **Consulter l'état et le classement de la poule** | Organisateur, Encodeur | F-03, F-04 |
| **Valider / Clôturer la poule** (figer les 2 qualifiés pour l'après-midi) | Organisateur | F-04 |

**D-04 Match (Rencontre)**  
* **Contenu :** Identifiant du match, phase (Poule ou Élimination directe), joueur 1 (D-01), joueur 2 (D-01), scores set par set (ex. 11-9, 8-11...), vainqueur désigné (dès 3 sets gagnés, RM-13), statut du match (À jouer, En cours, Terminé, Forfait/Abandon).  
* **Volume :** Entre 150 et 200 matchs sur toute la journée.  
* **Origine :** Généré automatiquement lors de la création des poules et de l'arbre final ; scores saisis en direct à la table de marque.  
* **Conservation et confidentialité :** Conservé pendant le tournoi et archivé pour le rapport fédéral (F-05).

| Opération | Acteur | Fonctionnalité |
| :--- | :--- | :--- |
| **Programmer / Affecter à une table** | Organisateur, Encodeur | F-03, F-04 |
| **Encoder le score d'un match** (set par set) | Organisateur, Encodeur | F-04 |
| **Corriger un score erroné** | Organisateur | F-04 |
| **Déclarer une victoire par forfait** (3-0, voir EF-05.3) | Organisateur | F-04 |
| **Consulter le résultat d'un match** | Organisateur, Encodeur | F-03, F-04, F-05 |

**D-05 Tableau final (Arbre à élimination directe)**  
* **Contenu :** Catégorie associée (D-02), taille du tableau (8, 16 ou 32 places, RM-08), liste des qualifiés (1ers et 2es de poule), têtes de série et exemptés de premier tour (RM-09), liste ordonnée des tours (1/16, 1/8, 1/4, 1/2, Finale), vainqueur final.  
* **Volume :** 4 arbres (un par catégorie de tableau).  
* **Origine :** Généré automatiquement à la clôture des poules selon les règles de placement (RM-10 : 1er et 2e d'une même poule dans des moitiés opposées).  
* **Conservation et confidentialité :** Conservé jusqu'à la clôture du tournoi et la remise des prix.

| Opération | Acteur | Fonctionnalité |
| :--- | :--- | :--- |
| **Générer l'arbre final** (placement des qualifiés et exemptions) | Organisateur | F-04 |
| **Consulter la progression de l'arbre** | Organisateur, Encodeur | F-04, F-05 |
| **Désigner le vainqueur du tournoi** | Organisateur | F-04 |




# 3. Exigences

Une exigence est une condition **précise et vérifiable** que le système doit satisfaire. Elle répond soit à un besoin fonctionnel (ce que le système fait), soit à un autre impératif (la manière dont il fonctionne : performances, fiabilité, ...).


## 3.1. Exigences fonctionnelles

Une fonctionnalité est un service offert à un acteur. Elle est découpée en exigences, chacune précise et testable. Les fonctionnalités et exigences font référence aux règles métier et aux données par leurs identifiants.
## F-01: Gérer les inscriptions du tournoi
* EF-01.1 Le président saisit manuellement les informations des joueurs reçcues par E-mail sur son ecran
* EF-01.2 les système enregistre les informations des joueurs (nom, prénom, numéro de licence, club d'appartenance, classement fédéral en points et tableaux choisis)
* EF-01.3 Le système controle l'age du joueur. l'age minimum pour participer au tournoi est de 07 ans. Le tableau "Jeune" est réservé aux jeunes de moins de 15 ans.
* EF-01.4 Le système bloque toute inscription d'un majeur dans le tableau des mineurs
* EF-01.5 Un joueur mineur peut s'inscrire dans le tableaux des "Jeunes" et "Adulte" 
* EF-01.6 Le système limite le nombre d'engagements à un maximum de 02 tableaux par joueur
* EF-01.7 L'administrateur prend en compte uniquement les E-mail d'inscription ayant été envoyés au plus tôt deux moins avant la date de debut du tournoi
* EF-01.8 L'administrateur n'encode aucune donnée liée au sexe du joueur car le tournoi est 100% mixte
EF-01.9 L'administrateurn n'encode aucune information concernant le matériel des joueurs car les joueurs viennent avec leur propre matériel et sont responsables de leurs matériels

## F-02: Gérer l'accueil et les paiements le jour J
* EF-02.1 L'interface affiche le statut financier de chaque joueur: "Payé" ou "Non payé"
* EF-02.2 Le système bloque l'accès aux tables pour tout joueur marqué "Non-payé" : aucun match ne peut lui être attribué tant que sa situation financière n'est pas régularisée.

## F-03: Constituer les poules du matin
* EF-03.1 A la clôture des inscriptions, le système répartit automatiquement les joueurs validés en poules de 03 ou 04 jouer pour les matchs du matin
* EF-03.2 La répartition s'effectue selon la méthode officielle du Serpentin, en classant les joueurs du plus fort au plus faible selon leur classement fédéral en points<;
* EF-03.3 Le système évite que deux joueurs d'un même club se retrouvent dans la même poule

## F-04 : Générer la phase finale de l'après-midi
* EF-05.1 L'administrateur encode les scores de chaque match set par set. 
* EF-05.2 En cas d'égalité de victoires au sein d'une poule, le système calcule automatiquement le classement sans erreur selon la logique suivante: 
   1. Egalité entre 02 joueurs: Application du resultat de leur confrontation directe
   2. Engalité entre 03 joueurs ou plus: calcul du rapport set_gagnés/set_perdus uniquement sur les matchs ayant opposé les joueurs à égalité.
   3. Egalité persistante: calcul du rapport des points gagnés sur les points perdus sur ces mêmes matchs
   4. Egalité absolue persistante: Activation d'une option de tirage au sort manuel
* EF-05.3 Le système gère les abandons en cours de journée selon la règle: "Si le joueur a joué  moins de la moitié de ses matchs de poule, tous ses résultats sont annulés et supprimés des calculs ; s'il a joué la moitié ou plus, ses matchs restants sont marqués perdus par forfait (3-0)

## F-05: Editer les documents et exporter les résultats
* EF-06.1 L'administrateur peut imprimer en un clic l'ensemble des feuilles de match pr^tes pour le dépot sur les tables de jeu
* EF-06.2 Le système permet de générer automatiquement un fichier écapitulatif propre et conforme aux exigences fédérales contenant les numéros de licence des deux joueurs et le score exact de chaque match, afin de supprimer la recopie manuelle de fin de tournoi.
* test du push et pull ..
### Vue d'ensemble

Ce tableau reprend la liste de toutes les fonctionnalités, avec les intervenants concernés par chacune d'elle

| ID     | Fonctionnalité            | Acteur(s) | Priorité        |
| ------ | ------------------------- | --------- | --------------- |
| *F-01* | *Réserver un rendez-vous* | *Patient* | *Indispensable* |
| *F-02* | *...*                     | *...*     | *...*           |

Priorités : **indispensable**, **souhaitable**, **optionnelle** (si le temps le permet).


### Minimum Viable Product

Le Minimum Viable Product est la première itération du projet : elle doit contenir le minimum de fonctionnalités possibles permettant d'offrir une plus-value au client.  
Ce MVP doit permettre une première démo rapide au client et/ou aux utilisateurs afin de tester si le projet part dans la bonne direction.  Il s'agit en quelque sorte d'un prototype.  

Pour définir le MVP : Listez la ou les fonctionnalités (ID et descriptif court) qui vous paraissent les plus prioritaires en terme de "business value", tout en constituant un produit cohérent bien que minimal.  Justifiez ce choix.  

### F-01 — Nom de la fonctionnalité

**Acteur(s) :** *...* 

**Priorité :** *indispensable / souhaitable / optionnelle*

#### Description

*Exemple : le patient doit pouvoir réserver un rendez-vous, en indiquant le jour et l'heure sélectionnés et en indiquant la raison de ce rendez-vous parmi une liste (première consultation, suivi post-opératoire, consultation de contrôle : voir RM-05). Il doit également indiquer son nom et son adresse e-mail.*

#### Exigences

- *EF-01.1 Le système affiche au patient les créneaux disponibles.*
- *EF-01.2 Le système ne permet pas la réservation moins de deux heures avant le rendez-vous (RM-06).*
- *EF-01.3 Un patient ne peut avoir qu'un seul rendez-vous à venir (RM-07).*
- *EF-01.4 Le patient doit sélectionner un type de rendez-vous pour pouvoir valider la réservation.*
- *EF-01.5 Le patient doit indiquer son nom et son adresse e-mail.*
- *...*

#### Critères d'acceptation

Les critères d'acceptation décrivent comment on vérifiera que les exigences sont satisfaites. Ils serviront lors de la vérification du projet par le client (phase de recette). Chaque critère décrit une situation concrète et le résultat attendu.

**Au minimum un critère par exigence des fonctionnalités indispensables.** Pensez aux cas limites : que se passe-t-il exactement à la frontière d'une règle ?

- *EF-01.2 : L'utilisateur souhaite prendre rendez-vous en urgence, pour le jour même. Il est 10h00. Deux créneaux sont libres : un à 11h00 et un à 17h00. Seul le créneau de 17h00 est réservable par l'utilisateur.*
- *EF-01.3 : Un patient qui a déjà un rendez-vous à venir tente d'en réserver un second : la réservation est refusée, avec un message qui lui indique son rendez-vous existant.*
- *...*

#### Données impliquées

Indique les données du référentiel (section 2.5) utilisées par la fonctionnalité, et l'opération effectuée.

*Exemple : la fonctionnalité F-01 *
- *consulte l'agenda du médecin (D-03) : rendez-vous déjà encodés et indisponibilités ;*
- *crée un rendez-vous (D-02) ;*
- *crée ou met à jour la fiche patient (D-01) : nom et adresse e-mail.*

#### Maquettes

Éventuellement, maquettes des écrans d'encodage ou d'affichage. Elles illustrent le besoin ; elles n'imposent pas le design final, sauf accord explicite du client.

### F-02 — Nom de la fonctionnalité

**Acteur(s) :** **Priorité :**

#### Description

#### Exigences

#### Critères d'acceptation

#### Données impliquées

#### Maquettes

## 3.2. Exigences non fonctionnelles

Les exigences non fonctionnelles précisent la manière dont le système doit fonctionner, en termes de critères de qualité et de performances, indépendamment des fonctionnalités métier. Aspects couverts : sécurité, performance, disponibilité, maintenabilité, ergonomie, accessibilité, compatibilité...

Les exigences non fonctionnelles doivent être précises et vérifiables. Leur formulation doit être non ambiguë et mesurable.

*Exemples d'exigences non fonctionnelles claires :*

- *ENF-xx Le système doit avoir un SLA de 99 % (être disponible 99 % du temps).*
- *ENF-xx Toutes les fonctionnalités du MVP doivent être utilisables avec un lecteur d'écran (utilisateurs non-voyants).*
- *ENF-xx La page d'accueil doit être chargée en moins d'une seconde pour 99 % des requêtes.*
- *ENF-xx Le système doit tourner sur une machine disposant de 2 Go de mémoire vive.*

*Exemples d'exigences non fonctionnelles floues :*

- *ENF-xx Le système doit être rapide et fiable.*
- *ENF-xxLe système doit tourner sur les navigateurs modernes.*

Les exigences non fonctionnelles doivent également pouvoir être vérifiées. Pour chacune, indiquez comment.  Par exemple : 

| ID | Exigence | Vérification |
| --- | --- | --- |
| *ENF-03* | *Page d'accueil chargée en moins d'une seconde* | *Mesure du temps de chargement sur 100 requêtes, avec la connexion du client* |

# 4. Contraintes

Indiquez ici les éléments qui sont imposés dans le projet : des contraintes internes ou externes qui limitent ou imposent des choix techniques (ex : choix d'un langage de programmation, intégration à une base de données existante), ou qui auront un impact sur le déroulement du projet (ex : délai, contraintes de confidentialité, ...). Les contraintes peuvent également être réglementaires ou législatives (ex : RGPD, documentation aux normes ISO en vigueur, ...).

Attention : une technologie ne figure ici que si elle est **réellement imposée** par le client ou par l'environnement. Sinon, c'est un choix de conception, qui n'a pas sa place dans le cahier des charges.

# 5. Budget

Le développement est réalisé dans le cadre d'un projet étudiant. Aucun budget maximal n'a été fixé par le club. Les dépenses éventuelles devront être justifiées et approuvées par le comité. La priorité sera donnée au matériel existant afin de limiter les coûts et les abonnements.
Charge estimée : soit environ 160 heure de travail(4 étudiant x 40 heures)

# 6. Livrables et planning

## 6.1. Livrables

 .L-01. Un outil fonctionnel de gestion du tournoi de tennis de table permettant d'encoder les scores et de calculer les classements des poules conformément à l'article 5 du règlement.
.L-02 Des feuilles de match imprimables contenant les informations nécessaires pour le tournoi
.L-03 Export des résultats comprenant les informations demandées par la fédération. Le format d’exportation (Excel ou CSV) sera choisi après une démonstration au client.
.L-04 Un guide d'utilisation destiné aux bénévoles, expliquant les principales opérations à effectuer pendant le tournoi.
## 6.2. Échéances

Semaine                                	Echéance
S1 Du 19 au 23 octobre 2026	            Finalisation des besoins et des règles du tournoi.

S2 Du 24 au 30 octobre 2026	            Conception de l'outil et mise en place de la gestion des joueurs, des poules et des matchs.

S3 Du 31 octobre au 4 novembre 2026 	   Développement du calcul des scores et des classements, puis création des feuilles de match.

S4 Du 5 au 8 novembre 2026	               Mise en place de l’export des résultats et tests du fonctionnement hors connexion.

S5 Du 9 au 14 novembre 2026	            Correction des problèmes, rédaction du guide d’utilisation et validation avec le client.


## 6.3. Retours vers le client

Le client sera consulté pendant le développement afin de vérifier que l’application répond à ses besoins. Une démonstration des formats Excel et CSV sera organisée pour lui permettre de choisir le format le plus adapté. Ses remarques seront prises en compte avant la validation finale.

# 7. Validation du projet

Sur quelles bases le client acceptera-t-il la livraison ?

- Qui effectue la validation (recette), et à quel(s) moment(s) (MVP, versions intermédiaires, version finale) ?
- Sur quelle base : (ex : les critères d'acceptation de la section 3, ou une version plus complète définie dans un autre document annexe, ou ...) 
- Comment les anomalies sont-elles signalées et suivies ? Elles doivent citer l'identifiant de l'exigence concernée (ex : EF-01.3).

# 8. Maintenance *(optionnel)*

Qui corrige les anomalies après la livraison, et pendant combien de temps ? Comment le client demande-t-il des évolutions ? Comment cela est-il facturé? 

# 9. Questions ouvertes

Les points qui ne sont pas encore tranchés et qui doivent être clarifiés avec le client. Pour chaque question : à qui la poser, et quelles parties du document seront impactées par la réponse.

Mieux vaut une question ouverte clairement identifiée qu'une supposition présentée comme une exigence.

# 10. Glossaire

Les termes métier et les abréviations utilisés dans le document, avec leur définition.

# Annexes

Maquettes détaillées, exemples de données, schémas, comptes rendus ou transcripts des échanges avec le client, ...