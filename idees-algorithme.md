# 2017-04-15
Rappelons le but de l’algorithme : étant donné une liste de courriers (adresse & type (lettre ou colis)), calculer un chemin optimal de distribution.

Rappelons les contraintes et difficultés :
* **(1)** nombre de facteurs variable ;
* **(2)** colis devant être livrés par un facteur en voiture ;
* **(3)** des rues à sens unique ou piétonnes ;
* **(4)** il faut optimiser la distance, le coût et le temps de distribution.

## Réflexions sur les contraintes
**(4)** a) La distance doit pouvoir être estimée en équivalent de temps de trajet et de coût en carburant pour le facteur motorisé. Autrement dit, les valeurs à optimiser sont coût et temps.

b) À présent, la question est de savoir si l’on peut estimer le temps en équivalent argent, dans le but de n’avoir qu’une variable à optimiser. Que veut-on dire par « optimiser le temps » ? Il s’agit de faire en sorte que la durée nécessaire à la distribution des courriers et au retour du ou des facteurs au centre de distribution soit minimale.