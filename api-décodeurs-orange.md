# Api pour commander les décodeurs orange
Certains d'entre vous utilisent peut être des applications pour commander leur décodeur depuis leur téléphone et se demandent comment créer sa propre télécommande. Ces applications utilisent toutes la même méthode : 
### L'api des décodeurs orange
L'url de base est : ``http://ip_du_décodeur:8080/``  
Vous devez remplacer *ip_du_décodeur* par l'adresse ip de votre décodeur tv d'orange  
Ensuite vous devez utiliser l'endpoint ``remoteControl/cmd``.  
Si vous testez maintenant vous aurez une erreur car vous n'avez pas fourni d'arguments.
Vous devez lui fournir les arguments : ``?operation=01`` vous n'aurez pas a modifier celui ci, ``&key=bouton`` vous aurez à donner le code correspondant du bouton (la liste des codes est disponible ci dessous), ``&mode=mode`` vous devrez modifier le code selon le type d'appui que vous souhaitez effectuer (les modes disponibles sont donnés ci dessous). Vous avez donc : ``http://ip_du_décodeur:8080/remoteControl/cmd?operation=01&key=*bouton*&mode=*mode*``.  
### Liste des codes des boutons
on: 116,  
0: 512,  
1: 513,  
2: 514,  
3: 515,  
4: 516,  
5: 517,  
6: 518,  
7: 519,  
8: 520,  
9: 521,  
ch+: 402,  
ch-: 403,  
vol+: 115,  
vol-: 114,  
mute: 113,  
up: 103,  
down: 108,  
left: 105,  
right: 106,  
ok: 352,  
back: 158,  
menu: 139,  
play: 164,  
rec: 167  
### Liste des modes disponibles  
0: envoi unique de la touche  
1: appui prolongé sur la touche  
2: relâcher la touche après appui sur la touche  
### Exemple  
Si vous voulez allumer votre décodeur vous ferez :  
``http://ip_du_décodeur:8080/remoteControl/cmd?operation=01&key=116&mode=1``. Si tout se passe bien vous aurez cette réponse :  
```
{
	"result": {
		"responseCode": "0",
		"message": "ok",
		"data": {}
	}
}
```
### Compatibilité
Je n'ai testé que sur un décodeur tv 4 mais ces codes sont normalement les mêmes sur tout les décodeurs orange. Faites moi savoir si ces codes ne sont pas les mêmes sur vos décodeurs, je mettrais l'article à jour.