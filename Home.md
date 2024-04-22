# Welcome to the Automate wiki!

---

## Les automates finis



Un automate permet de reconnaitre des mots

Un automate est composé :

1.   D'états
2.   Des états d'entrée
3.   Des états de sortie
4.   Des transitions 
5.   D'un alphabet : ensemble des lettres que composent les mots qui vont être reconnu par l'automate

Ici, on ne voit que les automates finis, c'est-à-dire qui sont composés d'un nombre fini d'états

Pour ce projet, nous n'avons pas utilisé les automates asynchrones, c'est-à-dire qui inclut le mot vide E (epsilon).
Contrairement aux automates asynchrones dans les automates synchrones, on peut savoir exactement où on se trouve à chaque étape dans l'automate.;

Il existe plusieurs types d'automates que ce projet vise à determiner et à transformer dans le type voulu,
il existe donc :

-    Automate déterministe ou non déterministe
-    Automate standard
-    Automate complet
-    Automate minimal
-    Automate complémentaire

## Type d'automates

> Un automate <span style="color:red">déterministe</span> est un automate fini qui ne possède qu'une seule entrée et chaque état admet au plus une seule transition pour chaque "libéllé"

![img_1.png](img_1.png)

> Un automate <span style="color:red">complet</span> est un automate qui a une transition pour chaque caractère du langage pour chaque état.
Il ne peut pas y avoir de transition vide.

![img.png](img.png)

> Un automate <span style="color:red">minimal</span> est un automate avec le plus petit nombre d'états, déterministe qui reconnait le langage L. Cet automate est unique.

![img_3.png](img_3.png)
![img_4.png](img_4.png)

> Un automate <span style="color:red">standard</span> est un automate qui possède qu'une seule entrée et il ne dooit pas y avoir de transition vers cette entrée

![img_2.png](img_2.png)




### Pour la mise en page markdown sur 

https://docs.github.com/fr/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax




