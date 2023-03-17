# Bonnes pratiques hardware du CAN bus

Lien de présentation [Wikipédia](https://fr.wikipedia.org/wiki/Bus_de_donn%C3%A9es_CAN)

## Topologie

### Ligne 
![image](https://user-images.githubusercontent.com/43466100/225920677-5635d749-aa96-4294-bfc3-6d9a300bd9d5.png)

Cette topologie est a privilégier pour assurer l'intégrité des données.

Deux terminaisons de ligne doivent êtres utilisées, une 120R provenant du master, une 120R en fin de ligne. Attention, seules deux terminaisons doivent être présente sur la totalité du bus au risque d'augmenter les erreurs sur ce même bus.

Les vitesses(fréquence) utilisables sont variables en fonction de la longueur du bus. Plus le bus est long, plus la vitesse doit être réduite.
Utiliser une vitesse inférieure la la vitesse max préconisée permet de limiter le pertes de données.

Vitesse(kbit/s) | Longueur(m)
-- | --
1 000 | 30
800 | 50
500 | 100
250 | 250
125 | 500
62,5 | 1 000
20 | 2 500
10 | 5 000

### Étoile
![image](https://user-images.githubusercontent.com/43466100/225920598-6e8ca73c-1f47-49b2-af32-22b568f07e7d.png)

L'architecture étoile peut être utilisée a une seule condition: utiliser un HUB central a toutes les connections. 

Ne pas utiliser ce hub revient a allonger (de beaucoup) la longueur totale équivalent en topologie ligne.

```diff
-De manière générale, cette topologie n'est pas recommandée.
```

### Anneau
![image](https://user-images.githubusercontent.com/43466100/225920784-54278e5c-4f0f-423c-a1b0-88dc54fce441.png)

