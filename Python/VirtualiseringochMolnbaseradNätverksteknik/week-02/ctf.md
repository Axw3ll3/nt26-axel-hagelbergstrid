# 1
Svaret är 110, då det står i 'tunnel-fangst.txt' IP ... och i slutet står det 'vni 110', vilket pekar på att ramarna har VNI 110.

# 2
Svaret är 1450, då det står i 'tunnel-stor-ping.txt' på rad 3 'From ... (mtu = 1450)' vilket tyder på att att beskedet är av mtu är 1450.

# 3
Svaret är 'vard-b', eftersom i 'tunnel-tyst.txt' står det på 'vard-a' att vxlan id är 110 och på 'vard-b' står det att vxlan är 120. Missmatchen av vxlan är vad som bidrar till pingen inte får svar.

# 4
Svaret är '127.0.0.1'. Det står i 'docker-portar.txt', på rad 4 står det 'docker ... --name lokal -p 127.0.0.1:8081:80'. -p står för port och sedan står IP (127.0.0.1) och sist port.

# 5
Svaret är '127.0.0.11'. Det hittar vi i 'docker-namn.txt', på rad 3 ser vi att vi pingar från n1 till n2 vilket betyder n2 är den som svarar (den vi letar efter). På rad 7 och neråt står det statistik för n2. Några rader längre ner (15) står det nameserver 127.0.0.11, vilket fortfarande tillhör statistiken för n2, vilket också pekar på vilken adress namnservern som svarade hade.

# 6
Svaret är 6. Det ser vi i 'vard-c-fangst.txt'. Vi ser statistiken längst ner där det står '6 packets captured' och '6 packets received by filter' vilket pekar på att värd C fick 6 paket.

# 7
Svaret är 8472. I 'tunnel-okand.txt' kollar vi på första raden ser vi att i slutet står det 'port 8472' vilket peklar på vilken port trafiken skickas till.