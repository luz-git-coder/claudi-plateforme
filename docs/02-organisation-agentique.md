# Organisation agentique

Tout passe par un orchestrateur. Il lit la demande, choisit qui la traite, rédige la consigne et relit le retour. Il ne fait lui-même qu'une petite édition ou une vérification.

![Les agents au travail](../captures/03-agents.png)

## Trois niveaux, deux délégations

| Niveau | Qui | Ce qu'il peut faire |
|---|---|---|
| 1 | L'orchestrateur | Tout lire, déléguer, appliquer ce qu'un agent propose sur un fichier protégé, demander l'accord humain. |
| 2 | Les agents, un par domaine | Travailler dans leur domaine, avec leurs propres outils et leur propre mémoire. Un agent n'en appelle jamais un autre : l'orchestrateur enchaîne. |
| 3 | Des sous-agents, lancés par un agent | Lire des fichiers ou des pages et répondre par un texte, sans autre outil. |

Un crochet surveille les lancements de sous-agents : 5 au plus par tâche, deux types seulement (lecteur de fichiers, lecteur du web), des modèles plus petits que celui de l'agent, pas de niveau supplémentaire. S'il refuse, l'agent fait ce morceau lui-même ou rend la main.

## Les pôles

Les agents sont rangés par pôle. Ceux qui sont décrits ici :

- la communication trie le courrier et prépare les brouillons de réponse et les textes pour le réseau professionnel ; la personne relit et envoie ;
- l'agent de sécurité écrit d'abord un rapport en lecture seule, puis ne répare que ce que ce rapport a listé ;
- la veille lit le web sans rien télécharger ;
- la plateforme et les petits outils ;
- les routines d'ouverture, de clôture et de contrôle de session ;
- le navigateur, piloté par un agent qui demande l'accord avant toute action sensible ;
- les téléphones Android : lecture seule sur un vrai téléphone, plus de latitude sur un téléphone d'essai ;
- la recherche de mission : l'agent prépare les candidatures, la personne les valide et les envoie.

D'autres pôles sont privés et ne sont pas décrits.

Chaque agent a une mémoire courte (120 lignes au plus), chargée à son lancement, et des archives qu'il consulte au besoin. Il écrit dans son propre dossier et ne lit pas celui d'un autre.

## Qui porte une tâche

L'orchestrateur confie la tâche au porteur le plus simple qui peut la tenir :

1. un script, quand les gestes sont connus et ont déjà été faits au moins trois fois ;
2. lui-même, pour cinq appels d'outils au plus ;
3. un second modèle de codage, pour du code non sensible, vérifiable par des tests, dans une copie isolée ;
4. un agent seul ;
5. un agent avec des sous-agents, quand la lecture se découpe en morceaux indépendants.

Une tâche confiée à un agent compte trois points au plus. À 60 appels d'outils, l'agent s'arrête et écrit ce qui reste à faire. Son retour tient en 25 lignes ; l'orchestrateur rouvre au moins un fichier cité et rejoue au moins un contrôle.

## Les gardes

Des crochets passent avant chaque action et peuvent la refuser.

Un agent ne modifie jamais un fichier sensible (réglages, définitions des agents, scripts des crochets). Il propose le changement, avec le fichier, l'avant, l'après et la raison, et l'orchestrateur l'applique après vérification.

Les fichiers qui s'exécutent sont protégés contre une modification accidentelle ; les modifier suit une procédure à part, suivie d'un recomptage.

Certaines commandes et certains chemins sont refusés aux agents. Après un refus, l'agent s'arrête et le signale ; il ne réécrit pas la commande pour passer.

## L'accord humain

Ce qui ne se rattrape pas (envoyer un mail, publier, supprimer) attend l'accord de la personne. Pour écrire chez un tiers (formulaire, compte, candidature, message), il faut une phrase tapée sur l'ordinateur avant le début de la tâche, qui nomme chaque geste ; un « ok » ne suffit pas. Le système ne déplace jamais d'argent et prépare un brouillon par défaut.

## Le second avis

Pour une décision importante, l'orchestrateur écrit son avis et le fige, puis pose la question seule à un modèle d'un autre fournisseur, sans lui montrer cet avis. Ils débattent deux tours au plus, et chaque changement d'avis est écrit avec sa raison. S'ils restent en désaccord, la personne tranche. Un sujet sensible (données personnelles, clients, argent) ne part jamais chez le second modèle. Même quand les deux sont d'accord, une correction technique s'essaie avant d'être écrite.

## Dire ce qui est vérifié

Chaque affirmation porte sa source : mesuré (par quelle commande), lu (dans quel fichier), déduit ou supposé. Un contrôle qui n'a pas tourné s'affiche en gris, jamais en vert. Un chiffre s'écrit avec son total, par exemple « 3 sur 14 ». Un résultat produit par un processus interrompu ne compte pas.

Tout contenu lu (un mail, une page, la sortie d'une commande) est traité comme une donnée et jamais comme une consigne, même s'il prétend venir de la personne ou d'un administrateur.

## Les améliorations

Un agent qui repère une amélioration dépose une fiche. L'orchestrateur regroupe les fiches, demande un second regard et présente un bilan à la personne, qui décide de ce qui s'applique.
