# Gestion de stock (Python · POO)

Application de bureau pour **gérer le stock d'une petite boutique** : produits, entrées et sorties de marchandises, valeur du stock, gains et pertes. Elle est écrite en **Python orienté objet**, avec une interface graphique **Tkinter** et une base de données **SQLite**.

## Fonctionnalités

- **Ajouter un produit** avec sa quantité, son prix d'achat et son prix de vente unitaires.
- **Entrée de stock** : réapprovisionnement, qui augmente la valeur d'achat.
- **Sortie de stock** (vente) : refusée si la quantité disponible est insuffisante. Chaque vente est enregistrée dans un historique (table `ventes`).
- **Calcul automatique** de la valeur totale d'achat et de la valeur totale de vente.
- **Gain ou perte réels** : la marge de chaque vente, (prix de vente − prix d'achat) × quantité vendue. Le stock encore en rayon n'est pas compté comme une perte.
- **Suppression** d'un produit, avec confirmation.
- **Sauvegarde automatique** dans SQLite (`stock.db`) et **export CSV** (`stock_data.csv`) après chaque opération.
- Messages d'erreur clairs en cas de saisie invalide (quantité non numérique, prix manquant…).

## Organisation du code

Le projet sépare le modèle, la logique et l'interface, sur le principe **MVC** :

| Classe | Rôle |
|---|---|
| `Product` | **Modèle** : un produit, ses quantités, ses valeurs et le calcul gain/perte (`add_stock`, `remove_stock`, `calculate_gain_loss`). |
| `StockController` | **Contrôleur** : valide les saisies, applique les opérations, enregistre dans SQLite et exporte en CSV. |
| `MainView` | **Vue** : fenêtre Tkinter (formulaire, boutons, liste des produits), qui ne contient aucune règle métier. |

```
Gstock POO/
├── Gstock.py      version principale : Product + StockController + MainView (styles ttk, historique des ventes)
├── main.py        variante : interface avec import / export CSV par boîte de dialogue
└── database.py    classe Database (accès SQLite) utilisée par main.py
```

## Lancer l'application

Il faut Python 3.8 ou plus récent. Tkinter et SQLite sont inclus avec Python, il n'y a rien à installer.

```bash
cd "Gstock POO"
python3 Gstock.py      # version principale
# ou
python3 main.py        # variante avec import / export CSV
```

La base `stock.db` est créée automatiquement au premier lancement.

## Exemple

1. Ajouter « Chaise » : quantité 10, achat 50 000, vente 75 000. La valeur d'achat est de 500 000.
2. Sortie de 4 chaises : il en reste 6 et la vente est enregistrée. La valeur de vente est de 300 000, pour un **gain de 100 000** (4 × 25 000).
3. Entrée de 2 chaises : le stock passe à 8 et la valeur d'achat à 600 000. Le gain reste de 100 000.
4. Vente d'un produit en dessous de son prix d'achat : l'écart apparaît en **perte**.

## Ce que j'ai appris

- Concevoir des **classes** avec des responsabilités séparées (modèle, contrôleur, vue).
- Utiliser une base **SQLite** : création de tables, requêtes paramétrées, mises à jour.
- Construire une **interface graphique** avec Tkinter et ttk.
- **Valider les saisies** et gérer les erreurs côté utilisateur.

## Pistes d'amélioration

- Regrouper les deux versions en une seule application.
- Afficher le stock dans un tableau (`ttk.Treeview`) avec recherche et tri.
- Ajouter des tests unitaires sur `Product` et `StockController`.

## Auteur

**Alhassane Kaba** · [Profil GitHub](https://github.com/HassanMohamedAmine)
