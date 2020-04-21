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

# Indicateur de diffusion
Cet indicateur permet d'évaluer dans quelle mesure l'utilisateur peut contribuer à propager la pandémie:
* Plus il est faible et moins l'utilisateur contribue à propager l'épidémie,
* Plus il est élevé et plus l'utilisateur contribue à propager l'épidémie

L'indicateur de diffusion est proportionnel à la distance entre les deux lieux visités les plus éloignés sur une fenêtre de X jours et en tenant compte du degré d'infection de la zone et de la probabilité de transmission.
