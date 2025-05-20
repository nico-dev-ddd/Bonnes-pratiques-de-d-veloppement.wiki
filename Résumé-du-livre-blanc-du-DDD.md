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
Hélas, le problème est plus profond, à tout niveau dans le code et surtout dans les mentalités. Toujours se souvenir que le code est un outil qui nous permet de mettre en place une solution.

### Ingénierie logicielle
Le métier de développeur devrait être un vrai métier d’ingénierie. L’ingénieur est celui qui fait passer la réalité de l’espace du Problème à celui de la Solution en faisant preuve de pragmatisme.

Cela implique deux choses :
1. Le problème métier doit être la préoccupation première des acteurs. **Il faut comprendre ce métier, parler métier, raisonner métier**. Toute décision doit être prise dans le contexte le plus large possible. Alors, peut se mettre en place une véritable collaboration avec les acteurs métier, à la recherche de la solution, ce qui peut éventuellement se concrétiser dans la réalisation d’un produit.
- Les développeurs qui ne pensent que technique se fourvoient.
- Les développeurs devraient être évalués non pas sur la rapidité à produire du code mais sur la façon de comprendre le métier, puis de résoudre des problèmes, avec ou sans code.
2. L’ingénieur est un être de terrain qui trouve une solution adaptée et généralement spécifique, chaque entreprise voulant trouver sa propre « sauce secrète ».
- Il s’agit rarement d’appliquer des recettes génériques comme certains progiciels aimeraient le faire croire.

### Absence de langage commun
Mettre le métier au premier plan ne suffit pas. Il faut également trouver un moyen de communication efficace. Souvent, l’équipe de développement et le métier ne parlent pas le même langage

Il arrive fréquemment que certaines choses semblent évidentes voire instinctives pour les experts métier, telles que des subtilités dans les concepts et dans les processus, mais qu’elles ne soient pas connues de l’équipe de développement, ce qui implique qu’elles ne pourront pas être intégrées dans les systèmes. Ces systèmes et ceux qui s’en servent ne sont pas alignés, et cela crée de la friction. Les mêmes travers peuvent également se retrouver au sein même de l’équipe de développement.

### Manque de soins
Le métier de développeur devrait être un vrai métier d’ingénierie. L’ingénieur est celui qui fait passer la réalité de l’espace du Problème à celui de la Solution en faisant preuve de pragmatisme.
Le développeur devrait limiter la dette Technique par analogie avec une dette financière : l’effort supplémentaire requis pour ajouter de nouvelles fonctionnalités correspond à l’intérêt généré par la dette. 

À tout niveau dans un système, du code le plus profond aux architectures des logiciels et du SI, des soins réguliers sont nécessaires pour garder les logiciels maintenables. **La maintenabilité est la valeur essentielle dans la conception d’un logiciel, avant même son bon fonctionnement**, pour rester le plus aligné possible avec la vision métier au gré de ses évolutions.

## Les trois piliers du DDD
1. **Collaborative modeling** : permet de remettre le métier en tant que préoccupation principale. La modélisation permet de passer de l’espace du problème à l’espace de la solution. Elle se fait de manière collaborative entre l’équipe de développement, les experts métier et les autres acteurs du projet. 
2. **Strategic design**: le mot d’ordre est de diviser pour mieux garder le contrôle. Il s’agit de transformer le modèle de domaine brut pour qu’il soit exploitable et traduisible dans un logiciel, en le partitionnant pour en diminuer la complexité. Il s’agit aussi de situer le produit dans son écosystème, de délimiter ses frontières et de qualifier leurs relations. 
3. **Tactical design** : c’est la partie qui parle le mieux aux aficionados de la technique mais **la moins importante dans le DDD**. On y trouve
des building blocks dont l’usage éclairé permet d’améliorer le design du code et de réduire la complexité accidentelle.

# I) Collaborative modeling

## Model-driven engineering
Le DDD fait partie des méthodologies d’ingénierie pilotées par une modélisation de problèmes métier. Le modèle est la clé pour réussir à construire une solution lorsque le domaine est complexe. 
La particularité du DDD est d’être agnostique tant aux méthodes de modélisation qu’aux moyens techniques de réalisation.

