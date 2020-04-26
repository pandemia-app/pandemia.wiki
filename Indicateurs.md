**Pandemia** propose plusieurs fonctionnalités permettant de consulter son exposition à une pandémie en tenant compte des facteurs suivants :
1. les facteurs globaux :
    * probabilité de transmission du virus
    * durée d'incubation du virus
    * degré d'infection de la zone
    * affluence des lieux visités

2. les facteurs individuels :
    * durée de visite des lieux
    * degré de mobilité du citoyen

# Indicateur d'exposition
Cet indicateur permet d'évaluer l'exposition de l'utilisateur à la pandémie:
* Plus il est faible et plus l'utilisateur peut s'estimer protégé,
* Plus il est élevé et plus l'utilisateur peut s'estimer exposé

L'indicateur d'exposition est proportionnel au temps passé dans des zones populaires sur une fenêtre de X jours passés et en tenant compte du degré d'infection de la zone et de la probabilité de transmission.

Pour estimer cet indicateur, on construit un vecteur journalier composé de `H` heures x `60` minutes dans lequel on stocke l'affluence du lieu visité à l'instant _t_. Cette affluence peut être estimée de différentes manières: à partir du nombre de périphériques Bluetooth dans le voisinage ou en consultant un service de popularité des lieux (_e.g._, Google Places API).
On agrège ensuite les `X` vecteurs des `X` derniers jours et on calcule la moyenne harmonique sur l'ensemble des valeurs observées (à tester).
Cet indicateur individuel est ensuite pondéré par le degré d'infection de la zone et la probabilité de transmission du virus pour estimer la probabilité d'exposition au virus à l'instant _t_.

On utilise ensuite un moteur de règles floues pour estimer l'indicateur d'exposition:
- Si l'affluence est faible alors l'indicateur d'exposition est faible
- Si l'affluence est élevée et que la zone est exposée alors l'indicateur d'exposition est élevé.

**ATTENTION**: Cet indicateur est une probabilité d'exposition au virus, il ne constitue en aucun cas un test de dépistage mais sa valeur peut contribuer à identifier la nécessité de s'en procurer un.

# Indicateur de diffusion
Cet indicateur permet d'évaluer dans quelle mesure l'utilisateur peut contribuer à propager la pandémie:
* Plus il est faible et moins l'utilisateur contribue à propager l'épidémie,
* Plus il est élevé et plus l'utilisateur contribue à propager l'épidémie

L'indicateur de diffusion est proportionnel à la distance entre les deux lieux visités les plus éloignés sur une fenêtre de X jours et en tenant compte du degré d'infection de la zone et de la probabilité de transmission.
Cet indicateur s'appuie donc sur l'indicateur d'exposition pour le combiner au degré de mobilité de l'utilisateur pour estimer son risque de propager le virus à une plus grande échelle géographique en cas d'infection.
