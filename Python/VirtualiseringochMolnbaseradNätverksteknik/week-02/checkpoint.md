# Checkpoint – Labb 02A & 02B

Utdata av vxlan0 och MTU:
Kommando: `sudo ip netns exec vard-a ip -d link show vxlan0`

<img width="1918" height="215" alt="Screenshot From 2026-11-30 14-28-48" src="https://github.com/user-attachments/assets/9fd52aa3-cf64-4cc7-9bda-dd898d2dd4c1" />

Utdata av paketet i paketet och FDB:
Kommando: sudo ip netns exec vard-a tcpdump -i ul-a -nt -c 2 udp port 4789

<img width="1919" height="309" alt="Screenshot From 2026-11-30 14-28-26" src="https://github.com/user-attachments/assets/2382f95e-fb8a-496b-98b7-04ca075d3a2e" />

Mät gränsen:
Uträkning: Tunnelns MTU är 1450 byte. Minus 20 byte IPv4-huvud och 8 byte ICMP-huvud ger 1450 - 28 = 1422 byte nyttolast (-s 1422).

Utdata (-s 1422):
<img width="1917" height="281" alt="Screenshot From 2026-11-30 14-29-30" src="https://github.com/user-attachments/assets/3884d22f-d9ba-41e0-b03b-a721eeaee56d" />


Utan ICMP-besked och med MTU 1450
Utdata (med iptables DROP i vm-a):
<img width="1918" height="188" alt="Screenshot From 2026-11-30 14-27-36" src="https://github.com/user-attachments/assets/ace4f579-691e-4a35-996f-9541f84b86d1" />

Fångster från fråga 3:
<img width="1918" height="338" alt="Screenshot From 2026-11-30 14-30-20" src="https://github.com/user-attachments/assets/3107dc99-ff7b-4722-a80e-aa1d92a41cc3" />
