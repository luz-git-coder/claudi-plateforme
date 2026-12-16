# Présentation

## Ce que veut faire Claudi

Claudi est un terrain d'essai pour des façons de faire travailler des agents. Le but, à terme, est un assistant personnel qui tourne chez soi, sur un ordinateur ordinaire ou un téléphone moyen, sans rien envoyer dehors. Il vise les gens qui ont beaucoup de travail numérique à déléguer (courrier, administratif, veille), informaticiens ou non.

On n'en est pas là : aujourd'hui, le modèle qui raisonne est hébergé par un fournisseur, et les échanges avec lui sortent de la machine (voir [Limites](05-limites.md)).

Les briques existent déjà : modèles, agents, crochets, mémoire en fichiers, second avis. Le travail est de les assembler et de mesurer ce que ça donne. Le second avis, les contrôles et la supervision coûtent du temps et des appels de modèle en plus ; ce coût et ce qu'il rapporte sont mesurés aussi.

## Le corps et le cerveau

Claudi, c'est le corps : les fichiers, les règles, la mémoire, les recettes, les canaux de communication, les interfaces et les machines. Le modèle est le cerveau, ce qui raisonne pendant une session.

Comme le système vit dans le corps, on peut changer de modèle sans le casser. Devant chaque nouvelle brique, on se demande si elle relève du corps (un fichier, une recette, un canal) ou du cerveau (une consigne, une session), et on choisit le corps quand c'est possible.

Le système porte un prénom parce que son résultat vient de l'ensemble : l'architecture, les interfaces, les agents organisés en pôles et plusieurs modèles.

## La plateforme

La plateforme est l'interface du corps. Elle réunit le superviseur de l'ordinateur et l'application du téléphone, et on l'ouvre depuis plusieurs appareils. Elle sert à voir le système en entier, en particulier l'écart entre ce qui a été demandé et ce qui a été fait.

Elle lit beaucoup et écrit très peu. Depuis le téléphone, elle ne fait qu'un dépôt pour l'orchestrateur, et seulement depuis un appareil enregistré.
