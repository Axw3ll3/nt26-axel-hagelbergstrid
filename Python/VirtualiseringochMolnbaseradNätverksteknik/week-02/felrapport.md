## Felrapport

## Observation

Vid kontrollen i steg 3 svarar den vanliga pingen (sudo ip netns exec vm-a ping -c 2 -W 1 10.10.110.20), men pingen med DF-flagga och stor nyttolast (sudo ip netns exec vm-a ping -c 1 -W 1 -M do -s 1423 10.10.110.20) ger varken svar eller Frag needed-meddelande (tystnad).

## Hypotes

Eftersom vanlig ping fungerar är både underlay och VXLAN-tunneln uppe med matchande VNI, men Frag needed (ICMP Type 3, Code 4) blockeras eller tappas bort så att Path MTU Discovery stannar vid tystnad när paketen överstiger tunnelns MTU på 1450 byte.

## Test

Fråga 1–4 i steg 3 gav normala resultat (underlay svarar, länkar är uppe, trafik passerar tunneln och VNI 110 stämmer i båda ändar). Vid Fråga 5: Stämmer MTU? jämfördes maskinens MTU med tunnelns:

## Kommandon:

sudo ip netns exec vm-a ip link show eth0
sudo ip netns exec vard-a ip link show vxlan0


## Utdata

### Från vm-a (eth0):
3: eth0@if6: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DEFAULT group default qlen 1000

### Från vard-a (vxlan0):
4: vxlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue master br0 state UNKNOWN mode DEFAULT group default qlen 1000


Dessutom framgick vid kontroll av brandväggsregeln i vm-a (sudo ip netns exec vm-a iptables -S INPUT) att -A INPUT -p icmp --icmp-type fragmentation-needed -j DROP låg aktivt och kastade inkommande felbesked.

## Slutsats

Värden (vard-a) skickar Frag needed (mtu = 1450) när ett 1423-byte ICMP-paket med DF-flagga (totalt större än 1450 byte med IP/ICMP-huvuden) ska inkapslas i VXLAN, men iptables-regeln i vm-a kastar ICMP fragmentation-needed-paketet. Samtidigt har eth0 i maskinerna MTU 1500 trots att VXLAN-tunneln bara klarar 1450 byte nyttolast.

## Åtgärd

MTU sätts till 1450 på eth0 i både vm-a och vm-b i stället för att enbart ta bort brandväggsregeln. Genom att sänka MTU på maskinernas gränssnitt till 1450 byte anpassar maskinerna själva sin paketstorlek i förväg så att Frag needed-meddelanden inte behövs för att undvika VXLAN-fragmentering eller tysta fel.

sudo ip netns exec vm-a ip link set eth0 mtu 1450
sudo ip netns exec vm-b ip link set eth0 mtu 1450


## Verifiering:
Båda kommandona från steg 3 kördes igen från vm-a:

sudo ip netns exec vm-a ping -c 2 -W 1 10.10.110.20 svarar med 0% packet loss.

sudo ip netns exec vm-a ping -c 1 -W 1 -M do -s 1423 10.10.110.20 returnerar nu ping: local error: message too long, mtu=1450 direkt från maskinen innan paketet skickas ut på nätet.

## Reflektion

MTU- och ICMP-felet var svårast att hitta eftersom grundläggande konnektivitet (vanlig ping) fungerade och tystnaden bara inträffade vid större paket med DF-flagga. När ett felbesked blockeras försvinner den tydliga ledtråden och symptomet liknar ett generellt paketbortfall tills man jämför MTU och kontrollerar ICMP-hanteringen. Om två saker hade ändrats samtidigt hade det varit omöjligt att avgöra vilken ändring som löste problemet eller om en ny felkälla införts.