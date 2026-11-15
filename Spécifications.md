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

### Fonction `determiner_vainqueurs_poules`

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


