Relatório de Laboratório: EtherChannel entre Núcleo e Distribuição
Resumo

Neste laboratório, no Cisco Packet Tracer, substituí links únicos por grupos de links agregados (EtherChannel) na parte central da rede. O objetivo foi ganhar banda e tolerar a queda de um cabo sem derrubar a comunicação. Ao final, validei o funcionamento com testes de ping, tracert e a remoção de um cabo durante um ping contínuo.

Cenário

A rede tem um roteador de borda (R-BORDA-WAN, Cisco 1841), dois switches de núcleo (SW-NUCLEO-01 e 02), dois de distribuição (SW-DIST-01 e 02) e quatro de acesso (SW-ACESSO-01 a 04, modelo 2960-24TT). Nas pontas estão PC1 a PC4, Laptop1 a Laptop4 e o Server1. Só mexi nos núcleos e nas distribuições; os cabos entre distribuição e acesso continuam como trunks simples da Atividade 07.

Como funciona o que foi feito

Um EtherChannel junta vários cabos entre dois switches e os apresenta como uma única porta lógica, o port-channel. Isso resolve dois problemas ao mesmo tempo. O primeiro é o spanning tree: ele bloquearia os cabos extras de um par redundante, mas ao ver o grupo como um enlace só, não bloqueia nenhum, e a banda de todos é somada. O segundo é a resiliência: se um cabo do grupo falha, o tráfego segue pelos que sobraram, e só se perde a fração de banda daquele cabo.

Como as portas são Fast Ethernet (100 Mbps), quatro cabos entregam 400 Mbps e dois entregam 200 Mbps. Os valores de 4 Gbps e 2 Gbps do enunciado representam a capacidade planejada dos canais.

Usei channel-group <n> mode on, que forma o canal de maneira estática, sem protocolo de negociação. Por isso o comando precisa existir nos dois lados. Caso seja exigido LACP, a troca é por mode active nos dois extremos.

Plano de portas

Foram criados três canais:

Entre os núcleos (Po1, 4 cabos): Fa6/1, Fa7/1, Fa8/1 e Fa9/1 no SW-NUCLEO-01, ligados a Fa0/1, Fa6/1, Fa8/1 e Fa9/1 no SW-NUCLEO-02.
NUCLEO-01 com DIST-01 (Po2, 2 cabos): Fa1/1 e Fa2/1 no núcleo, Fa4/1 e Fa5/1 na distribuição.
NUCLEO-02 com DIST-02 (Po2, 2 cabos): Fa1/1 e Fa2/1 no núcleo, Fa4/1 e Fa5/1 na distribuição.

O número do grupo só tem significado dentro de cada switch, então os dois "Po2" dos núcleos são canais independentes, cada um fechando com seu par.

Ficaram de fora dos canais o Server1 (Fa5/1 do NUCLEO-01) e o roteador (Fa0/1 do NUCLEO-01 e Fa7/1 do NUCLEO-02). Todos os port-channels foram colocados em trunk permitindo apenas as VLANs 10 (ALUNOS) e 20 (VISITANTES).

Procedimento

Primeiro conferi qual cabo estava em qual porta, já que um grupo aplicado na porta errada não fecha:

show cdp neighbors

SW-NUCLEO-01

enable
configure terminal
interface range fastEthernet 6/1 , fastEthernet 7/1 , fastEthernet 8/1 , fastEthernet 9/1
 channel-group 1 mode on
 exit
interface range fastEthernet 1/1 , fastEthernet 2/1
 channel-group 2 mode on
 exit
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 exit
interface port-channel 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 end
copy running-config startup-config

SW-NUCLEO-02

enable
configure terminal
interface range fastEthernet 0/1 , fastEthernet 6/1 , fastEthernet 8/1 , fastEthernet 9/1
 channel-group 1 mode on
 exit
interface range fastEthernet 1/1 , fastEthernet 2/1
 channel-group 2 mode on
 exit
interface port-channel 1
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 exit
interface port-channel 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 end
copy running-config startup-config

SW-DIST-01 e SW-DIST-02 (mesma configuração nos dois)

enable
configure terminal
interface range fastEthernet 4/1 , fastEthernet 5/1
 channel-group 2 mode on
 exit
interface port-channel 2
 switchport mode trunk
 switchport trunk allowed vlan 10,20
 end
copy running-config startup-config

Configurei os quatro switches um logo após o outro, porque o modo on exige as duas pontas prontas. Depois esperei cerca de 1 minuto para o spanning tree estabilizar e os cabos ficarem verdes.

Verificação

Em cada switch de núcleo e distribuição rodei:

show etherchannel summary
show interfaces trunk

O esperado em cada um:

SW-NUCLEO-01 e SW-NUCLEO-02: Po1(SU) com 4 portas (P) e Po2(SU) com 2 portas (P); Po1 e Po2 em trunking com as VLANs 10 e 20.
SW-DIST-01 e SW-DIST-02: Po2(SU) com Fa4/1(P) e Fa5/1(P); Po2 em trunking com as VLANs 10 e 20.

Nas flags, S indica Layer 2, U indica em uso e P indica porta ativa no canal. O total de channel-groups in use deve ser 2 nos núcleos e 1 nas distribuições.

Testes

Todos feitos em Desktop > Command Prompt. O primeiro ping pode falhar por causa do ARP, então repeti antes de concluir algo.

Origem	Comando	Esperado
PC1	ping 192.168.10.4	Responde (mesma VLAN, lados opostos)
Laptop1	ping 192.168.20.4	Responde (mesma VLAN, lados opostos)
PC1	tracert 192.168.10.4	Um salto, por ser camada 2
PC1	ping 192.168.20.1	Falha, pois são VLANs diferentes

Teste de falha de cabo. Deixei ping -t 192.168.10.4 rodando no PC1 e apaguei um dos quatro cabos entre os núcleos. O esperado é perder um ou dois pacotes e voltar a responder pelos cabos restantes. Depois recoloquei o cabo nas mesmas portas, parei o ping com Ctrl+C e confirmei com show etherchannel summary que todas as portas voltaram para (P).

Problemas que podem aparecer
Flag SD ou porta (D): a outra ponta não foi configurada ou há modo/VLAN diferente entre as portas. Revisar o channel-group dos dois lados.
Flag (I): a porta não entrou no canal. Checar o número do grupo e o mode on nos dois extremos.
err-disabled: configuração inconsistente durante a montagem. Corrigir os dois lados e aplicar shutdown e no shutdown na porta.
Comando rejeitado: o modelo não suporta EtherChannel. Trocar por um 2960 ou 3560.
Canal formado sem trunk: faltou switchport mode trunk no port-channel. Reaplicar o bloco da interface.
