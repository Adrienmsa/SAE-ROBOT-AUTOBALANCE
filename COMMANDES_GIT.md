# Les 5 commandes Git les plus utiles

Petit mémo pour travailler sur un projet avec Git et GitHub.

> Ouvre un terminal dans le dossier du projet avant de lancer les commandes.

## 1. Vérifier l’état du projet

```bash
git status
```

Affiche les fichiers modifiés et indique ce qui est prêt à être enregistré. C’est une bonne commande à lancer souvent.

## 2. Créer ou changer de branche

Créer une nouvelle branche et s’y placer :

```bash
git switch -c nom-de-ma-branche
```

Par exemple : `git switch -c ajout-documentation`.

Pour revenir sur une branche qui existe déjà :

```bash
git switch nom-de-la-branche
```

Une branche permet de travailler sur une modification sans toucher directement à la branche principale.

## 3. Préparer les modifications

```bash
git add nom-du-fichier
```

Ajoute un fichier à la prochaine sauvegarde Git. Pour ajouter toutes les modifications du dossier :

```bash
git add .
```

## 4. Enregistrer les modifications

```bash
git commit -m "Décrire la modification"
```

Crée une sauvegarde locale des fichiers préparés avec `git add`. Le message entre guillemets doit résumer le changement.

## 5. Récupérer et envoyer les modifications

Récupérer les changements de GitHub :

```bash
git pull
```

Envoyer sa branche sur GitHub :

```bash
git push -u origin nom-de-ma-branche
```

Remplace `nom-de-ma-branche` par le nom de ta branche. Pour les prochains envois depuis cette branche, `git push` suffit généralement. Récupérer les changements avec `git pull` avant de commencer aide à éviter les conflits.

## Exemple de routine

```bash
git switch -c ma-nouvelle-fonction
git status
git add .
git commit -m "Ajoute une nouvelle fonction"
git push -u origin ma-nouvelle-fonction
```

Après l’envoi, tu peux ouvrir une *pull request* sur GitHub pour proposer de fusionner ta branche dans la branche principale.
