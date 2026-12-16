# La plateforme Claudi

*[English version](README.en.md)*

Claudi est un système agentique personnel, fait d'outils qui existent déjà : modèles de langage, agents, crochets, fichiers de mémoire. On mesure ce qu'ils donnent ensemble. La plateforme sert de tableau de bord : on y suit les conversations, les agents au travail et l'état de la machine, depuis l'ordinateur ou un téléphone. Le téléphone lit, et il ne peut écrire qu'une chose, un dépôt signé pour l'orchestrateur.

La plateforme tourne sur la machine, mais le modèle qui raisonne est hébergé : aujourd'hui, le système dépend du réseau.

Ce dépôt contient la documentation, des captures et des vidéos, sans le code. Toutes les images ont été faites sur des données inventées : aucune conversation, aucun nom ni aucun fichier réel n'y paraît.

![Les trois fenêtres de la plateforme](captures/01-conversations-verrouillees.png)

## Sommaire

1. [Présentation](docs/01-presentation.md) : à quoi sert Claudi.
2. [Organisation agentique](docs/02-organisation-agentique.md) : l'orchestrateur, les agents par pôle, les sous-agents en lecture seule, les gardes, l'accord humain, le second avis.
3. [Les écrans](docs/03-ecrans.md), un par un.
4. [Sécurité](docs/04-securite.md) : ce que la plateforme refuse.
5. [Limites](docs/05-limites.md) : ce qui manque encore.

## Vidéos

Une présentation commentée d'environ une minute ([V0-presentation-commentee.mp4](videos/V0-presentation-commentee.mp4)), puis quatre vidéos courtes et muettes dans [videos/](videos/LEGENDES.md) : le tour des trois fenêtres (page des décisions comprise), un agent au travail, le verrou des conversations, la vue du téléphone.

## Aujourd'hui et la cible

| Aujourd'hui | La cible |
|---|---|
| Le modèle qui raisonne est Claude, hébergé par Anthropic. Un second modèle, d'un autre fournisseur, donne son avis sur les décisions importantes. | Un modèle ouvert, sur la machine, branché au même système. |
| Les règles, la mémoire, les agents et l'interface sont des fichiers sur un ordinateur personnel. | Le même système sur une machine dédiée, allumée en continu. |
| Un seul utilisateur, installation faite à la main. | Une installation possible sur un matériel modeste. |

## Licence

Les textes, les captures et les vidéos de ce dépôt sont publiés sous licence [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE).
