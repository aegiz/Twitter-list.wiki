# Lien ver la doc :

https://docs.google.com/document/d/1TBk5tUSIVYM1dcukVYTBt83LoD2CW_kOJKBGHwTjXTA/edit?usp=sharing


## TODO & incoming features
-  Mettre du style sur le tableau quand il n'y a pas de liste
-  Une jolie interface pour notre login
-  Une jolie interface pour notre loader
-  Au clic sur ... une rangée? : afficher (dans une popup?) plus d'informations sur l'utilisateur... Et pour cela utiliser la méthode : getTwitterInfos.get('/users/lookup?user_id=' + item.id)
-  Pouvoir nottamment unfollow un utilisateur et le supprimer par la même occasion des listes dans lesquelles il était.
-  [WIP] Ajouter une liste?
-  Mobile ?
-  Deconnexion de son espace

## Known bugs
-  Due to API rate limit there might be a chance that if the user follow more than 2800 people there will be an error
-  Due to API rate limit the user can only add 180people to list every 15min
