Welcome to the IA_LJC_CITM wiki!

This repository is a videogame project named "Disco Fever!" related with the main concepts and structures about artificial intelligence on videogames, done in Centre de la Imatge i Tecnologia Multimedia on the AI subject. The game will show a discotheque and the player will have to manage it, dealing with drunk people, avoiding fights between the crowd and selling alcohol (and drugs) at a good price.

_Type of agents_
* clients: the people that will pay to enter on your discotheque and to pay for a drink and dance. Some of them will pay for drugs too.
  * Punk: More likely to initiate fights and to jump queue.
  * Preppy: It consumes more alcohol and therefore, it needs to go to the toilet.
  * Latin lover: It loves dancing, dancing and dancing.
  * Hippie: The only goal is to get drugs! 
* security: Entity that will control possible fights between drunk and drugged people and will control the main entrance, avoiding people to jumping the queue.
* waiters: Serve drinks on the bar. When it is running out of alcohol, he/she fetch more to the store.
* drug dealer: He/She will stay on the toilets and will offer wonderful substances to the people that get in.
    
_List of Structures_

* Dance floor
* Bars
* Toilets
* Queue (Entrance)
* Storage
* Drug dealer

_Atomic Behaviours_
* Dance
* Ask for a drink: On the bar.
* Buy drugs   
* Drink
* Go to the toilet
* Puke
* Fight
* Wait on the queue
* Stop fights
* Kick out people from the disco

_Player influence to destabilize the ecosystem_

The player must find the balance between the people happiness (with alcohol, drugs, dancing on podiums) and not to overcome dangerous excitement levels. Waves must be paid (security) and the player may contract some better DJ's (best music) to rise happiness. Security personal might be sacked.

_Costs / Money sources_

People will pay to enter on the disco and for every drink that they will have. You can obtain some benefits from the drug dealer if you let him sell them on the toilets (Selling drugs will have its commission, depending on how you treat your drug dealer). But people will lose control more quickly and the popularity of the disco might drop off.

_TODOs_

* Add podiums.
