# 1
Svaret är 27, det ser vi i 'adressplan.txt' filen under GatewaySubnet, så står det 32 under 'alla' och '27' under tillgängliga

# 2
Svaret är INCOMPLETE, vilket man ser i filen 'kontoret-fore.txt' på rad 11 står det i slutet.

# 3
Svaret är 192.168.1.1, vilket vi ser i 'kontoret-efter.txt', på rad 2 står det bla bla bla via 192.168.1.1 vilket pekar på vägen den tar/vart den hoppar först.

# 4
Svaret är 200, det ser vi i 'regler-databas.txt'. Det står rad 6 att allt ska nekas av nätet som inte tillåts av regel 100 (databas - webb) vilket detta scenario inte tillhör.

# 5
Svaret är 0, det ser vi i 'routern-fore.txt' filen, i den står det att 0 packages captured och 0 packages received by filter vilket tyder på att 0 paket blivit mottagna/gått igenom förbindelsen.

# 6
Svaret är test, det ser vi i 'forslag-nya-nat.txt' filen då ip adressen står som 192.168.2.128/25 vilket är inom Borås, vilket gör att dem krockar med varandra.

# 7
Svaret är 1, det ser vi i 'peering.txt' filen, då webb är en eker så når bara navet ut dit, vilket är varför bara 1 av näten når ut dit.