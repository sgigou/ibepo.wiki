iBépo dispose d’un système de correction automatique et de suggestion de mots.


## Dictionnaire utilisé

Le dictionnaire utilisé est celui du système iOS, ce qui garantit une fiabilité et un respect de la vie privée exemplaire.


## Barre de suggestions

La barre de suggestion s’affiche au-dessus du clavier. Elle présente trois zones, présentant :

1. le mot saisi (si le mot n’existe pas, il est entouré de chevrons),
1. une correction du mot saisi (si le mot existe, il s’agira d’un mot proche),
1. une suggestion de mot plus long.

Si aucune suggestion existe, elle sera remplacée par une correction.

Si aucune correction existe, elle sera remplacée par une suggestion.

Si ni l’une ni l’autre n’existe, les champs seront vides et seul le mot tapé sera affiché.

Cette barre s’affiche même si la correction automatique est désactivée.


## Correction automatique

Dans les champs de texte le demandant, la correction automatique est activée.

Dans la barre de suggestion, l’un des mots est affiché en bleu. Il s’agit du mot qui sera inséré lorsque l’utilisateur saisira une touche de fin de mot (espace ou retour, par exemple).

La suggestion qui remplacera le mot tapé est déterminée selon les règles suivantes :

1. le mot saisi est choisi si il existe dans le dictionnaire,
1. sinon, la correction la plus probable est choisie (si il y en a une),
1. sinon, la suggestion la plus probable est choisie (si il y en a une),
1. sinon, le mot saisi est choisi, même si il n’existe pas dans le dictionnaire.

Lorsqu’une correction automatique a été appliquée, vous pouvez appuyer sur `Suppr` pour revenir en arrière, et le mot original que vous aviez saisi sera proposé à nouveau, et sera sélectionné comme suggestion principale.

Note : Si la correction automatique est désactivée, la barre de suggestion s’affiche quand même, mais la suggestion choisie est *toujours* le mot saisi, qu’il existe ou non.