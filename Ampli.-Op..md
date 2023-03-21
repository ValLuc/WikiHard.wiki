# Sommaire

* [Les bases](#Les-bases)
* [Montages a base d'A.OP.](Montages-a-base-d'A.OP.)
    * [1. Montage suiveur](#1-Montage-suiveur)
    * [2. Montage non-inverseur](#2-Montage-non-inverseur)
    * [3. Montage inverseur](#3-Montage-inverseur)
    * [4. Montage différentiel](#4-Montage-différentiel)
    * [5. Montage sommateur](#5-Montage-sommateur)
    * [6. Montage sommateur non-inverseur (extensible a n-entrées)](#6-Montage-sommateur-non-inverseur-extensible-a-n-entrées)
    * Les bonnes références

**Sources :** 
* [_Sonelec-Musique_](https://www.sonelec-musique.com/electronique_theorie_aop.html)
* [_Elektronique_](http://www.elektronique.fr/cours/AOP/aop-montages-de-base.php)

# Les bases


## **C'est quoi ?**

Qu'est-ce qu'un amplificateur opérationnel (ou amplificateur linéaire intégré) ? Il s'agit d'un composant électronique qui permet d'effectuer une amplification différentielle sous forme d'opération mathématique simple (addition, soustraction, multiplication) et qui possède au moins 5 broches de connexion :

    1 entrée inverseuse notée "-"
    1 entrée non-inverseuse notée "+"
    1 sortie
    2 broches "-V" et "+V" (ou "V-" et "V+") pour son alimentation en tension

Ce circuit est quasiment toujours représenté sous la forme d'un triangle avec une pointe (souvent orientée vers la droite) qui représente la sortie. Sa représentation schématique ressemble la plupart du temps au dessin de gauche ci-dessous, mais il arrive que le dessinateur omette volontairement le dessin des broches d'alimentation (dans un souci de clarification du schéma), ce qui donne alors un dessin qui ressemble à celui de droite (remarque : les numéros de broches indiqués ci-dessous correspondent à un modèle d'AOP, pas à tous) :

![image](https://user-images.githubusercontent.com/43466100/225946576-572add50-1a56-4944-ae47-df1fda184571.png)

##Les paramètres notables 

**AC et DC** - En mode de couplage direct (sans [condensateur de liaison](https://www.sonelec-musique.com/electronique_theorie_condensateur_liaison.html)), un AOP peut traiter des tensions continues ou alternatives. 
    
**Usage** - Un AOP peut être utilisé pour décaler une tension continue, pour amplifier une tension continue ou alternative, il peut aussi être utilisé en comparateur de tensions (mais ce n'est pas son objectif initial).

**Impédance d'entrée** - Les entrées inverseuse et non-inverseuse ont une impédance très élevée, des valeurs de 10 MO ou 100 MO sont courantes (un AOP idéal présenterait des entrées dont l'impédance est infinie). Cette caractéristique fait que les entrées ne prélèvent quasiment aucun courant au circuit auquel elles sont raccordées et bien souvent on considère ce courant comme nul.
    
**Impédance de sortie** - La sortie possède une impédance très basse, de quelques ohms à quelques dizaines d'ohms en général (un AOP idéal présenterait une sortie dont l'impédance est nulle).
    
**Tension de sortie** - La tension de sortie de l'AOP est en relation directe avec (est une fonction de) la différence de potentiel qui règne entre les deux entrées inverseuse et non-inverseuse. En théorie, la sortie devrait délivrer une tension nulle si on appliquait une tension de même valeur (et en même temps) sur les deux entrées inverseuse et non-inverseuse (tension de mode commun).
    
**Gain (Av, amplification en tension)** - Le gain correspond au taux d'amplification en tension, au nombre de fois que la tension d'entrée va être multipliée. Le gain d'un AOP est généralement extrêmement élevé (plusieurs centaines de milliers, par exemple 160000 pour un classique LM741), quand on le fait travailler en boucle ouverte (sortie complètement isolée des entrées). En pratique et quand on veut utiliser un AOP en amplificateur linéaire, le gain est ramené à une valeur plus "raisonnable" de 10, 100, 1000 (voire un peu plus dans certains cas particuliers) en utilisant une résistance ou deux résistances qui permettent de ramener sur une des entrées, une fraction plus ou moins grande de la tension de sortie. Cette réinjection de la sortie vers l'entrée s'appelle une réaction ou contre-réaction. Plus la réaction ou contre-réaction est forte et plus le gain est réduit. Certains AOP ne sont pas stables (ils peuvent osciller spontanément) quand le gain est de faible valeur (gain de 1 à 3 par exemple). La tension de sortie d'un AOP est égale à la différence de tension entre les deux entrées (inverseuse et non inverseuse) multipliée par le gain. A noter qu'une contre-réaction présente l'avantage de réduire dans une certaine mesure les défauts de non-linéarité de l'AOP.
    
**Bande passante (bandwidth)** - Elle correspond à la plage de fréquence dans laquelle l'AOP peut travailler avec un "gain acceptable". Elle est souvent exprimée pour un gain de 1, ou sous forme de "produit gain-bande" (GBW). Plus on demande à un AOP un gain élevé et plus sa bande passante se réduit. Si par exemple on dispose d'une bande passante de 100 kHz avec un gain de 100 (40 dB en tension), la bande passante peut être réduite à 10 kHz (10 fois moins) avec un gain de 1000 (60 dB, 10 fois plus que 40 dB). Autre exemple avec un AOP dont le produit gain-bande GBW est de 22 MHz et dont le gain Av est fixé à 100 : dans ce cas la bande passante BW est égale à GBW/Av = 220 kHz. La fréquence de coupure en boucle ouverte (sans contre-réaction) correspond à la fréquence pour laquelle le gain de l'AOP diminue de 3 dB par rapport au gain obtenu en tension continue : si par exemple le gain est de 120 dB pour une tension continue (ou à une fréquence très basse, par exemple 1 Hz), la fréquence de coupure sera celle pour laquelle le gain aura chuté à 117 dB (120 dB - 3 dB), ce qui peut par exemple se produire à une fréquence de 10 Hz.
    
**Alimentation (power supply)** - De nombreux AOP sont conçus pour être alimentés de préférence avec une alimentation symétrique (alimentation double, une positive à relier à la broche +V, et une négative à relier à la broche -V). Certains modèles d'AOP se contentent néanmoins d'une alimentation simple (borne la plus positive de l'alimentation à relier à la broche +V, et borne la plus "négative" à relier à la masse). Un AOP prévu pour fonctionner avec une alimentation symétrique peut toutefois être utilisé avec une tension unique. De nombreux AOP sont prévus pour fonctionner avec une tension maximale de 36 V (+/-18V), certains acceptent plus (mais ils sont rares) et beaucoup accèptent moins (cas des AOP conçus pour les applications portables et dont la tension d'alimentation maximale ne peut excéder 5,5V ou 6V).
    
**Consommation (supply current)** - La consommation est généralement de l'ordre du mA pour un AOP. Certains consomment très peu de courant (quelques dizaines de uA) alors que d'autres réclament plusieurs mA. D'une manière générale, les AOP capables de monter haut en fréquence réclament une intensité de courant plus élevée. Ce point qu'on peut "négliger" dans un système alimenté par le secteur devient crucial pour un système portable alimenté par pile ou batterie.
    
**Mise en veille (shutdown)** - Certains AOP possèdent une fonction de mise en veille qui permet de faire chuter le courant consommé à une valeur ridicule. Là encore, ce point est grandement apprécié pour les applications portables.
    
**Excursion de tension en sortie (swing)** - Les tensions extrêmes maximales que peut délivrer un AOP n'atteignent pas la valeur de sa ou de ses tensions d'alimentation. Selon les modèles d'AOP, une différence de 2 V peut être observée (dans ce cas, avec une alimentation +/-15 V, la tension en sortie de l'AOP ne pas excéder +/-13 V). Si cela ne pose généralement pas de problème avec des tensions "élevées", il faut savoir que cela peut constituer une limitation gênante dans certaines applications, notemment quand l'alimentation se fait par pile. Un appelé dit "rail-to-rail" possède une très faible tension de déchet et la tension de sortie peut s'approcher de très près de la valeur des rails d'alimentation (-V, 0V ou +V selon la configuration).
    
**Courant de sortie maximal** - Un AOP ne peut généralement délivrer qu'un courant de sortie assez modeste, de quelques mA. Le courant de court-circuit de la sortie correspond à la valeur maximale de courant que l'AOP peut débiter quand la sortie est reliée à la masse. Pour certains AOP, ce courant de court-circuit est limité en interne, pour d'autres il n'est pas limité et peut être destructeur s'il dure trop longtemps.
    
**Temps de montée (slew-rate)** - Le temps de montée correspond au temps que met la tension en sortie pour monter ou pour descendre d'une certaine quantité sur une durée donnée. Il est spécifié par le constructeur pour un gain de 1. On peut par exemple trouver des valeurs de 0,5 V/us (cas du LM741), 10 V/us (par exemple MC33272), 180 V/us (par exemple LTC6226) ou encore 1000 V/us (par exemple THS4631). Le temps de montée conditionne directement la fréquence maximale et l'amplitude maximale de sortie que l'AOP peut traiter. Plus le slew-rate est élevé et plus l'AOP peut travailler avec des signaux rapides (de fréquence élevée). La valeur du slew-rate est d'autant plus "critique" que l'amplitude des signaux délivrés sur la sortie de l'AOP doit être élevée à des fréquences élevées (plus on monte en fréquence et plus il est difficile d'atteindre la tension maximale possible en sortie de l'AOP).
    
**Offset (tension de décalage)** - Normalement (en théorie), la tension en sortie d'un AOP est proportionnelle à la différence de tension entre ses entrées inverseuses et non inverseuses. Si on applique une tension identique sur les deux entrées (qu'on court-circuite pour l'occasion), la sortie devrait délivrer une tension nulle. Or souvent ce n'est pas le cas, on constate la présence d'une tension continue de quelques mV qui est due aux imperfections de l'étage d'entrée différentiel. En fait, cette tension d'offset correspond à la différence de tension qu'il faudrait appliquer entre les entrées inverseuses et non inverseuses pour avoir 0 V en sortie. Certains AOP possèdent une ou plusieurs entrées pour annuler cette tension d'offset (avec ajout d'un potentiomètre), d'autres n'en possèdent pas. Cette tension d'offset est parfois gênante (surtout quand on adopte un gain élevé), parfois elle n'est pas gênante. Quand sa valeur est problématique (critique), on s'arrange pour choisir un AOP dont la tension d'offset est garantie de très basse valeur. Par exemple, le LTC6226 de Analog Device présente une tension d'offset d'entrée de 95 uV maximum, avec une dérive de 0,4 uV/°C.
    
**Niveau de bruit (noise)** - Chaque composant électronique, même une simple résistance, possède un niveau de bruit qui lui est propre. Le niveau de bruit "ramené à l'entrée" d'un AOP dépend beaucoup de son modèle (de sa technologie et mode de fonctionnement). Ce niveau de bruit, exprimé en "V/Hz" (par exemple 1nV/√Hz pour le LTC6226) est d'autant plus critique que les signaux à traiter (appliqués à l'entrée) sont de faible amplitude.
    
**Distorsion** - Le taux de distorsion exprime la "quantité de déformation" que subit le signal de sortie par rapport au signal d'entrée. Il peut être exprimé en pourcentage (par exemple distorsion de 0,01%) ou en décibels (par exemple -90 dBc). Un taux de distorsion n'est significatif que si on précise dans quelles conditions il a été mesuré. Dire qu'un AOP présente un très faible taux de distorsion harmonique avec un signal d'entrée de 1 kHz / 1 V / gain de 10 et sortie chargée sous 10 kO ne renseigne aucunement sur les capacités du composant à traiter un signal d'entrée de100 kHz / 4 V / gain de 100 et sortie chargée sous 1 kO !
    
**Boîtier (package)** - Un même AOP peut être proposé dans différents types de boîtier par son fabricant : DIL, SIL, SOIC, etc. L'amateur comme moi préfère les gros boîtiers qui se manipulent aisément. Je regarde toujours d'un oeil douteux un AOP à 8 broches tenant sur une surface de 2mm x 2mm...

**PSRR (Power Supply Rejection Ratio)** - C'est la capacité d'un AOP a "filtrer" les perturbations provenant de son alimentation afin de ne pas les retrouver dans sa sortie. Cette valeur est exprimée en dB. 

---------------------------------------------------------------
## Montages a base d'A.OP.

-----------
### 1. Montage suiveur

$Vs = Ve $

Montage utilisé afin d'avoir une forte impédance d'entrée et une faible impédance de sortie.

![image](https://user-images.githubusercontent.com/43466100/225955143-22cca5a8-91be-4103-a423-fa72a7130068.png)

 
-----------
### 2. Montage non-inverseur

$Vs = Ve * (1 + {R2 \over R1})$

Montage utilisé pour amplifier une tension appliquée en entrée

![image](https://user-images.githubusercontent.com/43466100/225954902-eb675dc4-7c4c-44b2-96f9-005f5a1e19f1.png)

-----------
### 3. Montage inverseur

$Vs = Ve * {-R2 \over R1}$

Vs peut être soit :

* amplifiée: lorsque R1 › R2
* atténuée: lorsque R1 ‹ R2

Montage utilisé pour amplifier ou atténuer une tension appliquée en entrée

![image](https://user-images.githubusercontent.com/43466100/225955210-a313264a-e95b-479e-a723-848aae21d02d.png)

-----------
### 4. Montage différentiel

$Vs = (Vp - Vn) * {R2 \over R1}$

Les deux R1 doivent absolument être identiques
Les deux R2 doivent absolument être identiques 

![image](https://user-images.githubusercontent.com/43466100/226651911-39cd7adc-e744-44c5-9440-b680db42427c.png)

-----------
### 5. Montage sommateur 

$Vs = V1 * -(R3/R1) - V2 * (R3/R2) $

Si R1=R2=R3 Alors Vs = -(V1+V2)

![image](https://user-images.githubusercontent.com/43466100/225959211-6b0e9847-c482-4923-acff-5ab00371ba8c.png)

### 6. Montage sommateur non-inverseur (extensible a n-entrées)

$Vs = ((R2 + R1) / (n * R1)) * (V1 + V2 + ... + Vn) $

OU

$Vs = ((R2 + R1) / (n * R1)) * \sum_ {i=1}^{n}Vi    \sum_{n=1}^{10} n^2$ 

Il est possible d'ajouter autant d'entrée que voulu a partir du moment ou on ajoute une R0 par entrée
R0 doit être au moins égale ou supéreure a R1

![image](https://user-images.githubusercontent.com/43466100/226656494-4ca12254-7738-451c-9d02-98975c450b0f.png)
