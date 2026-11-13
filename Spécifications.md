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
