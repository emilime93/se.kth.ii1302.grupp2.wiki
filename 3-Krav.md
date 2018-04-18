# Krav
## Användarkrav
* Användaren ska kunna gå in på en hemsida, och där ange en text som ska visas på skylten.
* Användaren ska kunna rensa skylten från meddelanden.
* Användaren ska på hemsidan kunna se den nuvarande texten på skärmen.
* Man ska kunna se texten på skärmen.
* Spara personliga meddelanden för snabbval.
* Användaren ska autentiseras för åtkomst till valda DigiBoards.
* Användaren kan ange en tidsgräns för hur länge meddelandet visas, innan det automatiskt tas bort.

## Icke-funktionella krav
* Displayen ska kunna kommunicera med kontrollenheten (en raspberry pi) trådlöst.
* Displayen ska slå på sin backlight när ett nytt meddelande angetts.
* När ett meddelande rensas ska displayen ska slå av sin backlight och modulen sättas i sleep mode.
* Meddelandet ska synas på displayen så gott som direkt, utan någon fördröjning som påverkar användarupplevelsen.
* Texten som anges ska vara max XX tecken lång.
* Kommunikationen måste vara pålitlig så att texten kommer fram exakt som den angavs.

***
![Functionalities for clients and spectator](https://github.com/emilime93/se.kth.ii1302.grupp2/blob/master/wiki-resources/DigiBoard-UseCase.jpg)