# Cahier des charges


# Informations sur le document

- Cahier des charges - Système de gestion de tournoi de tennis de table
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
| Critère d'acceptation | CA-xx.y (xx = numéro de la fonctionnalité) | CA-03.1 |

# 1. Contexte

## 1.1. Présentation du client / de l'entreprise

- Marc Delvaux, président du club TTC Les raquettes du Bois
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

**Inclus:** Intégration direct du fichier Excel tenu par l'organisateur pour charger l'ensemble des joueurs sans double saisie, génération automatique des poules et possibilités d'ajustement par l'organisateur, génération automatique du tableau à élimination directe, Impression des feuilles de match pour les tables et génération du rapport récapitulatif des résultats pour la fédération en fin de tournoi. 

**Exclus:** (Validé avec M. Delvaux le 18\10 )

- le paiement d'inscription des joueurs se fera uniquement à l'accueil, par carte ou espece
- L'inscription en ligne par les joueurs(Portail web)
- La dépendance à une connexion Internet
- La gestion de la vie du club (cotisations annuelles, entraînements, buvette)
- Application mobile ou espace de consultation pour les joueurs
## 2.4. Règles métier



- **RM-01 - Taille des poules :** Une poule doit contenir 3 ou 4 joueurs. Si le nombre total d'inscrits ne tombe pas juste pour faire des poules de 4, on fait un mélange de poules de 3 et de 4.
- **RM-02 - Création des poules :** Les joueurs sont triés selon leur classement puis placés en serpentin dans les poules (A, B, C... puis C, B, A) pour équilibrer les niveaux.
- **RM-03 - Joueurs du même club :** Lors de la création automatique des poules, on évite autant que possible de mettre deux joueurs du même club dans la même poule.
- **RM-04 - Modification manuelle :** L'organisateur peut toujours modifier les poules à la main après la répartition automatique (par exemple pour séparer deux joueurs d'un même club ou rééquilibrer une poule).
- **RM-05 - Informations obligatoires :** Pour inscrire un joueur, il faut obligatoirement son nom, son prénom, sa date de naissance, son club, son numéro de licence et son classement fédéral.
- **RM-06 - Départage en cas d'égalité :** Si 2 joueurs sont à égalité de victoires en poule, on regarde qui a gagné le match entre eux. S'ils sont 3 ou plus à égalité, on calcule d'abord le rapport de sets (gagnés / perdus), puis le rapport de points (gagnés / perdus) uniquement sur les matchs entre eux, et enfin on fait un tirage au sort.
- **RM-07 - Passage en phase finale :** Seuls les 2 premiers de chaque poule sont qualifiés pour la suite du tournoi. Les autres sont éliminés.
- **RM-08 - Taille du tableau final :** Le tableau à élimination directe fait 8, 16 ou 32 places selon le nombre de joueurs qualifiés.
- **RM-09 - Joueurs exemptés du 1er tour :** Si le tableau final n'est pas complet (par exemple 12 joueurs pour un tableau de 16), les meilleurs premiers de poule passent directement au deuxième tour sans jouer.
- **RM-10 - Séparation des joueurs d'une même poule :** Le 1er et le 2e d'une même poule sont placés dans des moitiés opposées du tableau final pour ne pas pouvoir se rejouer avant la finale.
- **RM-11 - Les 4 tableaux :** Le tournoi propose 4 catégories : Jeunes (moins de 15 ans), Débutants (NC à E0), Intermédiaires (D6 à D0) et Confirmés (C6 et plus).
- **RM-12 - Ordre des classements :** Le classement officiel va du plus faible au plus fort : NC, E6, E4, E2, E0, D6, D4, D2, D0, puis C6 et au-dessus.
- **RM-13 - Score d'un match :** Un match se joue en 3 sets gagnants. Un set se gagne à 11 points avec au moins 2 points d'écart.
- **RM-14 - Limite d'inscription :** Un joueur peut s'inscrire dans 2 tableaux maximum lors du tournoi.
- **RM-15 - Âge minimum :** Un joueur doit avoir au moins 7 ans pour participer au tournoi.
- **RM-16 - Abandon en cours de poule :** Si un joueur abandonne en ayant joué moins de la moitié de ses matchs de poule, tous ses résultats sont annulés. S'il a joué la moitié ou plus de ses matchs, on garde ses résultats précédents et ses matchs restants sont comptés perdus par forfait (3-0, 11-0 à chaque set).
- **RM-17 - Paiement et absence le matin :** Chaque joueur doit payer 8 € par tableau à l'accueil en arrivant. S'il est absent ou n'a pas payé avant le début du tournoi, il est retiré de la liste avant de lancer les poules.
- **RM-18 - Inscription des jeunes :** Un jeune de moins de 15 ans peut s'inscrire dans le tableau Jeunes et dans le tableau adulte qui correspond à son classement (maximum 2 tableaux au total). Un joueur de 15 ans ou plus ne peut pas s'inscrire en Jeunes.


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

