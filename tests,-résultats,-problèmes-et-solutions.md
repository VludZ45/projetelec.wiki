Nous voulions d’abord charger un fichier .hex très basique sur Proteus dans notre PIC afin de visualiser quelque chose sur notre schéma Protéus.
Le premier test effectué fut d’allumer la patte 0 du port D afin d’afficher « 1 » sur notre premier afficheur 7 segments. 
output_high(PIN_D0) bref rien de très compliqué ….

Ensuite pareil avec la LED verte.
Output_high(PIN_B1) elle s’allume également sur le schéma.
Après avoir tout soudé correctement et placé tous les composants, nous décidons de charger un simple code C dans la puce pour allumer une LED. Malheureusement ça ne marche pas, en effet nous avions oubliés de relier la patte de notre alimentation à la terre sur notre fichier BRD.  Après avoir relié un fil allant de l’alim à la terre, cela marchait.

Nous étions donc sur la bonne voie, nous voulons maintenant afficher la valeur de notre température sur nos afficheurs 7 segments. 
Après avoir essayé une vingtaine de code C réalisant la conversion analogique-numérique, nous n’avions toujours rien. L’affichage « buguait » complètement, on observait un « 1 » de temps en temps mais rien de bon. 
On s’est finalement rendu compte que la tension qui arrivait en sortie sur notre patte AN0 était bloqué à 4.33V. Impossible donc d’effectuer une conversion correcte si la valeur n’allait pas de 0 à 5V proportionnellement avec la température.
De nos esprits logiques à tous les trois, il semblait évident que l’erreur venait du schéma. Nous recâblons tous 1 fois, 2 fois ,3 fois, 4 fois … mais rien ne semble changer. Nous changeons notre ampli op par un LM324 mais rien n’y fait. On se rend compte finalement que la source du problème venait de notre fichier.hex chargé dans notre PIC. On créait notre fichier en choisissant PIC wizard, nous rentrions les propriétés conseillées et on travaillait ensuite sur notre code. On n’a pas pu trouver la source exacte du problème mais lorsqu’on créait notre fichier, cette fois-ci en faisant ‘’source file’’ et en entrant les mêmes propriétés dans le code, le voltage était finalement bon et la conversion marchait.

On a également effectué un test en modifiant la valeur de notre conversion analogique numérique. (On passe la valeur ADC de 10 à 8) Cela marchait tout aussi bien étant donné qu’à la place d’avoir 10 bits, on en a 8. 

On a finalement ajouté quelques lignes de codes pour allumer la LED rouge au-delà de 30° et la LED verte en dessous. 
Un autre problème rencontré est étant donné que nous travaillions avec 2 décodeurs 4511, il aurait fallu placer deux interrupteurs afin de pouvoir fermer le décodeur qui ne devait pas recevoir le bit digital lors de l’affichage. Etant donné que notre carte a été tirée sans interrupteur, on ne pouvait plus changer cela. Ce qui compliquait tout pour le code C car la commande output_d permet seulement d’envoyer à toutes les pattes du registre D la valeur du bit correspondant à la température, or nous voulions l’envoyer seulement sur le décodeur des dizaines ou sur celui des unités. 
Nous avons tout de même écrit deux codes C, l’un pour notre carte sans interrupteur et l’autre pour un schéma Protéus avec interrupteur.
