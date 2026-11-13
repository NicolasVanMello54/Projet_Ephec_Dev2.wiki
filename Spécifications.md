# Nicolas:

### Fonction `lire_joueurs`


**Signature :** def lire_joueurs(chemin_fichier: str) -> dict

**Pointeur vers la fonction:** https://github.com/NicolasVanMello54/Projet_Ephec_Dev2/blob/main/libs/gestion_donnees.py#L8-L39

**Tableau dews valeurs entrée/sortie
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
