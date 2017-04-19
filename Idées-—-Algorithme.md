# 2017-04-15
Rappelons le but de l’algorithme : étant donné une liste de courriers (adresse & type (lettre ou colis)), calculer un chemin optimal de distribution.

Rappelons les contraintes et difficultés :
* **(1)** nombre de facteurs variable ;
* **(2)** colis devant être livrés par un facteur en voiture ;
* **(3)** des rues à sens unique ou piétonnes ;
* **(4)** il faut optimiser la distance, le coût et le temps de distribution, trois variables distinctes.

## Réflexions sur les contraintes
### (4) Réduction du nombre de variables à optimiser
La distance doit pouvoir être estimée en équivalent de temps de trajet et de coût en carburant pour le facteur motorisé. Autrement dit, les valeurs à optimiser sont coût et temps.

À présent, la question est de savoir si l’on peut estimer le temps en équivalent argent, dans le but de n’avoir qu’une variable à optimiser. Que veut-on dire par « optimiser le temps » ? Il s’agit de faire en sorte que la durée nécessaire à la distribution des courriers et au retour du ou des facteurs au centre de distribution soit minimale. Ceci dit, il se peut que pour deux instances du problème, on ait deux durées identiques, et deux coûts différents :

* Cas 1 : 1 lettre à coût a, distance d, 1 facteur --> temps t, coût a
* Cas 2 : 2 lettre à coûts a et b, toutes deux à distance d, 2 facteur --> temps t, coût a+b

On semble alors bloqué à un minimum de deux variables. Cependant, si l’on ne peut pas réduire le temps à un équivalent argent, peut-on réduire l’argent à un équivalent temps ?

On ferait alors :

```
tempsAMinimiser = tempsReelDistribution + equivTemps(cout)
cout = Σ(tempsParFacteur) × salaireHoraire + coutCarburant
equivTemps(cout) = cout/salaireHoraire = Σ(tempsParFacteur) + coutCarburant/salaireHoraire
```

Ce qui signifie qu’on cherche à minimiser la somme des **temps réel de la distribution**, **somme des temps de tous les facteurs**, **équivalent temps du carburant**. L’équivalent temps du carburant est calculé en €/(€/temps) = temps, donc la formule est homogène (dans la bonne unité).

# 2017-04-19
Après davantage de réfléxion, j’ai réalisé que la question de la réduction du nombre de variables à optimiser soulevait une question sémantique : on ne peut pas simplement tout convertir dans la même unité par des formules arbitraires, mais l’unité des variables impose une unité sémantique.

Dans notre problème, nous pensions devoir limiter distance, coût et durée. Pour trouver une unité sémantique, il nous faut comprendre quels aspects d’un même concept ils recouvrent. Ce concept, à mon avis, est la dépense effectuée par La Poste pour la distribution.

Si on tente de l’estimer en €, on aurait quelque chose comme :

```
coutTotal = cout(dureeTotale) + salaires + coutCarburant
```

Les salaires et coût du carburant sont simples à calculer (`durée × salaire horaire`, `distance/100 × L/100 × €/L`).