## 3.1. Exigences fonctionnelles

### Vue d'ensemble

Ce tableau reprend la liste de toutes les fonctionnalités, avec les intervenants concernés par chacune d'elle

### Minimum Viable Product

| ID | Fonctionnalité | Acteur(s) | Priorité |
| :--- | :--- | :--- | :--- |
| **F-01** | Authentification et sécurité | Président, Membres du comité (Bénévoles) | Indispensable |
| **F-02** | Gérer les inscriptions du tournoi | Tous | Indispensable |
| **F-03** | Consulter les données du tournoi | Tous | Indispensable |
| **F-04** | Gérer l'accueil et les paiements le jour J | Tous | Indispensable |
| **F-05** | Consitituer les poules du matin | Organisateur | Souhaitable |
| **F-06** |  Saisie des scores et Gestion des matchs | Tous | Optionnelle |
| **F-07** |  Générer la phase finale de l'après-midi | Système | Insdispensable |
| **F-08** | Éditer les documents et exporter les résultats | Tous | Souhaitable |


Priorités : **indispensable**, **souhaitable**, **optionnelle** (si le temps le permet).

## 3.1. Exigences fonctionnelles

### F-01 — Authentification et Sécurité

**Acteur(s) :** Organisateur, Comité

**Priorité :** Indispensable

#### Description

L'accès à l'application est protégé pour sécuriser la saisie des données du tournoi. Chaque profil doit s'identifier pour accéder aux fonctionnalités qui lui sont réservées.

#### Données impliquées

La fonctionnalité F-01 :
- *consulte les Comptes Utilisateurs (D-01) :* validation des mots de passe et des rôles.

#### Exigences

- **EF-01.1** **L'accès au système requiert obligatoirement une authentification par mot de passe** pour chaque profil utilisateur (Organisateur, Comité).
- **EF-01.2** Le système doit attribuer des droits d'accès et des permissions stricts en fonction du rôle de l'utilisateur connecté.

#### Critères d'acceptation

- **CA-01.1 (Lien EF-01.1) :** Un utilisateur remplit son mot de passe. *Résultat attendu :* L'accès est validé et les menus s'ouvrent.
- **CA-01.2 (Lien EF-01.2) :** Un utilisateur possédant le rôle "Comité" tente d'accéder à une action exclusivement réservée à l'Organisateur (ex: modifier un score validé). *Résultat attendu :* Le système bloque l'action et affiche un refus de permission.



### F-02 — Gérer les inscriptions du tournoi

**Acteur(s) :** Organisateur, Administrateur

**Priorité :** Indispensable

#### Description

Saisie et enregistrement des joueurs éligibles reçus par e-mail dans la limite des restrictions d'âge, de classement et de capacité des tableaux (maximum 2 par joueur).

#### Données impliquées

La fonctionnalité F-02 :
- *crée / met à jour la fiche Joueur (D-02) :* nom, prénom, licence, date de naissance, club, classement en points ;
- *crée l'Inscription (D-03) :* association du joueur aux Tableaux de compétition (D-04).

#### Exigences

