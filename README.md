# Ubuntu Server como roteador com failover

Este guia transforma uma máquina com Ubuntu Server em um roteador completo, partindo de uma instalação limpa:

- **WAN principal por cabo**, com endereço recebido por DHCP
- **WAN de reserva por Wi-Fi** (opcional), usada automaticamente quando o cabo cai ou fica sem internet
- **LAN por cabo** em uma ou mais portas
- **LAN por Wi-Fi** (opcional), na mesma rede da LAN por cabo
- **Firewall e NAT** com nftables
- **DHCP e DNS** da LAN com dnsmasq

```
   WAN cabo (DHCP)            WAN Wi-Fi (DHCP, reserva)
   métrica 100                métrica 600
          \                      /
       ┌──────────────────────────────┐
       │        Ubuntu Server         │
       │  nftables: firewall + NAT    │
       │  dnsmasq:  DHCP + DNS        │
       │  wan-health: failover        │
       │                              │
       │  br0 = 192.168.50.1/24       │
       └──┬─────────┬─────────┬───────┘
          │         │         │
     porta LAN  porta LAN  AP Wi-Fi (hostapd)
          │
        switch / PCs / um AP externo
```

Todas as portas de LAN e o Wi-Fi da LAN ficam em uma ponte (`br0`). Para o servidor, é uma rede só: um DHCP, um firewall e uma regra de NAT.

## Índice

