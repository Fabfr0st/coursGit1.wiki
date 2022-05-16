### Créer un dépôt de rien
```
echo "# php" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/FabienCeppic/coursGit1.git
git push -u origin main
```
### Créer un dépôt depuis un dossier local déjà existant
```
git remote add origin https://github.com/FabienCeppic/coursGit1.git
git branch -M main
git push -u origin main
```