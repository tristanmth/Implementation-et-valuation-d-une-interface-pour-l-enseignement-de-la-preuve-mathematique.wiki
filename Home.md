# Bienvenue a l' Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique wiki!

## Membre du groupe

* Nathanaël Rasoamanana
* Tristan Mathon

## Résumé

Dans le cadre de notre Travail d’Études et de Recherche (TER), nous avons développé une interface graphique pour un assistant de preuve. Notre objectif était d’intégrer des assistants de preuve dans les cours de mathématiques. Plus précisément, nous avons concentré nos efforts sur la représentation des tableaux de variation, combinant harmonieusement la partie assistant de preuve avec l’interface utilisateur.

Nous avons choisi de coder l’interface principalement en JavaScript, conformément aux directives de nos tuteurs. Ce choix s’explique par le fait que ce projet sera à long terme implémenté sur JsCoq, un assistant à la preuve mathématique basé sur le web. Malgré quelques améliorations possibles, le résultat est fonctionnel et répond à nos attentes. Étant donné que ce projet s’inscrit dans la durée, nous espérons que la documentation que nous fournissons sera utile à ceux qui poursuivront ce travail.

## Summary

As part of our Research and Study Project (TER), we developed a graphical interface for a proof assistant. Our goal was to integrate proof assistants into mathematics courses. Specifically, we focused on representing variation tables, seamlessly combining the proof assistant functionality with the user interface.

We chose to primarily code the interface in JavaScript, following the guidance of our tutors. This decision was influenced by the long-term plan to implement this project in JsCoq, a web-based mathematical proof assistant. Despite some possible improvements, the result is functional and meets our expectations. Given the project’s long-term nature, we hope that the documentation we provide will be helpful to those who continue this work.


## Documents à rendre