- **EF-02.1** L'organisateur prend en compte uniquement les e-mails d'inscription ayant été envoyés au plus tôt deux mois avant la date de début du tournoi.
- **EF-02.2** L'organisateur n'encode aucune donnée liée au sexe du joueur car le tournoi est 100% mixte.
- **EF-02.3** L'organisateur n'encode aucune information concernant le matériel des joueurs car les joueurs viennent avec leur propre matériel et en sont responsables.
- **EF-02.4** L'organisateur saisit manuellement les informations des joueurs reçues par e-mail (nom, prénom, numéro de licence, date de naissance, club et classement fédéral).
- **EF-02.5** Le système enregistre les informations des joueurs (nom, prénom, numéro de licence, club d'appartenance, classement fédéral en points et tableaux choisis).
- **EF-02.6** Le système contrôle l'âge du joueur. L'âge minimum pour participer au tournoi est de 07 ans. Le tableau "Jeune" est réservé aux jeunes de moins de 15 ans.
- **EF-02.7** Le système bloque toute inscription d'un majeur dans le tableau des mineurs.
- **EF-02.8** Un joueur mineur peut s'inscrire dans les tableaux "Jeunes" et "Adulte".
- **EF-02.9** Le système doit proposer uniquement les tableaux pour lesquels le joueur est éligible en fonction de son âge ou de son classement.
- **EF-02.10** Le système limite le nombre d'engagements à un maximum de 02 tableaux par joueur.

#### Critères d'acceptation

- **CA-02.1 (Lien EF-02.1) :** L'organisateur vérifie un e-mail reçu 2 mois et 1 jour avant le tournoi. *Résultat attendu :* L'inscription est rejetée car hors délai.
- **CA-02.2 (Lien EF-02.6) :** Saisie d'une date de naissance donnant un âge de 6 ans. *Résultat attendu :* Le système bloque l'enregistrement (âge minimal de 7 ans non atteint).
- **CA-02.3 (Lien EF-02.10) :** Saisie d'un 3e tableau pour un même joueur. *Résultat attendu :* Un message d'erreur bloque la validation au-delà de 2 tableaux.



### F-03 — Consultation des Données du Tournoi

**Acteur(s) :** Organisateur, Comité

**Priorité :** Indispensable

#### Description

Permet de rechercher rapidement un joueur inscrit et de consulter les listes globales de participants triées par tableaux.

#### Données impliquées

La fonctionnalité F-03 :
- *consulte les fiches Joueurs (D-02)* et les *Inscriptions (D-03)*.

#### Exigences

- **EF-03.1** L'organisateur et le Comité doivent pouvoir rechercher un joueur par son nom ou son numéro de licence et vérifier son statut.
- **EF-03.2** L'organisateur et le Comité doivent pouvoir consulter la liste des joueurs inscrits, répartis par catégorie de tableau.

#### Critères d'acceptation

- **CA-03.1 (Lien EF-03.1) :** Saisie du numéro de licence "1234567" dans la barre de recherche. *Résultat attendu :* La fiche de Paul Martin s'affiche avec son statut financier et ses tableaux engagés.



### F-04 — Gérer l'accueil et les paiements le jour J

**Acteur(s) :** Organisateur, Comité

**Priorité :** Indispensable

#### Description

Suivi des paiements financiers à l'arrivée des joueurs. Le système empêche le lancement des matchs pour toute personne en défaut de paiement.

#### Données impliquées

La fonctionnalité F-04 :
- *consulte / met à jour le statut financier de l'Inscription (D-03) :* passage du statut à "Payé".

#### Exigences

- **EF-04.1** L'interface affiche le statut financier de chaque joueur : "Payé" ou "Non payé".
- **EF-04.2** Le système bloque l'accès aux tables pour tout joueur marqué **"Non-payé"** : aucun match ne peut lui être attribué tant que sa situation financière n'est pas régularisée.

#### Critères d'acceptation

- **CA-04.1 (Lien EF-04.2) :** L'organisateur tente d'assigner une table à un match incluant un joueur "Non-payé". *Résultat attendu :* L'attribution est bloquée avec une alerte invitant à régulariser le paiement.



### F-05 — Constituer les poules du matin

**Acteur(s) :** Organisateur

**Priorité :** Indispensable

#### Description

Répartition automatique des inscrits validés en poules selon la méthode du serpentin par rapport aux points de classement, tout en évitant la confrontation précoce de coéquipiers d'un même club.

#### Données impliquées

La fonctionnalité F-05 :
- *consulte les Inscriptions (D-03)* validées d'un tableau ;
- *crée les Poules (D-05) ;*
- *crée les Matchs de poule (D-06)* correspondants.

#### Exigences

- **EF-05.1** À la clôture des inscriptions, le système répartit automatiquement les joueurs validés en poules de 03 ou 04 joueurs pour les matchs du matin.
- **EF-05.2** L'organisateur seul doit pouvoir déplacer manuellement des joueurs d'une poule à une autre après la génération automatique.
- **EF-05.3** La répartition s'effectue selon la méthode officielle du Serpentin, en classant les joueurs du plus fort au plus faible selon leur classement fédéral en points.
- **EF-05.4** Le système évite que deux joueurs d'un même club se retrouvent dans la même poule.
- **EF-05.5** Le système doit calculer en temps réel le classement interne de la poule (du 1er au 4e) en appliquant les règles de départage en cas d'égalité : 1) Confrontation directe, 2) Différence de sets, 3) Différence de points, 4) Proposition d'un tirage au sort.

#### Critères d'acceptation

- **CA-05.1 (Lien EF-05.4) :** Deux joueurs du club "TTC Exemple" doivent être affectés à la même poule par le serpentin théorique. *Résultat attendu :* Le système décale automatiquement le second joueur dans la poule suivante pour éviter le doublon de club.



### F-06 — Saisie des scores et Gestion des matchs

**Acteur(s) :** Organisateur, Comité

**Priorité :** Indispensable

#### Description

Affectation des matchs aux tables physiques, saisie des résultats set par set, calcul automatique des égalités complexes et traitement des forfaits ou abandons.

#### Données impliquées

La fonctionnalité F-06 :
- *consulte / met à jour les Matchs (D-06) :* scores par set, vainqueur ;
- *met à jour le Classement de Poule (D-05)*.

#### Exigences

- **EF-06.1** L'organisateur et le Comité assignent un match disponible à un numéro de table de jeu.
- **EF-06.2** L'organisateur et le Comité encodent les scores de chaque match set par set. Le système doit valider que le set se joue en 11 points avec 2 points d'écart, et qu'un match s'arrête dès qu'un joueur atteint 3 sets gagnants.
- **EF-06.3** En cas d'égalité de victoires au sein d'une poule, le système calcule automatiquement le classement sans erreur selon la logique suivante :
  1. **Égalité entre 02 joueurs** : Application du résultat de leur confrontation directe.
  2. **Égalité entre 03 joueurs ou plus** : Calcul du rapport sets gagnés / sets perdus uniquement sur les matchs ayant opposé les joueurs à égalité.
  3. **Égalité persistante** : Calcul du rapport des points gagnés sur les points perdus sur ces mêmes matchs.
  4. **Égalité absolue persistante** : Activation d'une option de tirage au sort manuel.
- **EF-06.4** L'organisateur seul est autorisé à modifier ou corriger le score d'un match enregistré comme "Terminé" en cas d'erreur de saisie.
- **EF-06.5** Un joueur absent temps réglementaire (ex: cinq minutes après le deuxième appel) est déclaré forfait : match perdu 3-0, 11-0 à chaque set.
- **EF-06.6** Le système gère les abandons en cours de journée selon la règle suivante : si le joueur a joué moins de la moitié de ses matchs de poule, tous ses résultats sont annulés et supprimés des calculs ; s'il a joué la moitié ou plus, ses matchs restants sont marqués perdus par forfait (3-0).

#### Critères d'acceptation

- **CA-06.1 (Lien EF-06.2) :** Saisie d'un score de set à `11-10`. *Résultat attendu :* Le système refuse le score car l'écart de 2 points n'est pas respecté.
- **CA-06.2 (Lien EF-06.4) :** Un utilisateur "Comité" tente d'éditer un match déjà validé en état "Terminé". *Résultat attendu :* Les champs de saisie sont verrouillés. Seul le profil "Organisateur" y a accès.


### F-07 — Générer la phase finale de l'après-midi

**Système (Automatique)**

**Priorité :** Indispensable

#### Description

Génération automatique du tableau à élimination directe (arbre de tournoi) à la fin des poules, avec placement prioritaire et qualification d'office (bye) pour les meilleurs premiers si l'arbre n'est pas plein.

#### Données impliquées

La fonctionnalité F-07 :
- *consulte les Classements de Poules (D-05) ;*
- *crée l'Arbre Phase Finale (D-08) et ses Matchs (D-06)* à élimination directe.

#### Exigences

- **EF-07.1** Dès la clôture de toutes les poules d'une catégorie, le système doit générer automatiquement l'arbre à élimination directe à la taille réglementaire (8, 16 ou 32 places).
- **EF-07.2** Si l'arbre final n'est pas complet, le système doit automatiquement qualifier pour le 2ème tour (sans jouer) les meilleurs premiers de poule.
- **EF-07.3** Le système doit faire progresser automatiquement les vainqueurs des matchs au tour suivant (1/16, 1/8, 1/4, 1/2, Finale) jusqu'à la désignation du vainqueur final du tableau.

#### Critères d'acceptation

- **CA-07.1 (Lien EF-07.2) :** Génération d'un tableau à 16 places avec seulement 12 qualifiés issus des poules. *Résultat attendu :* Les 4 meilleurs premiers de poule sont placés directement au second tour (mention "BYE" pour leur premier match).


### F-08 — Éditer les documents et exporter les résultats

**Acteur(s) :** Organisateur, Comité

**Priorité :** Indispensable

#### Description

Impression instantanée de la liasse des feuilles de match physiques pour les tables de jeu, et exportation finale des résultats dans un fichier normé pour transmission à la fédération.

#### Données impliquées

La fonctionnalité F-08 :
- *consulte les Matchs (D-06), Joueurs (D-02) et Tableaux (D-04)* pour compiler les documents d'impression et générer le fichier d'export.

#### Exigences

- **EF-08.1** Les acteurs peuvent imprimer en un clic l'ensemble des feuilles de match prêtes pour le dépôt sur les tables de jeu.
- **EF-08.2** Le système permet de générer automatiquement un fichier récapitulatif propre et conforme aux exigences fédérales contenant les numéros de licence des deux joueurs et le score exact de chaque match, afin de supprimer la recopie manuelle de fin de tournoi.

#### Critères d'acceptation

- **CA-08.1 (Lien EF-08.2) :** Les acteurs cliquent sur "Exporter les résultats fédéraux". *Résultat attendu :* Le système télécharge instantanément un fichier structuré contenant toutes les paires de licences et leurs scores correspondants sans erreur.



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

 * L-01. Un outil fonctionnel de gestion du tournoi de tennis de table permettant d'encoder les scores et de calculer les classements des poules conformément à l'article 5 du règlement.
* L-02 Des feuilles de match imprimables contenant les informations nécessaires pour le tournoi
* L-03 Export des résultats comprenant les informations demandées par la fédération. Le format d’exportation (Excel ou CSV) sera choisi après une démonstration au client.
* L-04 Un guide d'utilisation destiné aux bénévoles, expliquant les principales opérations à effectuer pendant le tournoi.

## 6.2. Échéances

| Semaine | Période | Échéance |
|---|---|---|
| S1 | Du 19 au 23 octobre 2026 | Finalisation des besoins et des règles du tournoi |
| S2 | Du 24 au 30 octobre 2026 | Conception de l'outil et gestion des joueurs, poules et matchs |
| S3 | Du 31 octobre au 4 novembre 2026 | Calcul des scores et classements, création des feuilles de match |
| S4 | Du 5 au 8 novembre 2026 | Export des résultats et tests hors connexion |
| S5 | Du 9 au 14 novembre 2026 | Corrections, rédaction du guide et validation avec le client |

## 6.3. Retours vers le client

Le client sera consulté pendant le développement afin de vérifier que l’application répond à ses besoins. Une démonstration des formats Excel et CSV sera organisée pour lui permettre de choisir le format le plus adapté. Ses remarques seront prises en compte avant la validation finale.

# 7. Validation du projet

Sur quelles bases le client acceptera-t-il la livraison ?

- Qui effectue la validation (recette), et à quel(s) moment(s) (MVP, versions intermédiaires, version finale) ?
- Sur quelle base : (ex : les critères d'acceptation de la section 3, ou une version plus complète définie dans un autre document annexe, ou ...) 
- Comment les anomalies sont-elles signalées et suivies ? Elles doivent citer l'identifiant de l'exigence concernée (ex : EF-01.3).

# 8. Maintenance *(optionnel)*

Le groupe corrige les anomalies signalées jusqu’à la fin du tournoi. Les demandes d’évolution sont notées dans
GitHub, en vue d’une éventuelle reprise du projet.

# 9. Questions ouvertes

Les points qui ne sont pas encore tranchés et qui doivent être clarifiés avec le client. Pour chaque question : à qui la poser, et quelles parties du document seront impactées par la réponse.

Mieux vaut une question ouverte clairement identifiée qu'une supposition présentée comme une exigence.

# 10. Glossaire

Les termes métier et les abréviations utilisés dans le document, avec leur définition.

# Annexes

Maquettes détaillées, exemples de données, schémas, comptes rendus ou transcripts des échanges avec le client, ...
# Diagramme de sequence

![Mon diagramme de sequence](diagramme.jpg)

# Diagramme de sequence (modèle 2 sequence) -> ne pas en tenir compte
![Mon diagramme de sequence](diagramme.jpg)
