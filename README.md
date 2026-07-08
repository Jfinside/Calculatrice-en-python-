Ce programme crée une **calculatrice graphique** en Python avec la bibliothèque **Tkinter**. Voici une explication détaillée.

---

# 1. Importation de Tkinter

```python
import tkinter as tk
```

* `tkinter` est la bibliothèque graphique intégrée à Python.
* `as tk` permet d'utiliser `tk` au lieu d'écrire `tkinter` à chaque fois.

Exemple :

```python
tk.Button(...)
```

au lieu de

```python
tkinter.Button(...)
```

---

# 2. Fonction `click()`

```python
def click(btn):
    entry.insert(tk.END, btn)
```

Cette fonction est appelée lorsqu'on clique sur un bouton.

* `btn` contient le texte du bouton ("1", "2", "+", etc.).
* `entry` est la zone de saisie.
* `insert()` ajoute le caractère à la fin.

Exemple :

Si la zone contient

```
12
```

et qu'on clique sur `3`, elle devient

```
123
```

---

# 3. Fonction `clear()`

```python
def clear():
    entry.delete(0, tk.END)
```

Elle efface tout le contenu de la zone de texte.

`delete(0, tk.END)` signifie :

* `0` → début du texte
* `tk.END` → fin du texte

Donc on supprime tout.

---

# 4. Fonction `calculate()`

```python
def calculate():
```

Cette fonction est appelée lorsqu'on clique sur `=`.

---

## a. Le bloc `try`

```python
try:
```

Le programme essaie d'effectuer le calcul.

---

## b. Récupérer l'expression

```python
result = eval(entry.get())
```

`entry.get()` récupère le texte écrit.

Exemple :

```
12+8*2
```

`eval()` demande à Python de calculer cette expression.

Donc :

```python
eval("12+8*2")
```

renvoie

```
28
```

---

## c. Effacer l'écran

```python
entry.delete(0, tk.END)
```

On enlève l'ancienne expression.

---

## d. Afficher le résultat

```python
entry.insert(tk.END, str(result))
```

On transforme le résultat en texte avec `str()` puis on l'affiche.

---

## e. Gestion des erreurs

```python
except:
```

Si l'utilisateur écrit une mauvaise expression, par exemple

```
5++
```

ou

```
8/
```

Python produit une erreur.

Le programme affiche alors

```python
Erreur
```

---

# 5. Création de la fenêtre

```python
root = tk.Tk()
```

Cette ligne crée la fenêtre principale.

---

# 6. Titre de la fenêtre

```python
root.title("Calculatrice")
```

Le titre affiché est

```
Calculatrice
```

---

# 7. Création de la zone de texte

```python
entry = tk.Entry(root, width=20, font=("Arial", 20))
```

`Entry` est la zone où les nombres apparaissent.

* `root` → la fenêtre
* `width=20` → largeur
* `font=("Arial",20)` → police Arial taille 20

---

# 8. Positionnement

```python
entry.grid(row=0, column=0, columnspan=4)
```

`grid()` organise les widgets en tableau.

* `row=0` → première ligne
* `column=0` → première colonne
* `columnspan=4` → la zone occupe 4 colonnes

Elle prend donc toute la largeur.

---

# 9. Liste des boutons

```python
buttons = [
    "7","8","9","/",
    "4","5","6","*",
    "1","2","3","-",
    "0",".","=","+"
]
```

Chaque élément de la liste représente un bouton.

Elle est organisée comme ceci :

```
7 8 9 /
4 5 6 *
1 2 3 -
0 . = +
```

---

# 10. Variables de position

```python
row = 1
col = 0
```

Les boutons commencent à la ligne 1, car la ligne 0 est occupée par la zone de texte.

---

# 11. Boucle `for`

```python
for b in buttons:
```

On parcourt tous les boutons.

À chaque tour :

```
b = "7"

puis

b = "8"

puis

b = "9"

...
```

---

# 12. Cas du bouton "="

```python
if b == "=":
```

Si le bouton est `"="`, on crée un bouton qui appelle

