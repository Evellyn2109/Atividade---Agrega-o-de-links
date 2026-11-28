
# Atividade: Agregação de Links com EtherChannel

## 1. Visão da rede

| Nível | Dispositivos |
|---|---|
| Borda (saída WAN) | R-BORDA-WAN (Cisco 1841) |
| Núcleo | SW-NUCLEO-01 e SW-NUCLEO-02 |
| Distribuição | SW-DIST-01 e SW-DIST-02 |
| Acesso | SW-ACESSO-01 até SW-ACESSO-04 (Cisco 2960-24TT) |
| Equipamentos de usuário | PC1–PC4, Laptop1–Laptop4 e Server1 |

## 2. Conceitos envolvidos

**O que é EtherChannel.** É a técnica de unir diversos cabos entre dois switches em uma única interface lógica, o port-channel. Para o spanning tree, o conjunto é um enlace só, então nenhuma porta fica bloqueada e a banda de todas é aproveitada.

**Banda.** Com portas Fast Ethernet de 100 Mbps, quatro cabos dão 400 Mbps e dois dão 200 Mbps. Os "4 Gbps" e "2 Gbps" do enunciado são a capacidade projetada: quatro links entre os núcleos e dois links entre cada núcleo e sua distribuição.

**Tolerância a falhas.** Se um cabo do grupo for desligado, os demais continuam carregando o tráfego. O canal só perde a fração de banda correspondente àquele cabo.

**Modo `on`.** Cria o canal de forma fixa, sem protocolo de negociação, e por isso deve ser aplicado nas duas pontas. Se o professor exigir LACP, use `mode active` em ambos os lados.

## 3. O que deve ser feito

- Montar um canal de 4 portas entre os dois núcleos.
- Montar um canal de 2 portas entre cada núcleo e a distribuição correspondente.
- Deixar todos os port-channels em modo trunk, liberando apenas as VLANs 10 e 20.
- Comprovar a comunicação fim a fim e testar a redundância desligando um cabo.

## 4. Mapa de portas e canais

| Enlace | Portas utilizadas | Port-channel | Banda planejada |
|---|---|---|---|
| NUCLEO-01 ↔ NUCLEO-02 | NUCLEO-01: Fa6/1, Fa7/1, Fa8/1, Fa9/1; NUCLEO-02: Fa0/1, Fa6/1, Fa8/1, Fa9/1 | Po1 | 4 Gbps |
| NUCLEO-01 ↔ DIST-01 | NUCLEO-01: Fa1/1, Fa2/1; DIST-01: Fa4/1, Fa5/1 | Po2 | 2 Gbps |
| NUCLEO-02 ↔ DIST-02 | NUCLEO-02: Fa1/1, Fa2/1; DIST-02: Fa4/1, Fa5/1 | Po2 | 2 Gbps |

> O número do `channel-group` vale apenas dentro de cada switch. Assim, o Po2 do NUCLEO-01 e o Po2 do NUCLEO-02 são canais diferentes, e cada um só precisa fechar com o seu vizinho.

**Conexões que não fazem parte de canais:**
- Fa5/1 do NUCLEO-01 → Server1
- Fa0/1 do NUCLEO-01 e Fa7/1 do NUCLEO-02 → R-BORDA-WAN
- Distribuição → acesso: um cabo por ligação, em trunk comum (visto na Atividade 07)

**VLANs liberadas nos trunks:**

| ID | Nome |
|---|---|
| 10 | ALUNOS |
| 20 | VISITANTES |

## 5. Execução

### Etapa 1 – Conferir as ligações físicas
Antes de configurar, rode em cada switch de núcleo e de distribuição:

show cdp neighbors

Se o `channel-group` for aplicado em uma porta errada, o canal não se forma.

### Etapa 2 – Configurar o SW-NUCLEO-01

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

### Etapa 3 – Configurar o SW-NUCLEO-02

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

### Etapa 4 – Configurar SW-DIST-01 e SW-DIST-02 (blocos idênticos)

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

### Etapa 5 – Esperar a estabilização
Aplique as configurações nos quatro switches em sequência e sem demora, já que o modo `on` exige as duas pontas configuradas. Depois aguarde cerca de 1 minuto para o spanning tree convergir e os links ficarem verdes na topologia.

## 6. Referência rápida de comandos

