# Use Case

## Use Case — Gestion des matchs et résultats
*Réalisé par Nicolas Van Mello*

<img width="688" height="372" alt="usecase drawio" src="https://github.com/user-attachments/assets/8582f6ba-1ff0-4474-bc76-c57eea427e22" />

### Justification

Ce diagramme couvre la gestion des matchs et des résultats. Le **Comité** peut encoder les scores, consulter les classements et exporter en Excel, tandis que l'**Organisateur** est le seul à pouvoir modifier un score déjà validé et générer la phase finale. Les vérifications internes (comme les règles de sets) ne sont pas affichées pour garder le schéma simple et lisible.


## Diagramme de séquence : recherche d'un joueur

<img width="761" height="786" alt="Diagramme sans nom drawio" src="https://github.com/user-attachments/assets/17b1ee1e-c986-4f62-a1bd-3773b49ff428" />

# Diagramme de classe 


![Diagramme de classe drawio](https://github.com/user-attachments/assets/14efac6e-0711-4236-b56c-fdcf8d960267)

### Justification du diagramme de classes

Ce diagramme de classes représente la structure métier de notre application de gestion de tournoi de tennis de table pour le club *TTC Les Raquettes du Bois*. On a volontairement gardé l'interface graphique (`gui.py`), le point d'entrée (`main.py`) et les exceptions en dehors du diagramme afin de bien séparer la logique métier de l'affichage et de garder un modèle lisible.

Voici nos principaux choix de conception par rapport au cahier des charges et à notre code :

* **Structuration du tournoi en `Tableau` et `Inscription` :** dans nos premières versions, `Tournoi` gérait directement les poules et la phase finale, et `Joueur` n'avait qu'un seul champ texte pour le tableau demandé. Comme le tournoi comporte quatre catégories (*Jeunes*, *Débutants*, *Intermédiaires*, *Confirmés*) avec leurs conditions d'âge/classement et leurs propres poules/phases finales, on a introduit la classe `Tableau`. La classe d'association `Inscription` relie un `Joueur` (maximum 2 tableaux) à un `Tableau` pour suivre la date de réception, le paiement et un éventuel abandon propre à ce tableau.
* **Gestion des matchs, des sets et des abandons :** `Match` valide les sets (11 points avec 2 points d'écart, 3 sets gagnants) et gère les forfaits ponctuels. Pour l'abandon en cours de poule, on a placé `declarer_abandon()` dans `Poule` plutôt que dans `Match`, car il faut regarder l'ensemble des matchs du joueur dans la poule pour savoir s'il a joué au moins la moitié de ses rencontres (sinon ses résultats sont annulés, sinon ses matchs restants passent en forfait). On a aussi gardé `effectuer_tirage_au_sort()` sur `Poule` pour couvrir le dernier cas de départage en cas d'égalité parfaite.
* **Phase finale (`PhaseFinale` et `MatchTableau`) :** on a gardé ces deux classes distinctes car `PhaseFinale` gère l'arbre complet et la progression des tours, tandis que `MatchTableau` représente chaque case de l'arbre (qui peut être un `BYE`, en attente de joueurs ou contenir un vrai `Match` dès que les deux qualifiés sont connus).
* **Sécurité, tables et exports :** `GestionAuth` et `Utilisateur` gèrent la connexion et les droits (`organisateur` ou `comite`) pour bloquer les actions réservées. `GestionTables` gère l'attribution et la libération des tables physiques, et `GestionExcel` centralise l'import/export Excel ainsi que la génération des feuilles de match.



# Schema relationnel BD
**Ange**
![Schema relationne](Schema_relationnel_BD3.svg)

# Diagramme d'utilisation 
**Sophie Mara**
![Mon texte alternatif](diagramme1.svg)

***

***

### Diagramme Use Case — Mateo

<img width="460" height="350" alt="Capture d&#39;écran 2026-12-10 034558" src="https://github.com/user-attachments/assets/1ea5bc53-2ce2-45cc-8c9e-5400fe0a5b1b" />



**Justification des choix de conception (Diagramme Use Case) :**
- **Deux acteurs identiques sur l'ensemble des cas d'utilisation** : conformément au cahier des charges, l'**Organisateur** et le **Comité** partagent les responsabilités d'accueil le jour J (vérification des inscriptions, encaissement et lancement des matchs sur les tables). Aucune restriction de rôle n'a donc été ajoutée sur ces trois actions, contrairement à la génération des poules.
- **Découpage en trois cas d'utilisation distincts** : séparer la consultation du statut/montant (`EF-04.1`), la validation du paiement (`D-03`) et l'attribution de table (`EF-04.2`) reflète directement le déroulement réel à la table de marque le jour J.

---

### Fiche de Use Case détaillée — Mateo : Attribuer une table à un match (EF-04.2 / CA-04.1)

| Rubrique | Description |
| :--- | :--- |
| **Titre** | Attribuer une table à un match (Auteur : Mateo) |
| **Acteurs** | Organisateur, Comité |
| **Objectif** | Placer un match sur une table libre tout en bloquant l'accès si au moins un joueur n'a pas réglé son inscription (`Non payé`). |
| **Préconditions** | L'utilisateur est authentifié (`organisateur` ou `comite`), les joueurs sont chargés et les poules sont générées. |
| **Déclencheur** | L'utilisateur saisit un numéro de table dans l'onglet *3. Matchs & Scores* et clique sur **Table**. |
| **Scénario nominal** | 1. L'utilisateur entre un numéro de table valide et clique sur **Table**.<br>2. L'interface appelle `GestionTables.attribuer_match(numero, match)`.<br>3. Le système vérifie que la table existe, est libre et que le match n'est pas terminé.<br>4. Le système vérifie que `joueur1` et `joueur2` ont le statut `'Payé'`.<br>5. La table est associée au match et une confirmation s'affiche. |
| **Scénario alternatif (CA-04.1)** | **À l'étape 4**, si l'un des deux joueurs est `'Non payé'` :<br>4a. `GestionTables` lève une exception `PaiementRequisError` avec le nom du joueur et le montant dû (`8 € / tableau`, règle RM-17).<br>4b. L'attribution est annulée (la table reste libre) et une fenêtre d'alerte bloque l'action.<br>4c. L'utilisateur encaisse le joueur dans l'onglet *1. Joueurs* (`valider_paiement()`), puis relance le scénario nominal. |
| **Scénarios d'exception** | - Numéro de table non numérique, inexistant, déjà occupé ou match déjà terminé : `ValueError` levée et message d'erreur affiché. |
| **Postconditions** | En cas de succès, la table passe à l'état occupé pour ce match. En cas d'échec, l'état des tables reste inchangé. |

---







### Diagramme de séquence — Mateo (Scénario CA-04.1 : blocage puis régularisation)

```mermaid
sequenceDiagram
    actor Utilisateur as Organisateur / Comité
    participant GUI as InterfaceTournoi (gui.py)
    participant GT as GestionTables
    participant Match as Match
    participant J as Joueur (Non payé)

    Utilisateur->>GUI: Saisit table 3 et clique sur "Table"
    GUI->>GT: attribuer_match(3, match)
    GT->>GT: Vérifie table libre & match non terminé
    GT->>Match: Récupère joueur1 et joueur2
    GT->>J: Lit statut_financier et montant_inscription (RM-17)
    J-->>GT: "Non payé", 8 €
    GT-->>GUI: raise PaiementRequisError("Attribution bloquée...")
    GUI-->>Utilisateur: Alerte : joueur 'Non payé' (8 € à régler)

    Note over Utilisateur,J: Régularisation à l'accueil (EF-04.1)
    Utilisateur->>GUI: Saisit licence et clique sur "Valider paiement"
    GUI->>J: valider_paiement()
    J-->>GUI: statut_financier = "Payé"
    GUI-->>Utilisateur: Confirmation paiement validé

    Note over Utilisateur,GT: Nouvelle tentative d'attribution
    Utilisateur->>GUI: Clique à nouveau sur "Table" (table 3)
    GUI->>GT: attribuer_match(3, match)
    GT->>J: Vérifie statut_financier
    J-->>GT: "Payé"
    GT-->>GUI: Table 3 attribuée au match
    GUI-->>Utilisateur: Confirmation : Match placé sur la table 3
```

**Justification des choix de conception (Diagramme de séquence) :**
- **Centralisation du contrôle métier dans `GestionTables.attribuer_match`** : plutôt que de vérifier le statut financier dans l'interface graphique (`gui.py`), la règle **CA-04.1** est placée directement dans la couche métier (`libs/gestion_tables.py`). Cela garantit qu'aucune table ne peut être attribuée à un joueur `'Non payé'`, même en dehors de l'interface graphique (par exemple lors des tests unitaires).
- **Utilisation d'une exception dédiée (`PaiementRequisError`)** : lever une exception métier distincte de `ValueError` permet à `gui.py` de différencier une simple erreur de saisie (numéro de table invalide) d'un blocage financier nécessitant une alerte spécifique à l'accueil.
- **Encapsulation des données financières dans `Joueur`** : le statut (`__statut_financier`) est protégé en écriture et ne peut passer à `'Payé'` que via `valider_paiement()`, tandis que `montant_inscription` calcule dynamiquement le tarif (`8 € × nombre de tableaux`, **RM-17**) sans risque d'incohérence.