```python
calculate
```

---

# 13. Les autres boutons

```python
else:
```

Tous les autres boutons exécutent

```python
click(x)
```

où `x` vaut le texte du bouton.

Par exemple :

* bouton 5 → `click("5")`
* bouton + → `click("+")`

---

# 14. Pourquoi utiliser `lambda` ?

```python
command=lambda x=b: click(x)
```

Sans `lambda`, tous les boutons utiliseraient la dernière valeur de `b` après la boucle.

Grâce à

```python
lambda x=b
```

chaque bouton mémorise sa propre valeur.

Exemple :

```
Bouton 7 → click("7")
Bouton 8 → click("8")
Bouton 9 → click("9")
```

---

# 15. Position des boutons

```python
col += 1
```

Après chaque bouton, on passe à la colonne suivante.

Quand on atteint la quatrième colonne :

```python
if col > 3:
```

on revient à

```python
col = 0
```

et on descend d'une ligne :

```python
row += 1
```

Cela produit automatiquement la grille :

```
7 8 9 /
4 5 6 *
1 2 3 -
0 . = +
```

---

# 16. Bouton C

```python
tk.Button(root, text="C", width=20, command=clear)
```

Le bouton **C** appelle

```python
clear()
```

pour effacer la zone de texte.

Puis

```python
.grid(row=row, column=0, columnspan=4)
```

fait en sorte qu'il occupe toute la largeur de la dernière ligne.

---

# 17. Boucle principale

```python
root.mainloop()
```

Cette instruction démarre l'interface graphique.

À partir de ce moment :

* la fenêtre s'affiche ;
* le programme attend les clics de l'utilisateur ;
* lorsqu'un bouton est cliqué, la fonction associée (`click`, `calculate` ou `clear`) est exécutée.

Sans `mainloop()`, la fenêtre se fermerait immédiatement.

---

## Résumé du fonctionnement

1. La fenêtre est créée (`Tk()`).
2. La zone de saisie (`Entry`) est ajoutée.
3. Les boutons sont créés automatiquement grâce à une boucle.
4. Un clic sur un chiffre ou un opérateur ajoute le caractère dans la zone de saisie.
5. Un clic sur `=` récupère l'expression, la calcule avec `eval()`, puis affiche le résultat.
6. Un clic sur `C` efface la zone de saisie.
7. `mainloop()` garde la fenêtre ouverte et gère les interactions de l'utilisateur.

> **Remarque importante :** `eval()` est pratique pour un exercice ou une petite calculatrice, mais il n'est pas recommandé pour une application destinée à des utilisateurs, car il peut exécuter du code Python arbitraire si l'entrée n'est pas contrôlée. Pour une application réelle, il est préférable d'utiliser un analyseur d'expressions mathématiques plutôt que `eval()`.

PARTIE PYINSTALLER

POUR LA PARTIE, rendre l'application telechargeable côté client. Comme Linux mint m'empêchait d'installer pyinstaller en bloquant les paquets pour m'empêcher de modifier Python. J'ai dû utliser un envirronment virtuel en tapant cette ligne de commande. 

En clair

Cette applicarion a été développé en Python avec Tkinter. Afin de permettre son utilisation par des personnes n'ayant pas Python installé, le script a été transformé en application exécutable grẑce à Py

python3 -m venv .venv 

Après, il faut l'activer. 

source .venv/bin/activate

ensuite 

pip install py installer

J'ai reçu une erreur, car pyinstaller chargeait mon fichier dans mon environnement virtuel. J'ai recrée un dossier "Calculatrice" puis je l'ai mis dans mon dossier personnel afin qu'il puisse le retrouver. 

Maintenant, je peux taper : 

pyinstaller --onefile --windowed Calculator.py

J'ai pu avoir avoir de nouveaux dossiers, le dossier dist/ est le plus important. 

J'ai vérifié avec la commade ls 
 ls dist 
 et j'ai vu le fichier Calculator puis j'ai lancer l'exécutable ./dist/Calculator qui ouvre Tkinter

