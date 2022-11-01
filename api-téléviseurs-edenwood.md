# Api pour commander les téléviseurs edenwood
### L'api des téléviseurs edenwood
L'url de base est ``http://ip_du_téléviseur:56789``  
Vous devez remplacer *ip_du_téléviseur* par l'ip de votre téléviseur edenwood.  
Ensuite vous devez utiliser l'endpoint ``/apps/SmartCenter``.  
Si vous testez maintenant vous n'aurez pas de résultat. Pour commander le téléviseur, vous devrez donner un xml dans le body de votre requête. Le xml doit être constitué comme : ``<remote><key code='bouton'/></remote>``. Vous aurez à donner le code correspondant du bouton sur lequel vous voulez appuyer (la liste des codes est donnée ci dessous). Vous avez donc une requête adressée à ``http://ip_du_téléviseur:56789/apps/SmartCenter`` Avec un body tel que : ``<remote><key code='bouton'/></remote>``.  
### Liste des codes des boutons  
vol+ : 1016  
vol- : 1017  
mute : 1013  
1 : 1001  
2 : 1002  
3 : 1003  
4 : 1004  
5 : 1005  
6 : 1006  
7 : 1007  
8 : 1008  
9 : 1009  
0 : 1000  
ok : 1053  
back : 1010  
exit : 1037  
up : 1020  
down : 1019  
right : 1022  
left : 1021  
pause : 1049  
play : 1025  
p+ : 1032  
p- : 1033  
source : 1056  
epg : 1047  
on/off : 1012  
Tout les boutons ne figurent pas dans cette liste, j'ai consigné les principaux boutons. Le bouton on/off peut ne pas allumer votre téléviseur car celui ci se déconnecte du wifi quand il est éteint, par contre il éteindra votre téléviseur.  
### Exemple  
Si vous voulez augmenter le volume, vous ferez la requête vers ``http://ip_du_téléviseur:56789/apps/SmartCenter`` avec comme body : ``<remote><key code='1016'/></remote>``. Si tout se passe bien, vous recevrez une réponse vide.  
### Compatibilité  
Je n'ai testé ces codes que sur un seul téléviseur, mais en faisant des recherches je n'ai trouvé aucun autre code.