Il est possible de jouer de n’importe quel endroit de la planète.
Le compteur prend en compte par défaut le fuseau Europe/Paris.
Si vous êtes dans un fuseau horaire différent de celui de l’Europe centrale, il faut alors indiquer votre fuseau en mettant « timezone[Timezone] » où Timezone est à remplacer par votre fuseau (exemple : timezone[Asia/Tokyo]).
Pour éviter de remettre son fuseau à chacun de ses messages, il est préférable de le mettre dans sa signature (à moins que vous voyagiez très vite et deviez alors mettre un fuseau différent dans chacun de vos messages).
Si vous ne connaissez pas votre fuseau et que votre ordinateur est réglé pour afficher l’heure de la zone dans laquelle vous êtes, passez cette commande dans un terminal (sous GNU/Linux, bien sûr) :
`cat /etc/timezone`. Si votre ordinateur n’est pas réglé sur l’heure locale, vous pouvez rechercher dans la base à l’aide de la commande :
`cat /usr/share/zoneinfo/zone.tab`
ou bien en cherchant [sur Wikipedia](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List) et en privilégiant les zones au statut _Canonical_ plutôt que _Link_ ou _Link<sup>†</qup>_.


Si vous mettez plusieurs fois le fuseau (par exemple dans le message et dans la signature ou plusieurs fois dans le message ou dans la signature), le compteur le notera dans son log et prendra en compte le fuseau Europe/Paris.
Il en sera de même si vous mettez un fuseau erroné.