| Comando | Para que serve |
|---|---|
| `interface range <portas>` | Configura várias portas de uma vez |
| `channel-group <n> mode on` | Inclui a porta no grupo n de modo estático |
| `interface port-channel <n>` | Acessa a interface lógica do canal |
| `switchport mode trunk` | Torna o port-channel um trunk |
| `switchport trunk allowed vlan 10,20` | Restringe o trunk às VLANs 10 e 20 |
| `show etherchannel summary` | Mostra canais, estado e portas membro |
| `show interfaces trunk` | Lista interfaces e port-channels em trunk |

## 7. Conferência

Execute nos quatro switches (núcleos e distribuições):

show etherchannel summary
show interfaces trunk

| Switch | Saída esperada do `summary` | Saída esperada do `trunk` |
|---|---|---|
| SW-NUCLEO-01 | Po1(SU) com 4 portas (P) e Po2(SU) com 2 portas (P) | Po1 e Po2 em trunking, VLANs 10 e 20 |
| SW-NUCLEO-02 | Po1(SU) com 4 portas (P) e Po2(SU) com 2 portas (P) | Po1 e Po2 em trunking, VLANs 10 e 20 |
| SW-DIST-01 | Po2(SU) com Fa4/1(P) e Fa5/1(P) | Po2 em trunking, VLANs 10 e 20 |
| SW-DIST-02 | Po2(SU) com Fa4/1(P) e Fa5/1(P) | Po2 em trunking, VLANs 10 e 20 |

Flags: S = Layer 2, U = em uso, P = porta ativa no canal. O campo *Number of channel-groups in use* deve mostrar 2 nos núcleos e 1 nas distribuições.

## 8. Solução de problemas

| O que aparece | Possível causa | O que fazer |
|---|---|---|
| Flag SD ou porta (D) | A outra ponta não foi configurada, ou há divergência de modo/VLAN entre as portas | Revisar o `channel-group` nas duas extremidades |
| Flag (I) | A porta não foi incorporada ao canal | Checar o número do grupo e o `mode on` nos dois lados |
| Porta em err-disabled | Configuração inconsistente durante a montagem | Dar `shutdown` e `no shutdown` na porta após corrigir os dois lados |
| Comando não aceito | O switch não suporta EtherChannel | Substituir por um 2960 ou 3560 |
| Canal ativo, mas sem trunk | Faltou `switchport mode trunk` no port-channel | Reaplicar o bloco da interface port-channel |

## 9. Testes de comunicação

Use *Desktop > Command Prompt* em cada máquina.

| Nº | De | Comando | Resultado esperado |
|---|---|---|---|
| 1 | PC1 | `ping 192.168.10.4` | Responde (mesma VLAN 10, lados opostos da rede) |
| 2 | Laptop1 | `ping 192.168.20.4` | Responde (mesma VLAN 20, lados opostos) |
| 3 | PC1 | `tracert 192.168.10.4` | Apenas um salto (camada 2) |
| 4 | PC1 | `ping 192.168.20.1` | Falha (VLANs distintas) |

O primeiro ping pode expirar por causa do ARP; tente de novo antes de concluir que há falha.

### Teste de redundância
1. No PC1, execute `ping -t 192.168.10.4` e mantenha em andamento.
2. Na topologia, exclua um cabo de qualquer canal (por exemplo, um dos quatro entre os núcleos).
3. O normal é perder 1 ou 2 pacotes e voltar a responder, pois o tráfego passa pelos cabos restantes.
4. Anote o resultado, recoloque o cabo nas mesmas portas e interrompa o ping com Ctrl+C.
5. Rode `show etherchannel summary` e confirme que todas as portas estão novamente em (P).

## 10. Lista de evidências a entregar

- [ ] `show etherchannel summary` dos quatro switches (núcleos e distribuições)
- [ ] `show interfaces trunk` dos quatro switches
- [ ] Captura da topologia com todos os cabos de núcleo e distribuição em verde
- [ ] Ping bem-sucedido entre dispositivos da mesma VLAN em lados opostos
- [ ] `tracert` mostrando um único salto
- [ ] Ping entre VLANs diferentes falhando
- [ ] `ping -t` com um cabo do canal removido, mostrando poucas perdas
- [ ] `show etherchannel summary` após reconectar o cabo
