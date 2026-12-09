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