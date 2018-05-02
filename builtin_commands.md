- ##### zz.main.propage

```
Synopsis :
    zz.main.propage
Description :
    Utilise rsync pour synchroniser le dossier .zsh et le fichier .zshrc avec le dépôt Git local.	
Arguments :
    None.
```
		
- ##### zz.main.update

```
Synopsis :
    zz.main.update [-n --no-sync] [-d --dry-run]	
Description :
    Met à jour ZZ en utilisant git pull puis synchronise automatiquement
    en utilisant zz.main.propage.
Arguments : 
    -d --dry-run		Simule la mise à jour.
    -ns --no-sync		Met le dépôts local à jour sans synchroniser automatiquement
				avec la production.
```

- ##### zz.plugin.link

```
Synopsis :
    zz.plugin.link PLUGIN NUM	
Description :
    Crée un lien symbolique activant un plugin.
    Cette fonction est acompagnée d'une autocompletion pour le nom du plugin.		
Arguments :
    PLUGIN			Plugin ZSH
    NUM				Numéro de priorité à trois chiffres compris entre 000 et 999.
				Les plugins sont chargés en fonction de ce numéro.
				Les liens seront chargés par ordre croissant. 000 en premier,
				999 en dernier.
```

- ##### zz.plugin.unlink

```
Synopsis :
    zz.plugin.unlink LINK	
Description :
    Supprime un lien symbolique créé par zz.plugin.link.
    Cette fonction est acompagnée d'une autocompletion pour le fichier lien.	
Arguments :
    LINK			Fichier lien symbolique.
