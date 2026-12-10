# Nicolas:

### Fonction `lire_joueurs`


**Signature :** def lire_joueurs(chemin_fichier: str) -> dict

**Pointeur vers la fonction:** https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/main/libs/gestion_donnees.py#L8-L39

**Tableau dews valeurs entrée/sortie**
| Cas | Entrée (`chemin_fichier`) | Contenu du fichier | Résultat attendu |
| :--- | :--- | :--- | :--- |
| Fichier normal | `"data/joueurs.xlsx"` | Fichier Excel valide avec 5 joueurs et une ligne de titres | Renvoie un dictionnaire avec les 5 objets `Joueur` (clé = numéro de licence) |
| Fichier vide | `"data/vide.xlsx"` | Fichier Excel avec juste la première ligne de titres | Renvoie un dictionnaire vide `{}` |
| Fichier inexistant | `"data/existe_pas.xlsx"` | Le fichier n'est pas dans le dossier | Lève une erreur `FileNotFoundError` |
| Date mal écrite | `"data/mauvaise_date.xlsx"` | Une date de naissance n'est pas au format `AAAA-MM-JJ` | Lève une erreur `ValueError` |

**Préconditions (PRE) :**
- `chemin_fichier` est une chaine de caractères (str) qui donne le chemin vers un fichier Excel (.xlsx).
- Le fichier existe et contient une première ligne d'en-tête suivie des joueurs avec les 7 colonnes dans cet ordre : nom, prénom, numéro de licence, club, classement, date de naissance (format AAAA-MM-JJ) et tableau demandé.

**Postconditions (POST) :**
- La fonction renvoie un dictionnaire avec les numéros de licence comme clés et les objets `Joueur` correspondants comme valeurs.
- Le fichier Excel n'est pas modifié.
- Si le fichier n'existe pas, une erreur `FileNotFoundError` est levée.


### Méthode `recup_joueur_nom_prenom`

**Signature :** `GestionnaireJoueurs.recup_joueur_nom_prenom(self, nom: str, prenom: str) -> Joueur`

**Pointeur vers la fonction**: https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/main/libs/gestion_donnees.py#L73-L76

**Tableau des valeurs d'entrée / sortie :**

| Cas | Entrées (`nom`, `prenom`) | État de `self.joueurs` | Résultat attendu |
| :--- | :--- | :--- | :--- |
| Joueur trouvé (casse exacte) | `"Dupont"`, `"Jean"` | Contient un joueur Jean Dupont | Renvoie l'objet `Joueur` correspondant |
| Joueur trouvé (casse différente) | `"DUPONT"`, `"jean"` | Contient un joueur Jean Dupont | Renvoie l'objet `Joueur` correspondant |
| Joueur inexistant | `"Martin"`, `"Paul"` | Ne contient aucun Paul Martin | Lève une erreur `JoueurIntrouvable` |
| Dictionnaire vide | `"Dupont"`, `"Jean"` | `self.joueurs` est vide `{}` | Lève une erreur `JoueurIntrouvable` |

**Préconditions (PRE) :**
- `self.joueurs` est déjà initialisé avec un dictionnaire d'objets `Joueur`.
- `nom` et `prenom` sont deux chaines de caractères (`str`) non vides.

**Postconditions (POST) :**
- Si un joueur possède le même nom et le même prénom (sans tenir compte des majuscules/minuscules), la méthode renvoie cet objet `Joueur`.
- Si plusieurs joueurs ont exactement le même nom et prénom, le premier trouvé dans le dictionnaire est renvoyé.
- Si aucun joueur ne correspond, l'exception `JoueurIntrouvable` est levée.
- Le dictionnaire `self.joueurs` n'est pas modifié.

### Méthode `recup_joueurs_par_club`

**Signature :** `GestionnaireJoueurs.recup_joueurs_par_club(self, club: str) -> list[Joueur]`

**Pointeur vers la fonction:** https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/main/libs/gestion_donnees.py#L82-L89

**Tableau des valeurs d'entrée / sortie :**

| Cas | Entrée (`club`) | État de `self.joueurs` | Résultat attendu |
| :--- | :--- | :--- | :--- |
| Plusieurs joueurs trouvés | `"TTC La Louvière"` | Contient 3 joueurs de ce club et 2 d'un autre club | Renvoie une liste contenant les 3 objets `Joueur` du club |
| Aucun joueur trouvé | `"Club Inconnu"` | Contient des joueurs mais aucun de ce club | Renvoie une liste vide `[]` |
| Dictionnaire vide | `"TTC La Louvière"` | `self.joueurs` est vide `{}` | Renvoie une liste vide `[]` |
| Casse différente | `"ttc la louvière"` | Contient des joueurs enregistrés sous `"TTC La Louvière"` | Renvoie une liste vide `[]` (comparaison exacte avec `==`) |