1. [Requisitos](#1-requisitos)
2. [Descubra as interfaces](#2-descubra-as-interfaces)
3. [Escolha as placas Wi-Fi](#3-escolha-as-placas-wi-fi)
4. [Instale os pacotes](#4-instale-os-pacotes)
5. [Preencha os nomes das interfaces](#5-preencha-os-nomes-das-interfaces)
6. [Netplan: WANs e ponte da LAN](#6-netplan-wans-e-ponte-da-lan)
7. [Encaminhamento de IP e país do Wi-Fi](#7-encaminhamento-de-ip-e-país-do-wi-fi)
8. [nftables: firewall e NAT](#8-nftables-firewall-e-nat)
9. [dnsmasq: DHCP e DNS](#9-dnsmasq-dhcp-e-dns)
10. [hostapd: Wi-Fi da LAN (opcional)](#10-hostapd-wi-fi-da-lan-opcional)
11. [Aplique a configuração](#11-aplique-a-configuração)
12. [Failover quando o cabo fica sem internet (opcional)](#12-failover-quando-o-cabo-fica-sem-internet-opcional)
13. [Teste](#13-teste)
14. [Verificação e problemas comuns](#14-verificação-e-problemas-comuns)

## Arquivos deste repositório

| Arquivo | Copie para |
|---|---|
| [`config/00-router.yaml`](config/00-router.yaml) | `/etc/netplan/00-router.yaml` |
| [`config/99-router.conf`](config/99-router.conf) | `/etc/sysctl.d/99-router.conf` |
| [`config/cfg80211.conf`](config/cfg80211.conf) | `/etc/modprobe.d/cfg80211.conf` |
| [`config/nftables.conf`](config/nftables.conf) | `/etc/nftables.conf` |
| [`config/dnsmasq.conf`](config/dnsmasq.conf) | `/etc/dnsmasq.conf` |
| [`config/hostapd.conf`](config/hostapd.conf) | `/etc/hostapd/hostapd.conf` |
| [`config/wan-health`](config/wan-health) | `/usr/local/sbin/wan-health` |
| [`config/wan-health.service`](config/wan-health.service) | `/etc/systemd/system/wan-health.service` |

Os arquivos usam marcadores (`WAN_CABO`, `WAN_WIFI`, `LAN_PORTA1`, `LAN_PORTA2`, `WIFI_AP`) no lugar dos nomes das interfaces. O [Passo 5](#5-preencha-os-nomes-das-interfaces) troca todos de uma vez.

---

## 1. Requisitos

- Ubuntu Server com netplan e systemd-networkd (o padrão do Ubuntu Server)
- **Uma porta Ethernet para a WAN** e **pelo menos uma porta Ethernet para a LAN**
- Opcional: **uma placa Wi-Fi para a WAN de reserva** (modo cliente)
- Opcional: **uma placa Wi-Fi que suporte modo AP** para o Wi-Fi da LAN. Ela precisa ser **diferente** da placa da WAN Wi-Fi (veja o [Passo 3](#3-escolha-as-placas-wi-fi)).
- Teclado e monitor no servidor: a rede é reiniciada no [Passo 11](#11-aplique-a-configuração)

## 2. Descubra as interfaces

```bash
ip -br link        # todas as interfaces
iw dev             # só as Wi-Fi, agrupadas por placa (phy#)
lspci -nnk | grep -iA3 -E "network|ethernet"   # placas PCI e seus drivers
lsusb              # dongles USB
```

Nomes típicos:

| Nome | Tipo |
|---|---|
| `eno1`, `enp2s0`, `enp1s0f0` | Ethernet (placa-mãe ou placa PCI) |
| `wlp3s0` | Wi-Fi PCI |
| `wlx` + MAC, ex.: `wlx90de8008bb29` | Wi-Fi USB |

Para descobrir qual porta Ethernet é qual, desconecte um cabo e rode `ip -br link` de novo: a porta desconectada mostra `NO-CARRIER` ou `DOWN`.

Anote:

| Marcador | O que é | Exemplo |
|---|---|---|
| `WAN_CABO` | Porta Ethernet ligada à rede externa | `eno1` |
| `LAN_PORTA1`, `LAN_PORTA2`, ... | Portas Ethernet da LAN | `enp1s0f0`, `enp1s0f1` |
| `WAN_WIFI` | Placa Wi-Fi que se conecta à rede de reserva | `wlp3s0` |
| `WIFI_AP` | Placa Wi-Fi que cria a rede da LAN | `wlx90de8008bb29` |

## 3. Escolha as placas Wi-Fi

Pule este passo se não for usar Wi-Fi.

**Cada placa tem um rádio**, e um rádio trabalha em um canal por vez. Por isso:

- Uma placa não consegue ser cliente da WAN Wi-Fi e AP da LAN de forma confiável. Use duas placas.
- Um AP feito com uma placa funciona em **2,4 GHz ou em 5 GHz**, não nos dois ao mesmo tempo.

Primeiro defina o país. Sem isso, o kernel usa regras mundiais restritivas e quase todo o 5 GHz aparece como proibido para AP em qualquer placa:

```bash
sudo apt install iw wireless-regdb
sudo iw reg set BR        # troque BR pelo código do seu país
```

Depois veja o que cada placa suporta:

```bash
ls -l /sys/class/ieee80211/*/device/driver     # qual phy é qual placa (pelo driver)
iw list | grep -A10 "Supported interface modes"
iw phy phy0 info | grep MHz                    # troque phy0 pela placa a avaliar
```

| No resultado | Significado |
|---|---|
| `* AP` em "Supported interface modes" | A placa pode ser AP. Sem isso, ela só serve para a WAN. |
| Canais `5180 MHz [36]` a `5240 MHz [48]` **sem** `(no IR)` ou `(disabled)` | A placa pode criar um AP de 5 GHz nesses canais |
| `(radar detection)` | Canal DFS. Evite para AP: os drivers Linux lidam mal com isso. |
| `(no IR)` | Proibido iniciar transmissão: não serve para AP nesse canal |

Dicas de escolha:

- **Placas Intel** são ótimas como cliente (WAN), mas o firmware não permite AP em 5 GHz. Use-as na WAN.
- **Bons chips para AP:** MediaTek MT7612U (`mt76x2u`) e MT7921AU (`mt7921u`), Atheros (`ath9k`, `ath10k`). Realtek com driver do kernel (`rtw88`) funciona, com algumas mensagens de erro ocasionais.
- **Evite** dongles que precisam de driver baixado do GitHub (`88XXau`, `8812au`): eles quebram em atualizações do kernel.
- **Alternativa sem placa:** um access point (ou roteador antigo em modo AP) ligado numa porta da LAN. Desligue o DHCP dele e dê a ele um IP fixo na LAN, fora da faixa do DHCP.

## 4. Instale os pacotes

Instale tudo enquanto a internet ainda funciona:

```bash
sudo apt update
sudo apt install nftables wpasupplicant hostapd dnsmasq iw wireless-regdb
```

Remova o que conflita com nftables, se estiver instalado:

```bash
sudo apt purge ufw iptables-persistent netfilter-persistent
```

O dnsmasq pode mostrar erro ao instalar. É esperado: ele inicia depois de configurado.

## 5. Preencha os nomes das interfaces

Clone o repositório no servidor e troque os marcadores pelos nomes anotados no Passo 2. **Edite a primeira linha** com os seus nomes:

```bash
git clone <URL-DESTE-REPOSITÓRIO> ubuntu-router
cd ubuntu-router/config

WAN_CABO=eno1; WAN_WIFI=wlp3s0; WIFI_AP=wlx90de8008bb29; LAN_PORTA1=enp1s0f0; LAN_PORTA2=enp1s0f1

sed -i -e "s/WAN_CABO/$WAN_CABO/g" -e "s/WAN_WIFI/$WAN_WIFI/g" -e "s/WIFI_AP/$WIFI_AP/g" \
       -e "s/LAN_PORTA1/$LAN_PORTA1/g" -e "s/LAN_PORTA2/$LAN_PORTA2/g" *
grep -nE "WAN_|LAN_PORTA|WIFI_AP" * || echo "Todos os marcadores foram trocados"
```

Ajustes que dependem do seu caso:

- **Mais ou menos portas de LAN:** em `00-router.yaml`, acrescente ou apague linhas `LAN_PORTAn` em `ethernets:` e na lista `interfaces:` de `br0`.
- **Sem WAN Wi-Fi:** apague o bloco `wifis:` de `00-router.yaml` e deixe `define WAN = { "<sua WAN cabo>" }` em `nftables.conf`. Não use `wan-health`.
- **Sem Wi-Fi na LAN:** não use `hostapd.conf`.

## 6. Netplan: WANs e ponte da LAN

Edite `config/00-router.yaml`:

- **WAN Wi-Fi:** troque `NOME_DA_REDE` e `SENHA_DA_REDE`. Para redes corporativas WPA2-Enterprise (usuário e senha), use o bloco `auth:` comentado no arquivo.
- **Faixa da LAN:** o padrão é `192.168.50.1/24`. Ela **não pode** coincidir com a rede de nenhuma WAN. Se mudar aqui, mude também `dhcp-range` em `dnsmasq.conf`.

Detalhes que importam:

| Linha | Por quê |
|---|---|
| `route-metric: 100` / `600` | A rota de menor métrica é usada. O cabo é preferido; o Wi-Fi assume quando o cabo perde o link. |
| `dhcp6-overrides` com a mesma métrica | O networkd recusa a configuração se IPv4 e IPv6 tiverem métricas diferentes na mesma interface. |
| `phase2-auth: MSCHAPV2` | Precisa estar em **maiúsculas**. Em minúsculas, o login falha com `Unsupported Phase2 EAP method 'mschapv2'`. |
| `ignore-carrier: true` em `br0` | Mantém o IP da LAN mesmo sem cabo ligado, para o dnsmasq sempre iniciar. |
| `optional: true` | A inicialização não espera por essas interfaces. |

A placa do AP (`WIFI_AP`) **não** entra no netplan: o hostapd a adiciona à ponte.

Instale o arquivo (o netplan exige permissão `600`) e confira a sintaxe, **sem aplicar**:

```bash
sudo mkdir -p /root/netplan-antigo
sudo mv /etc/netplan/*.yaml /root/netplan-antigo/
sudo install -m 600 00-router.yaml /etc/netplan/
sudo netplan get
```

Se o arquivo antigo era `50-cloud-init.yaml`, impeça o cloud-init de recriá-lo:

```bash
echo 'network: {config: disabled}' | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```

## 7. Encaminhamento de IP e país do Wi-Fi

```bash
sudo install -m 644 99-router.conf /etc/sysctl.d/
sudo install -m 644 cfg80211.conf /etc/modprobe.d/    # troque BR pelo seu país, se preciso
```

O primeiro deixa o Linux passar tráfego entre interfaces. O segundo define o país do Wi-Fi desde a inicialização.

## 8. nftables: firewall e NAT

```bash
sudo install -m 755 nftables.conf /etc/nftables.conf
sudo nft -c -f /etc/nftables.conf && echo "sintaxe OK"
```

O que as regras fazem:

| Parte | Efeito |
|---|---|
| `input`, política `drop` | O servidor aceita tudo da LAN, ping e respostas de DHCP nas WANs. O resto que chega pelas WANs é bloqueado, incluindo SSH. |
| `forward`, política `drop` | Passa tráfego LAN→LAN, LAN→WAN e as respostas. Nada entra da WAN sem ter sido pedido. |
| `nat` / `masquerade` | O tráfego da LAN sai com o IP da WAN em uso no momento. |
| `flush ruleset` | Apaga regras antigas (inclusive as do iptables) ao carregar. |

A tabela `inet filter` cobre IPv4 e IPv6. O NAT é só IPv4.

## 9. dnsmasq: DHCP e DNS

```bash
sudo install -m 644 dnsmasq.conf /etc/dnsmasq.conf
sudo dnsmasq --test
```

| Linha | Efeito |
|---|---|
| `interface=br0` + `bind-dynamic` | Atende só a LAN e não conflita com o systemd-resolved |
| `resolv-file=/run/systemd/resolve/resolv.conf` | Usa os DNS de qualquer WAN ativa, e acompanha o failover |
| `dhcp-range` | Endereços entregues aos clientes, com concessão de 24 h |
| `domain=lan` + `local=/lan/` | Os dispositivos se acham pelo nome, ex.: `ping notebook.lan` |

O gateway e o DNS entregues aos clientes são o IP de `br0`, automaticamente.

## 10. hostapd: Wi-Fi da LAN (opcional)

Edite `config/hostapd.conf`: `ssid`, `wpa_passphrase` (8 ou mais caracteres) e `country_code`. Para 2,4 GHz, use o bloco comentado no arquivo.

```bash
sudo install -m 600 hostapd.conf /etc/hostapd/hostapd.conf
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
```

O Ubuntu instala o hostapd mascarado (desativado); o `unmask` libera o serviço.

Canais recomendados em 5 GHz: **36** (com `vht_oper_centr_freq_seg0_idx=42`) ou **149** (com `vht_oper_centr_freq_seg0_idx=155`). Os dois usam 80 MHz e evitam canais com detecção de radar.

## 11. Aplique a configuração

Faça isto **no console do servidor**: a rede reinicia e sessões SSH caem.

```bash
sudo systemctl stop hostapd
sudo systemctl enable nftables
sudo systemctl restart nftables
sudo sysctl --system
sudo netplan apply
sudo systemctl restart dnsmasq
sudo systemctl start hostapd
```

A ordem importa: o hostapd sobe por último, depois que `br0` existe. Se algum passo der erro, a LAN fica sem internet até ele ser corrigido, porque o firewall novo já está carregado.

Confira:

```bash
ip -br addr        # WANs com IP; br0 com 192.168.50.1
ip route           # uma rota "default" por WAN: métrica 100 (cabo) e 600 (Wi-Fi)
bridge link        # portas da LAN e o AP como membros de br0
systemctl status hostapd dnsmasq nftables --no-pager
```

## 12. Failover quando o cabo fica sem internet (opcional)

A métrica de rota já troca para o Wi-Fi quando o cabo **perde o link**. Se o cabo continua ligado mas a rede dele para de funcionar, a rota continua lá. O serviço `wan-health` cobre esse caso:

- A cada 10 s, pinga `1.1.1.1`, `8.8.8.8` e `9.9.9.9` **saindo só pelo cabo**
- Após 3 falhas seguidas (~30 s), cria uma rota padrão pelo Wi-Fi com métrica 50, que vence a do cabo
- Após 3 sucessos seguidos, remove essa rota e o tráfego volta para o cabo

```bash
sudo install -m 755 wan-health /usr/local/sbin/wan-health
sudo install -m 644 wan-health.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now wan-health
journalctl -u wan-health -n 5    # deve mostrar "Monitoring <cabo> (backup: <wifi>)"
```

Os ajustes (`INTERVAL`, `FAIL_LIMIT`, `OK_LIMIT`, `TARGETS`) ficam no topo do script. Depois de editar, rode `sudo systemctl restart wan-health`.

## 13. Teste

1. **LAN:** um PC no cabo e um celular no Wi-Fi recebem IP `192.168.50.x` e navegam.
2. **Queda do cabo:** com um cliente pingando `8.8.8.8`, desligue o cabo da WAN. `ip route | grep default` mostra só a rota do Wi-Fi, e o cliente volta a responder em poucos segundos. Religue o cabo.
3. **Cabo sem internet** (se usar `wan-health`): simule a falha bloqueando só o tráfego do próprio servidor pelo cabo. O tráfego da LAN não é afetado. Acompanhe o log em outro terminal com `journalctl -u wan-health -f`.

   ```bash
   sudo nft add rule inet filter output oifname "eno1" drop       # troque eno1 pela sua WAN cabo
   # ~30 s depois: "has no internet, switched to ..." e uma rota "metric 50"
   sudo systemctl restart nftables                                # remove a regra de teste
   # ~30 s depois: "has internet again, switched back to ..."
   ```

4. **Reinicialização:** `sudo reboot`, depois repita as verificações do Passo 11.

Conexões abertas durante uma troca de WAN caem e se reconectam. Isso é normal com NAT.

## 14. Verificação e problemas comuns

### Comandos úteis

```bash
ip route | grep default                           # qual WAN está em uso (menor métrica)
systemctl is-active hostapd dnsmasq nftables wan-health
journalctl -u netplan-wpa-<WAN_WIFI> -n 30        # login da WAN Wi-Fi
journalctl -u wan-health                          # histórico de trocas de WAN
journalctl -u dnsmasq -f                          # pedidos de DHCP ao vivo
cat /var/lib/misc/dnsmasq.leases                  # quem recebeu qual IP
journalctl -u hostapd -n 30                       # Wi-Fi da LAN
sudo nft list ruleset                             # regras carregadas
```

### Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `netplan apply` reclama de métricas de rota | `dhcp4-overrides` sem `dhcp6-overrides` igual | Adicione `dhcp6-overrides: route-metric:` com o mesmo valor |
| WAN Wi-Fi `DOWN`; log com `Unsupported Phase2 EAP method` | Método em minúsculas | `phase2-auth: MSCHAPV2`, depois `sudo netplan generate` e `sudo systemctl restart netplan-wpa-<WAN_WIFI>` |
| WAN Wi-Fi `DOWN`; log com `EAP-FAILURE` | Usuário ou senha errados | Confira; algumas redes exigem `usuario@dominio` |
| hostapd não inicia | Placa sem AP, canal proibido ou opção não suportada | `journalctl -u hostapd -n 30`; remova as linhas `ht_capab`/`vht_capab` ou use 2,4 GHz |
| hostapd `masked` | Padrão do Ubuntu | `sudo systemctl unmask hostapd` |
| Cliente não recebe IP | dnsmasq parado ou `br0` sem IP | `systemctl status dnsmasq`, `ip -br addr show br0` |
| Cliente tem IP mas não navega | Encaminhamento desligado ou NAT ausente | `sysctl net.ipv4.ip_forward` (deve ser 1), `sudo nft list ruleset` |
| `Failed to set DNS configuration: Link lo is loopback device` | Script do dnsmasq tentando registrar no systemd-resolved | Inofensivo |
| `rtw88...: error beacon valid` / `failed to download drv rsvd page` no console | Limitação do driver `rtw88` em modo AP via USB | Inofensivo se o Wi-Fi continua funcionando. Para tirar do console: `echo "kernel.printk = 3 4 1 3" \| sudo tee /etc/sysctl.d/20-quiet-printk.conf && sudo sysctl --system` |
| O roteador fica preso no Wi-Fi | Rota de métrica 50 sobrando | `sudo systemctl restart wan-health` (ela é removida ao iniciar) |
