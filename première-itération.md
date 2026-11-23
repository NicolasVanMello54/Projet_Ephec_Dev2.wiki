# Première itération — Démo S9-S10

**Projet :** Gestion de tournoi de tennis de table (*TTC Les raquettes du Bois*)  
**Équipe :** Groupe 2TL2-7 (Ange, Sophie, Mateo, Nicolas)  
**Rencontre utilisateur-type :** Hassan  

---

## Objectif de cette version
Disposer d'une première version fonctionnelle en ligne de commande permettant de gérer toute une phase de poules : de la lecture des joueurs inscrits jusqu'au calcul du classement final, avec sauvegarde des données dans Excel.

---

## Ce qui est fonctionnel aujourd'hui

* **Import et vérification des joueurs (`F-02` / `F-03`) :** Lecture du fichier `data/joueurs.xlsx`, affichage de tous les inscrits et recherche rapide par nom ou numéro de licence. Le programme bloque automatiquement l'inscription si un joueur a moins de 7 ans ou s'il a 15 ans ou plus en catégorie *Jeunes*.
* **Création des poules (`F-05`) :** Répartition des joueurs valides en poules (3 joueurs par défaut) et export dans `libs/generated_groups.xlsx`.
* **Matchs et saisie des scores (`F-06`) :** Génération automatique des rencontres par poule, encodage des scores en console avec contrôle des erreurs de saisie, et sauvegarde dans `libs/resultats_tournoi.xlsx`.
* **Calcul du classement (`F-06`) :** Lecture des résultats Excel, calcul du nombre de victoires par joueur et affichage du premier de chaque poule. Si plusieurs joueurs sont à égalité en tête, le programme le signale clairement.

---

## Commandes pour la démo

```bash
# 1. Voir ou rechercher les joueurs
python main.py -a
python main.py -n Dupont

# 2. Générer les poules
python -m libs.gestion_groupes data/joueurs.xlsx -o libs/generated_groups.xlsx

# 3. Créer les matchs, encoder les scores et voir le classement
python main.py -m

# 4. Réafficher uniquement le classement déjà sauvegardé
python main.py -c