## Bird’s eye view design
L’un des objectifs de la modélisation est d’aider à la conception d’un système. Les modèles utiles sont ceux qui se construisent petit à petit, en passant d’une vision de haut niveau aux détails les plus fins. Ces différents niveaux en perspective permettent de produire une solution globale plutôt qu’une optimisation locale.

## Modèle du domaine
Quand on parle de modèle, on ne désigne pas spécifiquement un diagramme UML ou tout autre artéfact. Un modèle est avant tout un ensemble
d’abstractions. L’abstraction consiste à sélectionner les éléments en relation avec le problème métier et à les organiser.
La réalité ne peut pas être modélisée en détail sans une explosion de la complexité, cheval de bataille du DDD. On reste donc focalisés sur les cas d’utilisation du domaine métier, lui-même suffisamment complexe pour amortir l’investissement dans le DDD par les bénéfices qu’il permet. C’est pourquoi l’on parle de modèle du domaine (domain model).

Un bon modèle satisfait les cas d’utilisation métier et peut aussi enlever des contraintes ou amener de nouvelles opportunités. Trouver un tel modèle est toujours difficile et demande beaucoup d’expérience et d’expérimentations. Il ne faut donc pas hésiter à challenger en permanence son modèle, en particulier lors de la prise en compte de nouveaux besoins métier.

### Artéfacts
Le modèle est abstrait. Il est mental, dans les têtes des personnes impliquées dans la réalisation du système. On peut le concrétiser en artefacts de différentes formes : diagrammes, schémas, documentation… 
Cela facilite la compréhension du métier, complexe, en construction ou en évolution, mais aussi le partage des connaissances. Cela aide à faire en sorte que tout le monde soit aligné, en phase. Ces artéfacts peuvent également servir à l’élaboration du modèle, à sa compréhension et à sa diffusion.
⚠️ Il faut néanmoins éviter de s’attacher à de tels artéfacts.** Des artéfacts formels sont coûteux à produire, donc à maintenir. Par conséquent, personne ne le fera correctement. Ils vont donc rapidement finir par ne plus être fidèles au modèle qui ne cesse d’évoluer comme les besoins métier.** Dès lors, l’existence d’artefacts faux fait prendre de sérieux risques. En s’appuyant sur ceux-ci, on peut prendre des décisions erronées et potentiellement lourdes de conséquences.

Le principe YAGNI (You Ain’t Gonna Need It) dont on parle pour le code s’applique également ici. On a rarement un réel besoin de coucher un modèle au propre. 

### Parallèle avec les estimations
On connaît la difficulté, et même l’impossibilité dans l’ingénierie logicielle, de réaliser des estimations, des chiffrages en jours/homme ou en points de complexité, fiables. Pour autant, cela peut avoir des bénéfices que l’on manquerait en refusant tout travail d’estimation. L’important n’est pas de produire les artefacts de modèle (chiffrages). L’important se situe dans les sessions de modélisation (d’estimation) faites de manière
collaborative. Tout le monde participe, ce qui permet de bénéficier d’un effet de groupe (d’une intelligence collective ?) et du partage de connaissances du problème métier, de l’ébauche de solution envisagée et des possibles difficultés techniques.

### Analysis model, code model
Une fois seulement trouvé un modèle d’analyse (**analysis model**) qui est utile, on peut commencer le modèle implémenté dans le code (**code model**) mais ce n’est pas séquentiel. Le processus est itératif, le travail s’effectue sur les deux modèles, en recherchant du feedback de l’un vers l’autre. Cela permet aussi de varier les perspectives pour aider l’exploration du domaine. Les deux types de modèles sont fortement liés par le **langage commun** (ubiquitous language). Les découvertes peuvent se faire de part et d’autre, puis la connaissance est partagée, les modèles synchronisés et le modèle général enrichi. En liant étroitement le code à un modèle sous-jacent, on a non seulement un code qui fait sens mais aussi un modèle rendu pertinent. Ce lien doit aussi être évident. Pour cela, on privilégie un modèle qui s’implémente le plus naturellement possible et un design qui reflète le modèle de manière très littérale.

### Code et modélisation
**Le seul artéfact qui va concrétiser le modèle aussi fidèlement que possible et surtout dans la durée est le code source.** En bout de chaîne, le code qui a servi à produire le système est la source de vérité. Le code n’est pas le produit final mais une spécification confiée au compilateur qui va construire le produit. 