**Préconditions (PRE) :**
- `self.joueurs` est déjà initialisé avec un dictionnaire d'objets `Joueur`.
- `club` est une chaine de caractères (`str`) non vide qui indique le nom exact du club recherché.

**Postconditions (POST) :**
- La méthode renvoie une liste (`list`) avec tous les objets `Joueur` de `self.joueurs` dont l'attribut `club` est égal à `club`.
- Si aucun joueur ne correspond, la méthode renvoie une liste vide `[]` sans faire d'erreur.
- Le dictionnaire `self.joueurs` n'est pas modifié.



# Ange


## Méthode `verify_str()`

**Signature :** `AllErrors.verify_str(value: Any, field_name: str) -> str`

### Tableau des valeurs d'entrée / sortie

| Cas | Entrées (`value`, `field_name`) | Résultat attendu |
| :--- | :--- | :--- |
| Chaîne valide avec espaces | `"prenom"`, `"nom"` | Renvoie `"prenom"` |
| Nombre valide | `12345`, `"licence"` | Renvoie `"12345"` |
| Valeur nulle | `None`, `"nom"` | Lève une erreur `InputTypeError` |
| Chaîne vide ou espaces seuls | `"   "`, `"club"` | Lève une erreur `InputTypeError` |

### PRE
* Le libellé du champ est une chaîne de caractères non vide.

### POST
* Retourne la donnée convertie en chaîne de caractères et débarrassée des espaces inutiles en début et en fin.
* Lève une exception `InputTypeError` si la donnée vaut `None` ou est vide après nettoyage.

---

## Méthode `verify_if_file_exists()`

**Signature :** `AllErrors.verify_if_file_exists(destination_file: str) -> None`

### Tableau des valeurs d'entrée / sortie

| Cas | Entrée (`destination_file`) | État | Résultat attendu |
| :--- | :--- | :--- | :--- |
| Fichier existant | `"data/joueurs.xlsx"` | Le fichier est présent dans le dossier | Termine normalement (renvoie `None`) |
| Fichier inexistant | `"data/inconnu.xlsx"` | Le fichier est absent du dossier | Lève une erreur `DatasheetError` |

### PRE
* Le chemin cible fourni est une chaîne de caractères non vide.

### POST
* Ne retourne aucune valeur et ne modifie pas le fichier sur le disque si celui-ci existe.
* Lève une exception `DatasheetError` si aucun fichier n'existe à l'emplacement indiqué.


# Documentation : Fonction `generate_groups`

## Signature

```python
generate_groups(input_file: str, output_file_path: str, group_length: int = 3) -> None
```

## Tableau des valeurs d'entrée / sortie

| Cas | Entrées (`input_file`, `output_file_path`, `group_length`) | Contenu du fichier d'entrée | Résultat attendu |
| :--- | :--- | :--- | :--- |
| **Fichier valide** | `"data/joueurs.xlsx"`, `"out/poules.xlsx"`, `3` | Fichier Excel valide avec les n joueurs et une ligne d'en-tête | Crée `"out/poules.xlsx"` avec n colonnes (Poule 1, Poule 2, Poule n) répartissant les n joueurs aléatoirement (n1, n2 et nm) |
| **Fichier avec cellules invalides** | `"data/mixte.xlsx"`, `"out/poules.xlsx"`, `4` | Fichier contenant 4 joueurs valides et 2 cellules vides/invalides | Ignore les cellules invalides (affiche un avertissement) et crée `"out/poules.xlsx"` avec une seule colonne (Poule 1) de 4 joueurs |
| **Fichier vide ou sans joueur valide** | `"data/vide.xlsx"`, `"out/poules.xlsx"`, `3` | Fichier Excel vide ou ne contenant aucune donnée valide | Affiche un message d'erreur et interrompt le programme (`SystemExit` avec code 1) |
| **Fichier inexistant** | `"data/inconnu.xlsx"`, `"out/poules.xlsx"`, `3` | Le fichier d'entrée n'existe pas dans le répertoire | Affiche un message d'erreur et interrompt le programme (`SystemExit` avec code 1) |

## PRE

* Le chemin d'entrée désigne un fichier au format Excel (`.xlsx`) lisible.
* Le chemin de sortie est un chemin de destination valide et accessible en écriture.
* La taille d'une poule est un entier strictement positif (minimum 1).

