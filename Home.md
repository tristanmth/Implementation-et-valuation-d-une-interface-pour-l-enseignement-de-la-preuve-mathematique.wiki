Bienvenue a l' Implementation-et-valuation-d-une-interface-pour-l-enseignement-de-la-preuve-mathematique wiki!

Rapports de reunions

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


            







	