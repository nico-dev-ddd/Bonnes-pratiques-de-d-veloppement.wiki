# Résumé du [livre blanc du DDD](https://landing.soat.fr/hubfs/Ressources%20Site%20Internet/Livres%20Blancs/SOAT_LB-DDD-APR2021-WEB.pdf)

L’objectif de ce livre blanc est d’offrir une porte d’entrée au DDD, couvrant ses différents aspects jusqu’aux plus récents, le tout sans se perdre dans des subtilités philosophiques ou techniques.

## Introduction
L’objectif de ce livre blanc est d’offrir une porte d’entrée au DDD, couvrant ses différents aspects jusqu’aux
plus récents, le tout sans se perdre dans des subtilités philosophiques ou techniques.
La notion de DDD provient du livre [ Domain-Driven Design: Tackling Complexity in the Heart of Software d’Eric Evans](https://www.amazon.fr/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215) sorti en 2003 : la référence, appelé Big Blue Book.

## DDD en trois mots

Définition proche de celle de Scott Millet : DDD est une approche de conception de logiciel. Cette approche est centrée sur le métier, pour des domaines présentant des problématiques complexes. DDD regroupe un ensemble de principes, de pratiques et de patterns qui vont permettre aux équipes de se concentrer sur ce qui est essentiel à la réussite commerciale, tout en façonnant un logiciel à même de gérer la complexité à la fois technique et métier.

On peut résumer le DDD en trois mots : Métier · Complexité · Modèle (MCM).

### Métier
Le Métier est synonyme de Domaine tout en étant plus simple à appréhender. Le Métier est une préoccupation permanente et essentielle dans le DDD, la raison d’être des logiciels de notre industrie étant de répondre à un besoin métier.

### Complexité
La Complexité est le nerf de la guerre du DDD. Elle désigne à la fois la complexité métier et la complexité technique. L’objectif est de s’attaquer
à la complexité afin de la réduire.

### Modèle
Modèle découle de Design, le troisième D de DDD.  Il faut se rappeler que tout logiciel est façonné au moyen d’une modélisation du Problème et a pour but d’en apporter une Solution. Le modèle est donc la clé de voûte du logiciel.

## La complexité dans la réalisation de logiciels
L’objectif du DDD est de maintenir la complexité en dessous d’un certain seuil, compréhensible par le cerveau humain. Cela permet de conserver un
produit maintenable dans le temps.
La complexité présente deux composantes : 
* La complexité inhérente au métier => Essentielle
* La complexité technique et du Legacy => Accidentelle

### Métier relégué au second plan
Eviter les architectures purement technique (Controller, DAO, DTO, Service) mais aveugle. En guise de remède, Oncle Bob prône la [Screaming architecture](https://blog.cleancoder.com/uncle-bob/2011/09/30/Screaming-Architecture.html), une architecture logicielle où le métier saute aux yeux.
Hélas, le problème est plus profond, à tout niveau dans le code et surtout dans les mentalités
Toujours se souvenir que le code est un outil qui nous permet de mettre en place une solution.

### Ingénierie logicielle
Le métier de développeur devrait être un vrai métier d’ingénierie. L’ingénieur est celui qui fait passer la réalité de l’espace du Problème à celui de la Solution en faisant preuve de pragmatisme.

Cela implique deux choses :
1. Le problème métier doit être la préoccupation première des acteurs. **Il faut comprendre ce métier, parler métier, raisonner métier**. Toute décision doit être prise dans le contexte le plus large possible. Alors, peut se mettre en place une véritable collaboration avec les acteurs métier, à la recherche de la solution, ce qui peut éventuellement se concrétiser dans la réalisation d’un produit.
- Les développeurs qui ne pensent que technique se fourvoient.
- Les développeurs devraient être évalués non pas sur la rapidité à produire du code mais sur la façon de comprendre le métier, puis de résoudre des problèmes, avec ou sans code.
2. L’ingénieur est un être de terrain qui trouve une solution adaptée et généralement spécifique, chaque entreprise voulant trouver sa propre « sauce secrète ».
- Il s’agit rarement d’appliquer des recettes génériques comme certains progiciels aimeraient le faire croire.