## POST
* Ne retourne aucune valeur (`None`).
* Crée ou écrase un fichier Excel à l'emplacement de sortie contenant une feuille « Groups » où les classements des joueurs valides sont répartis aléatoirement par colonnes (« Poule 1 », « Poule n », etc.).
* Affiche un message de confirmation dans la console.
* Interrompt l'exécution du programme avec un message d'erreur si le fichier d'entrée est introuvable, vide ou corrompu.


# Mateo :

### Fonction determiner_vainqueurs_poules

**Signature :** def determiner_vainqueurs_poules(liste_matchs: list[Match]) -> None

**Pointeur vers la fonction:** https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/main/libs/gestion_classements.py#L1-L51


| Cas testés | Entrée (liste_matchs) | Valeur de retour | Effet de bord / Exception |
| :--- | :--- | :--- | :--- |
| **Cas normal**  | `[Match("Jean", "Sophie", "Poule 1", 3, 1), Match("Pierre", "Sophie", "Poule 1", 3, 0), Match("Jean", "Pierre", "Poule 1", 3, 2)]` | None | Affiche dans la console :<br>`Poule 1 :`<br>`Jean a 2 victoire(s)`<br>`Sophie a 0 victoire(s)`<br>`Pierre a 1 victoire(s)`<br>`Le premier est : Jean` |
| **Cas liste vide** | [] | None | N'affiche rien dans la console. |
| **Cas scores manquants**  | `[Match("Jean", "Sophie", "Poule 1", None, None)]` | *Aucune* | Lève une TypeError lors de la comparaison None > None. |


**PRE :**

    - liste_matchs doit être une liste contenant des dictionnaires. Un dictionnaire par match
    - chaque match (dictionnaire) dans liste_matchs doit avoir les propriétés :

        - poule (str)
	    - joueur1 (str)
	    - joueur2 (str)
	    - score1 (int)
	    - score2 (int)

    - Les propriétés de type str doivent être des chaines non vides.
    - Les scores doivent être >= 0.

**POST :**

    - Aucune valeur de retour car pas de return dans la fonction
    - Effet de bord : Imprime dans la console le nom du vainqueur

### Fonction Joueur.__init__

**Signature :** def __init__(self, nom: str, prenom: str, numero_de_licence: str, club: str, classement: str, date_naissance: str, tableau_demande: str, score: int = 0, statut_financier: str = "Non payé") -> None

**Pointeur vers la fonction :** https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/Mateo/statut-financier/libs/joueur.py#L15

**Tableau des valeurs entrée/sortie**

| Cas | Entrée (tableau_demande, date_naissance, statut_financier) | État initial | Résultat attendu |
| :--- | :--- | :--- | :--- |
| Joueur valide payé | "Debutants", "2000-05-15", "Payé" | Aucun (création) | Crée l'objet Joueur avec statut_financier == "Payé" |
| Statut absent ou vide | "Debutants", "2000-05-15", None ou "" | Aucun (création) | Crée l'objet Joueur avec statut_financier == "Non payé" par défaut |
| Casse ou accent différent | "Debutants", "2000-05-15", "  non paye " | Aucun (création) | Normalise et stocke statut_financier == "Non payé" |
| Statut financier invalide | "Debutants", "2000-05-15", "En attente" | Aucun (création) | Lève une erreur ValueError |
| Âge insuffisant ou trop âgé pour Jeunes | "Jeunes", "2000-01-01", "Payé" | Aucun (création) | Lève une erreur ValueError |

**Préconditions (PRE) :**
- nom, prenom, numero_de_licence, club, classement et tableau_demande sont des chaînes de caractères (str) non vides.
- date_naissance est une chaîne de caractères au format ISO AAAA-MM-JJ correspondant à un joueur âgé d'au moins 7 ans (et de moins de 15 ans si tableau_demande contient "jeune").
- statut_financier est soit None/chaîne vide, soit une chaîne équivalente (insensible à la casse et aux accents) à "Payé" ou "Non payé".

**Postconditions (POST) :**
- Un nouvel objet Joueur est initialisé en mémoire avec ses attributs privés renseignés.
- self.statut_financier vaut strictement "Payé" ou "Non payé" (avec "Non payé" par défaut si non renseigné).
- Si le statut financier est invalide ou si les règles d'âge ne sont pas respectées, une erreur ValueError est levée et l'objet n'est pas créé.

---


### Fonction Joueur.montant_inscription

**Signature :** def montant_inscription(self) -> int (propriété @property)

**Pointeur vers la fonction :** https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/Mateo/statut-financier/libs/joueur.py#L95

