## weighted_choices(list,weight):
Faire une choix random pondéré des items de `list` avec `weight` en tant que poids

il faut un array temporaire ayant les proba cumulé qui permettent ensuite de n'avoir qu'a généré un `float` compris entre 0 et 1.

> EXEMPLE:
> weighted_choices( ["A","B","C"] , [1,2,2] )
> 
> proba_list = [1,2,2] / (1+2+2) = [0.2 , 0.4, 0.4]
> cumul_proba_list = [0.2, 0.6, 1.0]
> 
> si p == 0.8 alors on a p("B")<p<p("C)
> 
> donc on retourne "C"
