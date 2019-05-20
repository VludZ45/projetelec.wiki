Le microcontrôleur que nous avons utilisé est un modèle 18F458. L’avantage de la famille des PIC18 est que leur palette d’instructions étendue nous permet de faire fonctionner du code C compilé de manière bien plus efficace que ses familles précédentes.

Tout d’abord, pour les membres de la famille des PIC 18F, il y a quatre choix possibles pour cadencer la puce, nous avons fait le choix d’utiliser un cristal externe connecté aux pattes OSC1 et OSC2. Sa valeur a été mise à 20 Mhz. Deux condensateurs en série et reliés à la masse permettent de définir la fréquence du cristal. La consommation du PIC augmente proportionnellement avec sa fréquence de fonctionnement, nous avons donc utilisé pour ces deux condensateurs des valeurs recommandées de 15pF.  

Ensuite, sur notre patte MCLR, nous avons mis en place un bouton poussoir avec une résistance pull-up sur notre alimentation de 5V. Le circuit RC mis en place nous donne une constante de temps de 10ms.( t = R.C) Ceci va permettre de limiter la vitesse à laquelle la broche peut changer d’état fiable.

De plus, la carte dispose d’une sonde de température LM35 ainsi qu’un amplificateur opérationnel LM741. La sonde est alimentée à 5V sur sa broche 1 et reliée à la terre sur sa broche 3. Tandis que sa broche 2 envoie une tension en sortie de 0 à 1v proportionnelle à la valeur de la température de la sonde allant de 0 à 100°( 1° >> 0.01V). C’est justement cette tension qui va être amplifiée par notre LM741. Dans ce cas-ci, notre but est d’obtenir une tension multipliée par 5, pour cela deux résistances d’une valeur de 1K Ohm et 4K Ohm nous permettent d’obtenir notre gain de 5. Gain = 1 +(R2/R1) soit Gain = 1 +(4000/1000) = 5.
Désormais 1° correspond à 0.05V.

Nous arrivons à la partie la plus intéressante de ce fameux PIC 18f458, la conversion analogique numérique (CAN). Nous disposons de 8 pattes analogiques sur notre puce mais seulement trois pattes nous intéressent. Les pattes AN0, AN2(VREF-) et AN3(VREF+).
Nous avons donc tout d’abord défini la tension de référence pour notre CAN qui se trouve entre 0 et 5V, pour cela nous mettons AN3 à 5V et AN2 à 0V. Le microcontrôleur sait maintenant dans quelle gamme de tension il doit travailler. L’ampli-op LM741 nous a permis d’amplifier la tension de sortie de notre LM35 en vue d’être interprété correctement par notre PIC.(0-1 à 0-5V).  La patte AN0 reçoit la tension de sortie amplifiée de notre sonde.
La conversion est donc effectuée correctement et nos deux décodeurs vont recevoir un bit correspondant à la valeur des dizaines pour l’un et la valeur des unités pour l’autre et l’afficher sur nos deux afficheurs 7 segments grâce à des instructions données par notre code C.

D’autre part, notre patte B0 est reliée à une LED rouge et notre patte B1 à une LED verte. Également grâce à notre code C, au-delà de 30° sur notre sonde, la LED rouge sera allumée, dans le cas contraire ce sera la LED verte.

Finalement, un port série est connecté à notre MAX232. Celle-ci est en communication avec notre PIC afin de recevoir les données de notre code JAVA.