**Tableau des valeurs entrée/sortie**

| Cas | Entrée (self) | État (self.tableau_demande) | Résultat attendu |
| :--- | :--- | :--- | :--- |
| Un seul tableau | Instance Joueur | "Debutants" | Renvoie 8 (8 € selon RM-17) |
| Deux tableaux séparés par virgule | Instance Joueur | "Debutants, Doubles" | Renvoie 16 (2 × 8 € selon RM-17) |
| Virgule avec espaces vides | Instance Joueur | "Simple, , Mixte" | Ignore l'élément vide et renvoie 16 |
| Aucun tableau renseigné | Instance Joueur | "" ou None | Renvoie 0 |

**Préconditions (PRE) :**
- self est une instance valide de Joueur.
- La constante TARIF_PAR_TABLEAU est définie à 8 (règle métier RM-17).
- self.tableau_demande est soit vide/None, soit une chaîne de caractères contenant les noms de tableaux séparés par des virgules.

**Postconditions (POST) :**
- Renvoie un entier (int) positif ou nul égal à nombre_de_tableaux_valides * 8.
- L'état interne de l'objet Joueur n'est pas modifié.

---


### Fonction GestionTables.attribuer_match

**Signature :** def attribuer_match(self, numero: int, match: Match) -> None

**Pointeur vers la fonction :** https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/Mateo/statut-financier/libs/gestion_tables.py#L15

**Tableau des valeurs entrée/sortie**

| Cas | Entrée (numero, match) | État initial (self.__tables, joueurs) | Résultat attendu |
| :--- | :--- | :--- | :--- |
| Attribution valide | 3, match (non terminé) | Table 3 libre ; joueur1 et joueur2 en "Payé" | Associe match à la table 3 (table_est_libre(3) devient False) |
| Joueur non payé (CA-04.1) | 3, match (non terminé) | Table 3 libre ; au moins un joueur en "Non payé" | Lève PaiementRequisError et laisse la table 3 libre |
| Table inexistante | 99, match | Table 99 absente de self.__tables | Lève ValueError et ne modifie aucune table |
| Table déjà occupée | 1, match2 | Table 1 déjà occupée par match1 | Lève ValueError et conserve match1 sur la table 1 |
| Match déjà terminé | 2, match_fini | Table 2 libre ; match_fini.est_termine == True | Lève ValueError et laisse la table 2 libre |

**Préconditions (PRE) :**
- numero est un entier (int) correspondant à un numéro de table enregistré dans self.__tables.
- match est une instance valide de Match non encore terminée (match.est_termine == False).
- La table numero est libre (self.table_est_libre(numero) == True).
- Les deux joueurs du match (match.joueur1 et match.joueur2) ont réglé leur inscription (statut_financier == "Payé").

**Postconditions (POST) :**
- Si toutes les préconditions sont respectées, self.__tables[numero] référence désormais match et table_est_libre(numero) renvoie False.
- Si l'un des deux joueurs a le statut "Non payé", une exception PaiementRequisError est levée avec le montant dû et la table reste libre.
- Si la table n'existe pas, est déjà occupée ou si le match est terminé, une exception ValueError est levée et l'état des tables reste inchangé.



# SOPHIE : 

# Fonction creer_matchs

**Signature :**
```python
def creer_matchs(fichier_excel):
```