*  [Le cahier des charges](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Document_a_rendre/TER_cahier_des_charges.docx.pdf)
*  [Le cahier de recette](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Document_a_rendre/TER_cahier_de_recette.docx.pdf)
*  [La conception détaillée/Plan de développement](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Document_a_rendre/TER_plan_de_developpement.docx.pdf)
*  [Le manuel d'utilisation](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Document_a_rendre/MANUEL%20D%E2%80%99UTILISATION.pdf)
*  [Le manuel d'installation](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Document_a_rendre/MANUEL%20D%E2%80%99INSTALLATION.pdf)
*  [Le plan de tests](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Document_a_rendre/PLAN%20DE%20TESTS.pdf)
*  [La documentation interne du code](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Document_a_rendre/DOCUMENTATION%20INTERNE-1.pdf)
*  [Le code sources du programme](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/tree/main/TER_Mathon_Rasoamanana/Prototype_tabvar/src)
*  [Le rapport de projet](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Document_a_rendre/RAPPORT_TER-2.pdf)


## Diaporama

[Soutenance intermédiaire](https://github.com/user-attachments/files/15839043/TER-1.pdf)

Soutenance finale


## Vidéo

[Vidéo de présentation](https://github.com/tristanmth/Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique/blob/main/TER_Mathon_Rasoamanana/Pr%C3%A9sentation_Vid%C3%A9o/DEMO_Produit_Final.mp4)

## Compte rendu des réunions

Mercredi 8 novembre

    QUESTIONS SOULEVEES :
        Quel interface voulons-nous?
         - inspiration d'autre interface
         - Faire une interface générale et une spécifique qui est le tableau de variation
         - Implémenter un tableau de variation minimaliste
         - Le tableau de variation, le faire de la meme frorme et avec la meme interaction qu'un tableau excel
         - Espace spécifique pour l'extension graphique
         - /!\ garder une partie cop pour forcé l'interaction

         Quel langage de programation utiliser?
         - Codé en js/html

         Est-ce qu'on veut que Coq indique le point d'interogation tout de suite? on veut que l'élève ait une démarche active pour demander la vérification.
         - Pour éviter les frustrations du type quand on doit entrer son numéro de sécurité sociale, et que l'interface nous engueule parce qu'un numéro fait tant de chiffre et qu'on est en train d'en taper (du coup on n'a pas fini).

    A FAIRE POUR LA SUITE:
         Réaliser une interface naturelle, sans apprentissage supplémentaire pour l'élève (langage coq)
         Réaliser un/des scénario.i sur ces interfaces
         Regarder du côté des logiciels de tableurs sur comment l'interface est conçu pour produire le tableau.
         Regarder du côté des autres assistants de preuves.
            Natural Number Game
	     Regarder du côté des autres logiciels manipulant du graphique dans un contexte scolaire (Geogebra, etc.), et comment on fait la différence entre ce qu'on a entré et ce qu'on a reçu.
	     Regarder les paquets graphiques R. En particulier sur l'aspect modulaire.
         
         On garde la généralité dans la tête : le but ultime serait d'importer un paquet et de voir des boutons spécifiques aparaitre (par exemple des boutons pour manipuler spécifiquement des tableaux de variation).


Mercredi 17 Novembre

    QUESTIONS SOULEVEES :
        Que se passe-t-il réellement entre workerCoq et coq?
        - En coq on peut faire tout ce que l'on veut, on peut implementer a peut pret tout et n'importe quoi grace a CAML qui est derriere coq.

        Est ce que les utilisateur ne veut pas etre trop perdu si l'interface change?
        - Pour les experts Coq, on pense que non.
        - Pour les étudiants, iels verront a priori d'abord cette nouvelle interface, donc pas forcément.
        - Jouer sur des icones dans l'angle des fenêtre pour indiquer leur sémantique (icone Coq, icone utilisateur par exemple).


    A FAIRE POUR LA SUITE:
        Comprendre le langage coq.
        Etudier les tableaux de variation.
        Etablir un écheancier.
    

Mercredi 22 novembre

    FAIT DURANT LA REUNION :
        Présentation de l'echeancier
            Remarques : 
            - Décortiquer coq
		    - Etat de l'art sur les possibilités en terme de technologies
		    - Propositions d'idées
		    - Limmites et possibilités(ce qu'on sera en mesure de faire) 
        Presentation des interfaces graphiques (v0)
            Remarques :
            - Dans la zone coq en interaction avec l'élève, faut il que ce dernier mette toutes les preuves?
            - Que faire de l'historique des commandes?
            - Transformer le tableau de variation en textepour pouvoir l'enregistrer. Texte interprétable par coq.
            - Rajouter un bouton pour une zone de fonction vide (fonction non continu sur un interval).
            - Lorsque l'eleve demande verification (?) expliciter l'erreur a l'eleve. il rend explicite ce qui était implicite dans le tableau.
        Explication de la conception du "faux cop" pour pouvoir le decortiquer.
            Assez flou car complexe.
            Coeur de coq et quelque tatctique en CAML.
            Les preuves de coq sont en GALINA.
            Interface de coq en CAML et js.

    A FAIRE POUR LA SUITE:
        Finir scénario avec les nouvelles interfaces graphiques suite au remarque ( ce que l'on veut dans l'absolu)
        Commencer la bibliographie sur d'autres interfaces de Coq, voir comment elles ressemblent / interagissent. 

Vendredi 24 Novembre	

    A FAIRE POUR LA SUITE:
	    Prototypes interface coq (Scénario d'utilisation)
		    Fonction X²
		    Fonction /X-1 
	        Natural Number Game

Mercredi 29 Novembre

    FAIT DURANT LA REUNION :
        Présentation des scenarios.
            Remarques :
            - Les scénarios doivent satisfaire toutes les fonctions proposées aux étudiant de la licence.
            - Enoncé type de consignes .

    A FAIRE POUR LA SUITE :
	    Mettre les prototypes et les diagrammes sur Git.
	    Enoncé type de consignes .
	    Revoir l'objectif de l'interface.

Mercredi 06 decembre

    QUESTIONS SOULEVEES :
        S'interesser aux technologies a utiliser?
        - SVG peut etre interessant a utiliser d'un point de vu graphique pour ajouter, supprimer des schémas...
	    - Définition API : "Application programming interface, est un programme permettant à deux applications distinctes de communiquer entre elles et d’échanger des données. Cela évite 	notamment de recréer et redévelopper entièrement une application pour y ajouter ses informations. Par exemple, elle est là pour faire le lien entre des données déjà existantes et 	un programme indépendant. Par exemple, si vous souhaitez intégrer une carte Google sur votre site Internet, vous utiliserez une API Google Maps" 	https://datascientest.com/api-tout-savoir
        - Définition de framework :
            Framework frontend : vue.js, react, AngularJS ...
            Framework backend : PHP, Java, Python, Ruby ... 

Vendredi 15 décembre 

    FAIT DURANT LA REUNION :
        Lorsque l'on trouve un resultat, par exemple un valeur interdite ou une racine, cette derniere s'implémente directement dans le tableau de variation. Mais cela implique un probleme "Est ce que l'eleve pourra toujours interagir avec le tableau de variation? en tout cas dans le meme "mode" ou il ecris ces demonstration?"


        Nous avons parlé aussi des technologies, nous avons eu la piste de svg mais ce langage est "particulier". Le fait que le logiciel sur lequel nous allons interagir est jscoq alors nous pensons que faire l'interface en js et en css serait plus interressant, de plus il existe de nombreuse bibliotheque en js. De plus js peut faire des requetes a jscoq
        Il faudra qu'on se renseigne sur les biblio existantes, et en trouver une qui soit relativement standard (compréhensible) pour pouvoir etre comprise par pas mal de monde et ainsi etre modifier, au lieu d'etre supprimée.

        On a fait la connaissance avec coq_waterproof, qui au lieu d'etre ecrit en tactic en langage coq, elles sont ecrient en langage courant, ce qui sera plus simple au eleves de comprendre, le bemol c'est qu'il ne faut pas faire de faute de frappe sinon une erreu coq ne comprendra pas

    QUESTIONS SOULEVEES :
        Quelles fonctionalités a implementer dan sl etableau de variation?
        - on sait que
        - on a
        - on veut démontrer 
        - on pose
        - si/alors/donc
        (- trivial)

        Peut on faire une structure général du probleme?
            On veut demontrer que ...
            | On pose ...
            | | on sait que...
            | | | On a...
            ...

30 avril 2024

    Voir les documents à rendre et organisation. 

    Combiner les maquettes 
    Il faut 4 zones: --> V1
    
    -2 zones pour l'élève 
    -Partie textuelle 
        Ex: Appeler des modules implémentées. "Fonction définition"
    -Partie graphique --> V0.1
        Compléter le tableau de variation. 
        Pouvoir modifier les données(changer, supprimer, ajouter). 
        Entrer la fonction à traiter
        mettre le tableau de variation dans la partie du haut afin d'inciter l'utilisateur a l'utiliser en premier

    pour demontrer si c'est decroissant ou croissant faire en fonction de la fonction au lieu de la derivé comme l'elev, car cela permettrai de ne pas corriger le croissance ou decroissance en fonction du signe de la derivé que l'eleve a mis 

    -2 zones pour les retours de Coq
    -Description de ce qu'il se passe 
        Ex: "Une fonction a été entrée" , "Fonction valide"
    -Retours sur les erreurs et les incohérences
        Il faut un bouton [?] V0
        Les erreurs s'affichent dans cette zone seulement lorsque le bouton [?] est cliqué. 
        L'élève peut compléter son tableau graphiquement même s'il y a des erreurs. 
        Si une erreur est corrigée, l'affichage est actualisé quand on appuie de noueveau sur le bouton [?]. 
    
    Pour indiquer qu'il y a une erreur:   
    -Idée 1 : catégoriser les erreurs et y mettre des codes couleurs.
    (La couleur du bouton changera en fonction de type d'erreur.) 
    -Idée 2 : Ne pas sépcifier l'emplacement de des erreurs sur le graphique. 
    (J'ai du mal à savoir comment on pourrait le faire. Peut-être en utilisant des couleurs aussi en surlignant le fond de la ou il y a l'erreur.) ==> def les types d'erreur
    -Idée 3 : faire vibrer légèrement le bouton pour dire qu'il y a une "erreur"
    -Idée 4 : le bouton devient cliquable des la premiere "erreur"

    A faire : 
    Finir la documentation de l'API 
    -->Est-ce que ça fait partie de la documentation interne ?

06 mai 2024

    Peaufinage des idées et reflexions sur la maquette. 

    * Maquette en 4 parties *
    - En haut a gauche : tableau de variation + function_definition(…)
        - cela permet de "forcer" l'utilisateur d'utiliser le tableau de variation
    - En bas a gauche : zone de texte de l'utilisateur
        - partie de gauche est dédier a l'utilisateur (comme dans le logiciel de coq)
    - En haut a droite : Retour erreur faite par l'utilisateur
    - En bas a droite : Retour "automatique" de coq en fonction de ce qu'a ecris l'utilisateur
        - Les retours peuvent etre fait dès que l'utilisateur utilise des "outils" (cf plus bas) ou des retours des fonction tels que validate(…)…


    * Outils *
    fonction qui aide l'utilisateurs afin de remplir au mieux son tableau de variation, les fonctions peuvent etre : 
    - isPositive(…) 
    - Compare_value(…)
    - …

    * Utilisation du tableau de variation * 
    - Compléter le tableau de variation. 
    - Pouvoir modifier les données(changer, supprimer, ajouter). 

    * Bouton [?] * 
    /!\ Dans tous les cas l'utilisateur peut continuer d'ecrire et de remplir la tableau meme si il y a des erreurs
    /!\ Si une erreur est corrigée, l'affichage est actualisé quand on appuie de noueveau sur le bouton [?]. 

    Emplacement
    - 1 : en haut a droite dans la partie tableau de variation
    - 2 : a cheval entre les deux parties de l'utilisateur
    Retour
    - 1 : mettre des "?" au dessus de chaque erreur 
    - 2 : Catégoriser les erreur pour colorier le bouton de la couleur de la plus "grosse" erreur
    - 3 : catégoriser les erreur et une fois le bouton appuyer surligner les erreur de la couleur correspondante
    - 4 : des que l'utilisateur écris une erreur le bouton vibre doucement
    - 5 : le bouton devient cliquable des la première erreur

    * Correction du graphique * 
    Fleche croissante et decroissante
    - pour démontrer si c'est décroissant ou croissant faire en fonction de la fonction au lieu de la dérivé ,car cela permettrai de ne pas corriger le croissance ou décroissance en fonction du signe de la dérivé que l'élevé a mis, mais directement en fonction de la fonction.

07 mai 2024

    *Organisation 
    Trois tâches principales à venir: 
    -Documentation de l'API
    -Finalisation de la maquette
    -Construction de l'interface

    *Avancements
    -Prototypage de la maquette sur FIGMA
    -Documentation de l'API du module tabvar 
    -Fonctions de base
        -init --> OK
        Description: Initialisation.

        -validate --> OK
        Description: Validation d'une expression, et affichage de l'expression parsée.

        -compare_values --> OK
        Description: Entre deux expressions, déterminer la plus grande si c'est possible.	 

        -simplify --> OK
        Description: Simplifier une expression en une expression équivalente sur son domaine de définition.

        -deriv --> OK
        Description: Dériver une expression selon une variable.

        -expr_to_dom --> Incomplète
        Description: Conversion d'une expression en un nœud HTML affichable.

        -function_definition --> Icomplète
        Description: Définir une fonction à un argument.

        -develop --> Incomplète
        Description: Développer une expression arithmétique en une expression équivalente.

        -replace --> Pas encore défini
        Description: Remplace x par ex dans l'expression e.

        -interval --> Pas encore défini 
        Description: Déterminer (une sur-approximation de) l'interval d'une expression.

        -suppose_var --> Pas encore défini
        Description: Déclarer une variable.

        -fresh --> Pas encore défini
        Description: Renvoit une variable fraiche dans l'environnement.

        -print_env --> Pas encore défini
        Description: Afficher l'environnement actuel (pour aider le déboguage).
        
        -defined --> Pas encore défini
        Description: Indique si une expression est bien définie (y) dans l'environnement, si elle n'est pas
            définie (n), ou si on ne sait pas (?).

        -interesting_values --> Pas encore défini 
        Description: Étant donné une variable x et une expression e qui dépend de cette variable, renvoit
            un tableau de valeur de x potentiellement intéressantes (par exemple des valeurs interdites
            ou des points d'annulation).	

        -proof_assistant --> Pas encore défini
        Description: Exécute des commandes comme si on les avait donné à l'assistant de preuve.
        
        -suppose
        Description: Supposer une propriété vraie dans l'environnement.

    -Gestion des erreurs
        -ok --> Pas encore défini
        Description: Pas d'erreur.
        code : 2.
        
        -parse_error --> Pas encore défini
        Description: Erreur de lexing/parsing.
        code : 1.1

        -type_error --> Pas encore défini
        Description: Erreur de typage.
        code : 1.2

        -already_defined_error --> Pas encore défini
        Description: Variable déjà définie.
        code : 1.3

        -already_initialised_error --> Pas encore défini
        Description: Variable déjà initialisée.
        code : 1.4

        -inconsistent_error --> Pas encore défini
        Description: Erreur inconsistante.  
        code : 1.5

        -unknown_error --> Pas encore défini
        Description: Erreur inconnue.
        code : 1.9

        -protect --> Pas encore défini
        Description: Protège du code pour le faire renvoyer une erreur propre en cas de problème interne.

        -Autres
        -parse_f --> Pas encore défini
        Description: Lit une chaine de caractère JavaScript. 

        -parse_expr --> Pas encore défini
        Description: Convertit une chaine de caractères JavaScript en une expression.
        
        -parse_prop --> Pas encore défini
        Description: Convertit une chaine de caractères JavaScript en une propriété.

        -parse_commands --> Pas encore défini
        Description: Lit une suite de commande dans une chaine de caractères JavaScript.

13 mai 2024

    Faire des tests avec le repertoire decris lors de la derniere réunion et le tableau de variation pour compléter l'API. 
    Mais il y a quand même des fonctions qui manquent: 
    - interesting_values()
    - define_new_function()
    - replace()
    A voir si on peu pas en rajouter d'autre ou a en modifier

4 juin 2024

    A faire :
    - Rédaction du rapport et de la documentation interne
    - Programmer un vérfieur d'erreurs pour le tableau
        .ordre croissant pour les valeurs de x
        .erreur de syntaxe
        .relation des valeurs de x avec la fonction
        .est-ce que la fonction est définie ?
        .cohérence signes de la dérivée et variations de la fonction
        .l'entrée des fonctions
    - Faire correspondre les commandes dans la zone textuelle
    (Il faut que ça marche !)
        .traiter les fonctions une par une

12 juin 2024

    ** A faire ** 
    Uniformiser le code (il faut qu’on ait une même convention) 
    → Les retours dans les fonctions doivent être des tableaux (succès, échec). 

    Gestion des erreurs 
    → Gérer toutes les erreurs susceptibles de survenir (y a-t-il un cas où ça pourrait ne pas renvoyer ce qu’il faut ?) 

    Modifier la documentation interne 
    → Quel est réellement le but?
    → Comment insérer la documentation de l’API (expliquer qu’on n‘a pas développé l’API, c’est comme un module mis à disposition pour nous.)?
    → Dans les fonctions 
    Bien distinguer quand ça retourne une valeur (retour) et quand il y a seulement un changement de comportement (effet). 

    Autres 
        → Corriger la partie textuelle (si fonction saisie n’existe pas)
        → Affichage des erreurs du tableau (pas nécessairement à côté)
        → Réflexion sur la sauvegarde du tableau de variation : faut il créer un objet qui permet de sauvegarder le tableau de variation et ces modifications? faut il créer un objet qui permet de sauvegarder les verification et les validations faite? faut i lun objet pour sauvegarder les deux a la fois? ou faut il un objet qui permet de tout sauvegarer a la fois mais aussi qui permet de sauvegarder l’enviroonement actuel?


## Rapports des avancées en temps plein hebdomadaire et/ou bihebdomadaire

24 mai 2024

    *Maquette*
    **STRUCTURE DE BASE**
    Au cours de ces semaines, nous nous sommes énormément penchés sur la maquette. Nous avons passé beaucoup d'heures à réfléchir pour que notre tableau de variation soit le plus ergonomique possible, d'un point de vue utilisation, mais aussi développement (cf : photos de maquettes). Nous avons réfléchi aux interactions que l'utilisateur pourrait avoir en parallèle de la structure interne d'un point de vue du développement. C'est-à-dire, allier ce que l'utilisateur voudra et ce que nous pouvons développer. Cela nous a demandé une bonne dose de réflexion, mais nous avons abouti à une belle maquette.
    L'idée nous est venue de créer un tableau (après tout, c'est pour cela qu'on appelle ça un tableau de variation.). La structure de base comprend 3 lignes et 6 colonnes. Pour ce qui est des lignes, la première est pour les valeurs de x, une pour les signes de la dérivée, et la dernière pour les variations de la fonction. Pour ce qui est des colonnes, nous en avons fait 4 différentes : La première comprenant le nom de la variable et des fonctions, la seconde pour les deux bornes ayant seulement la case du haut remplie avec la valeur de la borne, une pour chaque valeur de x (dans la première case la valeur de x, dans la suivante un choix pour valeur interdite (VI) Ou une valeur nulle, et dans la dernière rien). La dernière colonne est pour l'ajout de valeurs (elle se trouve entre deux colonnes valeurs.). Dans la case la plus haute, elle comprend un bouton permettant d'ajouter une colonne valeur et une colonne ajout de valeur successivement. Dans la case juste en dessous, un choix pour savoir si la dérivée au sein de l'intervalle est négative ou positive et dans la dernière, un choix permettant d'indiquer si la fonction est croissante ou décroissante sur ce même intervalle.
    **STRUCTURE AVANCEE**
    Nous avons pensé à l'ajout de lignes. Ces dernières s'inséreront après la première ligne. Elles permettent à l'utilisateur d'ajouter des "sous" fonctions afin de décomposer la fonction principale pour faciliter ses calculs et de remplir le tableau plus facilement. Sur chaque ligne ajoutée, elles seront identiques à la ligne comprenant la dérivée de la fonction principale à un détail près : l'ajout du choix "valeur pas intéressante" en plus des choix VI et nulle. Cet ajout permet à l'utilisateur de ne pas faire un choix sur cette valeur entre les deux déjà existants, car cette valeur peut dépendre d'une autre sous-fonction.
    Nous avons aussi pensé à la concaténation de cellules lorsque la valeur n'est pas intéressante, mais nous avons trouvé cela très compliqué à développer à cause de la prise en compte du nombre de cellules a posteriori et de l'ajout de valeurs. Nous avons donc décidé de faire cela en fin de projet si le temps nous le permet.
    En plus d'ajouter des valeurs grâce à un simple clic, il est possible de supprimer une valeur en un simple clic. Cela peut être fait lors du survol de la cellule où se trouve la valeur, un choix se fait entre "changer" ou "supprimer".


    *Prototype*
    Pour ce qui est du développement de la maquette, nous avons commencé par la développer avec l'outil Figma, afin d'être rapides pour la présenter à des enseignants et de faire une pseudo interaction avec notre prototype. Mais nous nous sommes aperçus au bout d'une journée que cet outil est beaucoup plus compliqué que nous ne le pensions, surtout pour nos besoins. Alors, nous avons décidé de réaliser le développement en HTML, JS et CSS afin d'avoir un prototype semi-dynamique.

    **STRUCTURE DE BASE**
    ***NOMS***
    Au-dessus du tableau, nous avons ajouté plusieurs zones de texte successives qui ressemblent à ce schéma :
    __ ( __ ) = ____
    (avec "___" qui représente une zone de texte). Cette structure permet à l'utilisateur de choisir le nom de sa fonction dans la première zone de texte, le nom de sa variable dans la seconde zone de texte, et l'expression de sa fonction dans la troisième zone de texte.
    L'utilisateur aura aussi besoin de définir la dérivée de cette fonction, mais le nom de la fonction est le même que celui qu'il a choisi précédemment et aussi le nom de la variable, qui sera changé dynamiquement. C'est ainsi que nous allons proposer à l'utilisateur de choisir uniquement l'expression de la dérivée (la partie de la dérivée n'est pas encore développée mais sera faite prochainement). Par contre, dans le tableau de variation, dans la première colonne, le nom de la fonction et de la variable change dynamiquement et si l'utilisateur ne fait pas de choix, alors ce sera, par défaut, "f" pour le nom de la fonction et "x" pour le nom de la variable.
    ***BOUTONS***
    Lors de la conception de notre maquette, nous avons vu que pour le fonctionnement de notre tableau, nous avons besoin de 4 types de boutons différents : des boutons pour ajouter des valeurs, des boutons pour indiquer la variation de la fonction entre deux valeurs, des boutons pour afficher le signe de la dérivée sur un intervalle, et enfin des boutons pour savoir si la valeur ajoutée est interdite, inutile ou égale à zéro sur une valeur donnée à la première ligne.
    Pour les différents boutons (sauf celui pour ajouter une valeur), nous avons décidé qu'ils ne soient pas cliquables, mais nous avons privilégié le fait que lorsque l'on passe la souris dessus, un menu déroulant s'affiche afin de présenter les différentes solutions que le bouton peut avoir. Par exemple, pour le signe de la dérivée, nous proposons soit négatif, soit positif, qui se retranscrivent respectivement par "-" et "+". Ce choix de passage de la souris pour l'affichage de propositions est dû à la volonté de réduire le nombre de clics et de rendre l'interaction plus rapide et instinctive.
    ***VALEURS***
    Les valeurs dans le tableau de variation permettent de définir un intervalle. Pour changer une valeur, il suffit, comme pour les boutons, de passer la souris dessus et de sélectionner "changer" afin de modifier sa valeur. Les extrêmes du tableau de variation peuvent aussi être modifiés

    **GESTION LIGNES (nouvelles fonctions) ET COLONNES (nouvelles valeurs)**
    ***LIGNES***
    Au minimum, le tableau contient 3 lignes : la première avec les valeurs, la seconde avec les signes de la dérivée, et la troisième avec les variations de la fonction.

    Pour l'ajout de ligne intermédiaire (qui se place en seconde ligne), nous avons pensé récupérer la deuxième ligne existante et la copier juste en dessous (la deuxième ligne devenant troisième et la nouvelle devenant deuxième) avec le nom dans la première case qui change.

    L'ajout de ligne se fait par un bouton que nous n'avons pas encore réussi à placer.

    Lorsque l'on ajoute des lignes, l'utilisateur pourra ajouter l'expression de la fonction directement dans la première case de la ligne ou sinon, il pourra nommer son expression avec une fonction par le même principe que la fonction de base (cf : NOMS).

    Petit détail qui a son importance : le bouton qui définit l'"état" de la valeur dans la ligne f'(x) a comme choix uniquement VI ou 0, et pas "pas intéressé", car cette ligne cumule toutes les valeurs dans les précédentes afin d'en faire un résultat final. Ainsi, si une valeur était "pas intéressante" dans cette ligne, alors elle n'aurait rien à faire dans ce tableau. C'est pour cela que ce choix n'est pas dans cette ligne, mais l'est dans les autres.
    ***COLONNES***
    Au minimum, le tableau contient 4 colonnes : la première avec le nom de la variable et des fonctions, la seconde avec la borne inférieure, la suivante avec le bouton ajout de valeur, et la dernière avec la borne supérieure.

    L'ajout de colonnes permet d'ajouter une nouvelle valeur que l'utilisateur pourra modifier (cf : VALEURS). Si à un moment l'utilisateur se rend compte qu'il n'a pas besoin de cette valeur ou s'il a ajouté une valeur en trop, alors il pourra supprimer cette valeur. Il pourra le faire en survolant la valeur et un menu déroulant apparaîtra avec le choix de "changer" et "supprimer". S'il choisit "supprimer", alors la colonne où se situe la valeur disparaît, ainsi que la colonne juste à sa droite (colonne ajout de valeur), car sinon, deux colonnes ajout de valeur seraient côte à côte, ce qui n'a pas d'intérêt.

31 mai 2024

    Cette semaine, nous avons fini les derniers détails de la maquette afin qu'elle soit utilisable. Nous avons prévu de mettre en place d'autres modalités importante, mais il nous reste peu de temps. Les voici :
    - donner un nom aux sous-fonctions
    - La comparaison de variables ne se fait que deux à deux successivement. On pourrait comparer les bornes entre elles et puis regarder ce qui ne va pas à l'intérieur.
    - Dans la première ligne, on peut mettre uniquement des chiffres, mais pas d'inconnues. Il faudra vérifier si elles ont été posées.
    - Peut-on supprimer toutes les valeurs pour ne laisser que les bornes ?
    - Au niveau des valeurs, au lieu de cliquer sur "changer", rendre la cellule "contenteditable" afin de simplement cliquer sur la cellule pour la changer.
    - Lorsqu'une cellule de texte au sein du tableau est vide, celle-ci "disparaît" et n'est plus utilisable. Il faudrait que ceci ne soit pas possible.

    La maquette du tableau de variation étant terminée, nous avons fait une nouvelle vue divisée en quatre cases et nous avons mis le tableau de variation dans l'une d'elles, pour que cela ressemble à la maquette du faux coq. Nous avons alors commencé à y implémenter l'API. Pour que l'utilisateur vérifie si ce qu'il a fait dans le tableau de variation est juste ou non, il doit appuyer sur le bouton "?".

    Dans un premier temps, nous avons implémenté la fonction compare_values() qui permet de comparer deux valeurs entre elles. Pour le moment, nous l'avons implémentée pour la première ligne (ligne des valeurs) afin de savoir si les valeurs ajoutées sont dans l'ordre croissant ou non.


07 juin 2024

    Lors de ces dernières semaines, nous nous sommes penchés sur l'aboutissement du prototype. Nous avons également défini ses limites et les perspectives au vu du temps qu'il nous reste avant la fin. Nous avons mis en relation l'interface graphique et l'API.
    Lien entre interface et API

    Vérification du tableau de variation

    Notre prototype peut désormais valider l'expression de la fonction, de la dérivée et des sous-fonctions. Il peut aussi vérifier si la dérivée est correcte et enfin indiquer si les valeurs dans la première colonne sont dans un ordre croissant ou non. Ceci nous a pris du temps en l'absence de nos tuteurs et à cause de la compréhension exacte de l'objet environnement et de son utilisation.

    Nous avons fait le choix de proposer deux modes de vérifications. Le premier permet à l'utilisateur de valider et de vérifier en un clic tout son tableau de variation. De plus, en cas d'erreur, la vérification s'arrête. Le second permet à l'utilisateur de vérifier un élément à la fois, dans l'ordre qu'il souhaite. Distinguer ces deux modes permet de laisser un libre arbitre à l'utilisateur afin de choisir ce qu'il souhaite vérifier tout en suivant son rythme.

    D'un point de vue interface, nous avons mis tous les retours des validations et des vérifications dans le quart en haut à droite, dans une zone de texte. Ces dernières sont affichées par lignes et dans l'ordre (i.e. la validation de l'expression de la fonction en premier, puis celle de la dérivée, ensuite la vérification de la dérivée et en dernier l'affichage des expressions des sous-fonctions s'il y en a des valides. Si pas de valides --> pas de message, si pas de sous-fonction --> message). Dans tous les cas, s'il y a une erreur concernant la fonction principale ou la dérivée, il y aura un message. Pour les erreurs concernant les valeurs de x et les expressions des sous-fonctions, des couleurs à l'emplacement où elles se trouvent seront affichées. Pour les sous-fonctions, c'est binaire : la couleur rouge indique que cela ne peut pas être lu en tant qu'expression, et en vert, cela peut être lu. Pour le cas des valeurs de x (il faut savoir que nous utilisons la fonction compare_values() du module tabvar qui permet de comparer les valeurs deux à deux et qui retourne le résultat de l'opération, soit <, >, = ou ? si la valeur ne peut pas être lue, alors elle retourne une erreur), nous partons du principe que la première valeur est une référence, donc toujours en vert (correcte). Si une valeur est inférieure à celle-ci, elle sera en rose, si une valeur est égale, alors en jaune, si une valeur ne peut pas être lue, alors en rouge et celle d'après aussi (à cause de la comparaison deux à deux), et si elle est supérieure, alors en vert.

    Partie textuelle et aide

    Nous souhaitons permettre à l'utilisateur de pouvoir accéder aux commandes du module tabvar pour la vérification des éléments du tableau. Cette zone n’est pas en lien direct avec le tableau de variation (i.e. les données du tableau ne sont pas reprises automatiquement dans ces commandes). Les fonctions seront saisies depuis une zone de texte (<textarea>). Voilà comment nous souhaitons procéder :

        Faire en sorte que les noms des commandes entrées deviennent des noms de fonction contenant ou pas des paramètres.
        Tout faire concorder avec les fonctions existantes dans 'tabvar'.
        Stocker tous les noms des fonctions de tabvar dans une constante (tabvarmethods1).
        Si la chaîne écrite dans le <textarea> correspond à un élément de cette constante, alors appeler la fonction correspondante dans 'tabvar'.
        Spécifier les fonctions ayant des paramètres avec nom_fonction(...param).

    /!\ La zone “Partie textuelle” est fonctionnelle mais des corrections sont à apporter au niveau de la gestion de la saisie et des retours. On obtient des retours spécifiques aux fonctions dans le module tabvar, mais ce sont quasiment tous des retours d’erreurs (problèmes concernant le paramètre de l’environnement).

    Quelque défauts du projet

        Le nom des fonctions ajoutées dépend du nombre de lignes du tableau. Donc, si le tableau contient 4 lignes, le nom de la nouvelle fonction sera "h". Ainsi, si on a le tableau de base et qu'on ajoute 2 fonctions, puis qu'on retire la fonction "g" et qu'on rajoute une nouvelle fonction, on se retrouve avec 2 fonctions nommées "h".
        tabvar.compare_values(environnement, "5×(x + x)", "10×x")
        → Array [2, "?"]



