# Welcome to the javatripdf wiki!

A partir du répertoire de bases
Parcourir les répertoire et sous-repertoire
pour chaque PDF , lire le pdf , analyse et move
A la fin purger les répertoire vide

## paramètre 
* -f : fichier pdf à traiter 
* -r : répertoire a traiter (scan répertoire et sous repertoire pour trouver des pdf) 
* -d : répertoire racine de destination 


Le paramétre -d est obligatoire et le paramétre -f ou-d est obligatoire 


## lire PDF
[Lire un pdf en Java ](https://mkyong.com/java/pdfbox-how-to-read-pdf-file-in-java/)

## analyse mots clef
mots ou phrase (regex) si trouver => mots clef + typeMotsClef (Rep1 , Rep2 , Rep3 , Fic1 , Fic2 )

## move et rename fichier dans les sous répertoire
déplace et rename du pdf analyser dans le repertoire/nom.pdf suivant les `typeMotsClef`

`MotsClefRep1`_`MotsClefRep2`_`MotsClefRep3`/`MotsClefFic1`_`MotsClefFic2`.pdf  