**Pointeur vers la fonction :** [gestion_matchs.py – lignes 16 à 54](https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/main/libs/gestion_matchs.py#L16-L54)

### Tableau des valeurs d'entrée / sortie

| Cas | Entrée (`fichier_excel`) | Contenu du fichier | Résultat attendu |
|---|---|---|---|
| Fichier normal | `data/generated_groups.xlsx` | Une poule contenant 3 joueurs | Renvoie une liste contenant 3 matchs |
| Deux joueurs | Fichier Excel valide | Une poule contenant 2 joueurs | Renvoie une liste contenant 1 match |
| Un seul joueur | Fichier Excel valide | Une poule contenant 1 joueur | Renvoie une liste vide |
| Colonne vide | Fichier Excel valide | Une colonne sans valeur | Aucun match créé pour cette colonne |
| Fichier inexistant | `data/inconnu.xlsx` | Le fichier n'existe pas | Lève une exception `FileNotFoundError` |
| Fichier invalide | Fichier Excel non valide | Le fichier ne peut pas être lu | Une erreur de lecture ou de format est propagée |

### Préconditions (PRE)

- `fichier_excel` est une chaîne de caractères (`str`) qui indique le chemin vers un fichier Excel.
- Le fichier existe et est accessible en lecture.
- Chaque colonne représente une poule : la première valeur non vide correspond au nom de la poule, les suivantes correspondent aux joueurs.

### Postconditions (POST)

- La fonction renvoie une liste contenant les matchs créés.
- Chaque match associe deux joueurs appartenant à la même poule.
- Chaque combinaison de deux joueurs est créée une seule fois.
- Les scores des matchs sont initialisés à `None`.
- Les colonnes contenant moins de trois valeurs non vides au total, nom de la poule compris, ne génèrent aucun match.
- Le fichier Excel d'origine n'est pas modifié.

---

# Fonction saisir_scores

**Signature :**
```python
def saisir_scores(matchs):
```

**Pointeur vers la fonction :** [gestion_matchs.py – lignes 57 à 79](https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/main/libs/gestion_matchs.py#L57-L79)

### Tableau des valeurs d'entrée / sortie

| Cas | Entrée (`matchs`) | Saisie de l'utilisateur | Résultat attendu |
|---|---|---|---|
| Scores normaux | Une liste contenant un match | `11` et `8` | Les deux scores sont enregistrés |
| Score égal à zéro | Une liste contenant un match | `0` et `8` | Les scores sont acceptés |
| Score négatif | Une liste contenant un match | `-2` et `8` | Affiche un message d'erreur et redemande les scores |
| Saisie incorrecte | Une liste contenant un match | `abc` et `8` | Affiche un message d'erreur et redemande les scores |
| Plusieurs matchs | Une liste contenant plusieurs matchs | Des scores valides pour chaque match | Les scores de chaque match sont enregistrés |
| Liste vide | `[]` | Aucune saisie | La fonction termine sans demander de score |

### Préconditions (PRE)

- `matchs` est un itérable contenant des objets de type `Match`.
- Chaque objet possède les attributs `joueur1`, `joueur2`, `poule`, `score1` et `score2`.

### Postconditions (POST)

- Chaque match traité possède deux scores entiers positifs ou nuls.
- Les attributs `score1` et `score2` des objets `Match` sont mis à jour.
- Les scores ne sont enregistrés qu'après une saisie valide des deux valeurs.
- La fonction ne renvoie aucune valeur (`None`).
- Les noms des joueurs et le nom des poules ne sont pas modifiés.

---

# Fonction enregistrer_excel

**Signature :**
```python
def enregistrer_excel(matchs, fichier_sortie):
```

**Pointeur vers la fonction :** [gestion_matchs.py – lignes 82 à 122](https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/main/libs/gestion_matchs.py#L82-L122)

### Tableau des valeurs d'entrée / sortie

| Cas | Entrée (`matchs`, `fichier_sortie`) | Contenu / état | Résultat attendu |
|---|---|---|---|
| Enregistrement normal | Liste de matchs et `resultats_tournoi.xlsx` | Matchs avec scores renseignés | Crée le fichier Excel avec les matchs et les scores |
| Liste vide | `[]` et un chemin valide | Aucun match à enregistrer | Crée un fichier Excel avec les en-têtes uniquement |
| Scores non renseignés | Liste contenant un match avec des scores à `None` | Scores absents | Les cellules des scores restent vides |
| Fichier existant | Chemin vers un fichier déjà existant | Destination accessible en écriture | Le fichier existant est remplacé |
| Dossier inexistant | Chemin vers un dossier absent | Destination inaccessible | Une erreur liée au chemin est propagée |
| Accès refusé | Chemin vers un fichier non accessible en écriture | Droits insuffisants | Lève une exception `PermissionError` |

### Préconditions (PRE)

- `matchs` est un itérable contenant des objets de type `Match`.
- Chaque objet possède les attributs `poule`, `joueur1`, `joueur2`, `score1` et `score2`.
- `fichier_sortie` indique un chemin de destination accepté par `openpyxl`.
- Le dossier de destination existe et est accessible en écriture.

### Postconditions (POST)

- Un nouveau classeur Excel est créé.
- La feuille active porte le nom « Matchs et scores ».
- Les colonnes sont créées dans l'ordre suivant : Poule, Joueur 1, Score 1, Score 2 et Joueur 2.
- Une ligne est ajoutée pour chaque match.
- Les scores non renseignés (`None`) apparaissent comme des cellules vides.
- La largeur des colonnes est ajustée automatiquement.
- Le fichier est enregistré à l'emplacement indiqué.
- Le classeur est fermé après un enregistrement réussi.
- Les objets `Match` ne sont pas modifiés.
- La fonction ne renvoie aucune valeur (`None`)..