## Diagramme de séquence : recherche d'un joueur

<img width="761" height="786" alt="Diagramme sans nom drawio" src="https://github.com/user-attachments/assets/17b1ee1e-c986-4f62-a1bd-3773b49ff428" />


# Diagramme de sequence (modèle 2 sequence) -> ne pas en tenir compte 
**Ange**
![Sequence](diagramme.svg)

# Diagramme d'utilisation 
**Sophie Mara**
![Mon texte alternatif](diagramme1.svg)

***

# Diagramme de classes (Mateo) (à refaire, classes incohérentes)

```mermaid
classDiagram
    direction TB
    
    class Joueur {
        - nom : String
        - prenom : String
        - numero_de_licence : int
        - club : String
        - classement : String
        - date_naissance : date
        - tableau_demande : String
        - score : int
        + age() int
        + changer_classement(classement)
        + changer_club(club)
        + ajouter_score(points)
    }

    class GestionnaireJoueurs {
        - chemin_fichier : String
        - joueurs : Dict
        + recup_joueur_licence(licence) Joueur
        + recup_joueur_nom_prenom(nom, prenom) Joueur
        + recup_tous_les_joueurs() List~Joueur~
        + recup_joueurs_par_club(club) List~Joueur~
        + recup_joueurs_par_tableau(tableau) List~Joueur~
    }

    class Poule {
        - id_poule : String
        - joueurs : List~Joueur~
        - matchs : List~Match~
        + generer_matchs()
        + obtenir_classement_interne() List~Joueur~
    }

    class Match {
        - joueur1 : Joueur
        - joueur2 : Joueur
        - score_sets_j1 : int
        - score_sets_j2 : int
        + enregistrer_score(sets_j1, sets_j2)
        + obtenir_vainqueur() Joueur
    }

    GestionnaireJoueurs "1" --* "80..120" Joueur : charge et recherche
    Poule "1" --> "3..4" Joueur : regroupe
    Poule "1" --* "3..6" Match : orchestre
    Match --> "2" Joueur : oppose
```

**Justification de mes choix pour le diagramme de classe :**
Pour chacune des classes, les attributs ont, par sécurité, été mis en privé (symbole -). Cela permet de protéger les données pour éviter des modifications par erreur. À l'inverse, les méthodes ont été mises en public (symbole +) pour rester accessibles par les autres fichiers du projet. Les types des attributs et des méthodes sont en grande majorité déjà définis dans le code existant de l'application, auquel il faut se référer.
Le lien entre GestionnaireJoueurs et Joueur possède un losange noir : c'est une Composition. Cela signifie que les objets Joueur appartiennent exclusivement à la classe GestionnaireJoueurs. Si la classe GestionnaireJoueurs disparaît, les joueurs disparaissent aussi, car ils ne peuvent pas exister sans leur gestionnaire. Même chose pour la liaison entre Poule et Match : les matchs ne peuvent exister que s'ils sont au sein d'une même poule.
Les autres liaisons du schéma sont des Associations simples (flèches directionnelles). Par exemple, pour le lien entre Poule et Joueur, si une poule est supprimée, les joueurs correspondants continuent d'exister.

***