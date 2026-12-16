# Sécurité

La plateforme affiche des choses sensibles : des conversations, l'activité des agents, l'état de la machine. Elle refuse donc par défaut.

## Sur l'ordinateur

- Le serveur n'est joignable que depuis l'ordinateur et depuis les appareils du réseau privé entre appareils, ouvert sur décision de la personne.
- Les conversations sont fermées par une phrase saisie sur l'ordinateur.
- Depuis l'ordinateur, écrire à l'orchestrateur est refusé par défaut : la plateforme y reste en lecture seule, comme le montrent les captures. Cette écriture ne s'ouvre qu'avec une validation par empreinte digitale.
- Les liens symboliques ne sont pas suivis, la taille des fichiers lus est plafonnée et les journaux sont lus par la fin.
- Les secrets reconnus sont masqués avant tout affichage, et un chemin personnel est remplacé par « ~ ».
- L'interface insère tout en texte brut, jamais en HTML.

## Depuis le téléphone

- Chaque appareil doit être enregistré, avec une session.
- Le téléphone ne lit que des écrans choisis, sous forme de nombres, de dates et d'états, sans texte libre.
- Les pôles privés et les conversations restent sur l'ordinateur. Un écran refusé répond toujours la même phrase, avant de lire le moindre fichier.
- La seule écriture permise est un dépôt pour l'orchestrateur, signé par la clé de l'appareil, avec un plafond par heure.
- L'orchestrateur traite ce dépôt comme une donnée. Un « oui » venu du téléphone ne vaut que pour une action sans risque ; une action sensible demande une confirmation de plus, et une action qui touche un tiers, une phrase tapée sur l'ordinateur. Un message non traité est écarté au bout de 30 minutes.

## Avant une mise en service

Chaque changement de la plateforme suit le même chemin : des tests qui échouent d'abord, le code, des tests qui passent, une démonstration sur données inventées, un rapport de l'agent de sécurité en lecture seule, puis une pose par un script qui vérifie l'empreinte de chaque fichier. Personne ne modifie à chaud la version en service.

Ce qui n'a jamais été contrôlé est listé dans [Limites](05-limites.md).
