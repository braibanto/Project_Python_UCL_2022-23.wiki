**ABSTRACT**

La théorie moderne du portefeuille développé par Markowitz (frontière efficiente) est un modèle d'allocations d'actifs visant à optimiser le couple rendement / risque d'un portefeuille boursier. Cette théorie permet de sélectionner des actifs dans une optique de diversification. Pour lui, le concept de diversification du portefeuille est à la base des choix d'investissements mais ce n'est pas suffisant, il faut optimiser cette diversification. Les actifs doivent être sélectionnés de manière globale en tenant compte des différentes corrélations entre leurs variations. L'objectif étant de réduire le risque au maximum pour un niveau de rendement donné. C'est le principe de la frontière efficiente.

Ce projet a pour but de d’utiliser les concepts abordés par cette théorie en proposant de déterminer la composition optimale d’un portefeuille d’actions.

Dans ce projet, nous proposons également d’utiliser la puissance des outils de calcul numériques tel que l’optimisation sous contraintes, la simulation de Monte Carlo et la simulation Random Walk afin d’obtenir des résultats statistiques plus robustes sur la composition optimum d’un portefeuille.


1.	Rapide Rappel sur la Théorie Moderne du portefeuille

La théorie moderne du portefeuille, développée par Harry Markowitz dans les années 1950, définit le processus de sélection de titres pour créer le portefeuille le plus efficient possible, c'est à dire qui possède la rentabilité maximum pour un niveau de risque minimum.
Le concept dediversification est à la base de la théorie. En effet, Markowitz pense que les différents titres composant un portefeuille ne peuvent être sélectionnés individuellement et doivent au contraire être choisi selon la corrélation de leurs variations à celles du reste des actifs du portefeuille. Ce mode de sélection permet de minimiser le risque pour un niveau de rendement choisi.
Analysons les différents composants du modèle :

Makowitz présuppose que les investisseurs sont rationnels et averses au risque et que le marché est efficient. Ainsi, les seuls éléments à prendre en compte sont le risque et le rendement des titres, car les investisseurs achèteront toujours l'actif qui présente un rendement optimal par rapport à son niveau de risque. Aucun investisseur purement rationnel n'achèterait en effet un actif A plus risqué qu'un actif B mais offrant un rendement inférieur. Dans le modèle, le rendement d'un portefeuille consistera en la somme des rendements des actifs qui le composent, pondérés par leur poids.

Pour n actifs, les variances et covariances sont repris dans une matrice que l’on appelle matrice de Variance-CoVariance.

Avec ces éléments en main, on peut tester différentes combinaisons d'actifs avec des pondérations diverses pour calculer le risque et la rentabilité espérée d'un portefeuille. La diversification par la sélection d'actifs plus ou moins corrélés permettra d'optimiser cette relation rendement/volatilité.


2.	Objectif de notre programme

Notre programme réalise les objectifs suivants :

* Acquisition des données sur les actifs : le programme construit un dataframe contenant toutes les informations de prix des actifs
* Calcul des rendements pour chaque actif et de la matrice de Variance/Covariance
* Calcul de l'allocation pour un portefeuille de rendement maximum (sur base du ratio de Sharp)
* Visualisation de la frontière d’efficacité (scatter plot)
* Calcul du portefeuille de risque minimum. 2 méthodes sont proposées : 

> * * simulation de Monte Carlo
> * * optimisation sous contrainte


* Simulation des prix des actifs (type Random Walk) sur une période de 252 jours et calcul des 2 portefeuilles optimum (Sharp Ratio Max et risque minimum)
