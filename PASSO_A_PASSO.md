# Passo a passo de instalação do GuardianPi

Este guia mostra como montar o GuardianPi do zero: qual arquivo criar, onde colocar e **por que** cada um é necessário. Ele segue a configuração descrita no Capítulo 4 do TCC.

> **Antes de começar:** este roteiro reúne a configuração do protótipo, mas não foi executado do início ao fim em um equipamento novo. Confira cada passo com os comandos de verificação indicados. Os passos com `sudo` alteram o sistema, então use um Raspberry Pi dedicado ao projeto.

---

## 0. O que você precisa

| Item | Para quê |
|---|---|
| Raspberry Pi 3 Model B (ou superior) com cartão microSD e fonte | Equipamento que fará o papel de roteador das redes protegidas |
| Adaptador USB-Ethernet | Cria a segunda porta de rede (`eth1`), usada pela rede cabeada protegida |
| Cabo de rede | Liga a porta Ethernet integrada (`eth0`) ao roteador principal da casa |
| *Hub*/*switch* (opcional) | Liga mais de um computador à rede cabeada protegida |
| Raspberry Pi OS (testado com Debian 13 "trixie") | Sistema operacional |

**Como as peças se ligam:**

```
Internet ── Roteador principal (rede dos adultos, 192.168.1.0/24)
                 │
               eth0
           [Raspberry Pi]
           │            │
         wlan0         eth1
   Wi-Fi protegido   Rede cabeada protegida
   192.168.10.0/24   192.168.11.0/24
```

**Por que assim:** a rede dos adultos continua no roteador principal e não depende do Pi. Se o Pi desligar, só as redes protegidas ficam sem Internet.

---

## 1. Preparar o sistema

1. Grave o Raspberry Pi OS no cartão microSD com o **Raspberry Pi Imager**. Nas opções avançadas, defina usuário, senha e habilite o SSH.
2. Ligue o Pi ao roteador principal pela `eth0` e acesse-o por SSH a partir de um computador da rede dos adultos.
3. Atualize o sistema e instale os pacotes:

   ```bash
   sudo apt update && sudo apt full-upgrade -y
   sudo apt install -y hostapd dnsmasq nftables
   ```

   **Por quê:** o **hostapd** transforma o Wi-Fi do Pi em ponto de acesso, o **Dnsmasq** distribui endereços por DHCP e o **nftables** é o firewall.

4. Confira se as interfaces aparecem, com o adaptador USB conectado:

   ```bash
   ip -br link
   ```

   Devem aparecer `eth0`, `eth1` e `wlan0`.

---

## 2. Endereços fixos das redes protegidas

### 2.1 Tirar `wlan0` e `eth1` do NetworkManager

**Arquivo:** `/etc/NetworkManager/conf.d/99-unmanaged-devices.conf` (no repositório: `etc/NetworkManager/conf.d/99-unmanaged-devices.conf`)

```bash
sudo nano /etc/NetworkManager/conf.d/99-unmanaged-devices.conf
```

Conteúdo:

```ini
[keyfile]
unmanaged-devices=interface-name:wlan0;interface-name:eth1
```

**Por quê:** o NetworkManager tenta configurar todas as interfaces sozinho. No protótipo, ele assumia a `wlan0` na inicialização, o endereço fixo se perdia e o Dnsmasq e o hostapd falhavam. Com este arquivo, o NetworkManager continua cuidando só da `eth0`, que recebe endereço do roteador principal.

### 2.2 Serviço que aplica os endereços fixos

**Arquivo:** `/etc/systemd/system/guardianpi-ip.service` (no repositório: `etc/systemd/system/guardianpi-ip.service`)

```bash
sudo nano /etc/systemd/system/guardianpi-ip.service
```

Cole o conteúdo do arquivo do repositório. Ele:

- apaga endereços antigos da `wlan0` e da `eth1`;
- define `192.168.10.1/24` na `wlan0` e `192.168.11.1/24` na `eth1`;
- roda **antes** do Dnsmasq e do hostapd (`Before=dnsmasq.service hostapd.service`).

**Por quê:** o Dnsmasq só sobe se a interface já tiver endereço. Um serviço do systemd garante essa ordem a cada inicialização. Comandos digitados à mão no terminal se perdem quando o Pi reinicia.

Ative o serviço:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now guardianpi-ip.service
ip -br addr show wlan0; ip -br addr show eth1
```

---

## 3. Ponto de acesso Wi-Fi (hostapd)

**Arquivo:** `/etc/hostapd/hostapd.conf` (no repositório: `etc/hostapd/hostapd.conf`)

```bash
sudo nano /etc/hostapd/hostapd.conf
```

Cole o conteúdo do repositório e **troque `TROQUE_ESTA_SENHA`** por uma senha forte, com 8 a 63 caracteres.

Principais linhas:

| Linha | Significado |
|---|---|
| `interface=wlan0` | Usa o Wi-Fi integrado |
| `ssid=Rede_GuardianPi` | Nome da rede (pode ser alterado) |
| `hw_mode=g`, `channel=7` | 2,4 GHz, a única faixa do chip do Pi 3 B |
| `wpa=2`, `wpa_key_mgmt=WPA-PSK`, `rsn_pairwise=CCMP` | Segurança WPA2 com senha |

**Por quê:** é a rede sem fio em que os aparelhos das crianças vão se conectar. Ela é separada do Wi-Fi dos adultos.

Ative o serviço. No Raspberry Pi OS ele costuma vir mascarado, então desmascare-o primeiro:

```bash
sudo systemctl unmask hostapd
sudo systemctl enable --now hostapd
systemctl status hostapd --no-pager
```

---

## 4. DHCP das redes protegidas (Dnsmasq)

**Arquivo:** `/etc/dnsmasq.conf` (no repositório: `etc/dnsmasq.conf`)

Guarde uma cópia do original e crie o novo arquivo:

```bash
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.original
sudo nano /etc/dnsmasq.conf
```

Principais linhas:

| Linha | Significado |
|---|---|
| `interface=wlan0` e `interface=eth1` | Atende só as redes protegidas, nunca a rede dos adultos |
| `dhcp-range=set:wlan_net,...` e `set:eth_net,...` | Faixas .2 a .20 de cada rede, com concessão de 24 h, cada uma com uma marca (*tag*) |
| `port=0` | **Desliga o DNS do Dnsmasq**, porque quem responde DNS na porta 53 é o AdGuard Home |
| `dhcp-option=tag:...,6,...` | Informa a cada rede o servidor DNS (o próprio Pi) |

**Por quê:** os dispositivos recebem sozinhos endereço, *gateway* e DNS, sem configuração manual. As marcas (`set:`/`tag:`) foram necessárias porque usar o nome da interface diretamente nessas linhas dava erro de sintaxe.

Valide e ative:

```bash
sudo dnsmasq --test
sudo systemctl enable --now dnsmasq
```

---

## 5. Encaminhamento de pacotes (sysctl)

**Arquivo:** `/etc/sysctl.d/98-rpi.conf` (no repositório: `etc/sysctl.d/98-rpi.conf`)

O arquivo já existe no Raspberry Pi OS. Acrescente apenas a linha:

```
net.ipv4.ip_forward=1
```

```bash
sudo nano /etc/sysctl.d/98-rpi.conf
sudo sysctl --system
sysctl net.ipv4.ip_forward   # deve mostrar = 1
```

**Por quê:** por padrão o Linux não repassa pacotes de uma interface para outra. Sem esta linha, os dispositivos das redes protegidas não chegam à Internet. Nesta versão do sistema não existe `/etc/sysctl.conf`, e os parâmetros ficam em arquivos dentro de `/etc/sysctl.d/`.

---

## 6. Firewall (nftables)

**Arquivo:** `/etc/nftables.conf` (no repositório: `etc/nftables.conf`)

```bash
sudo cp /etc/nftables.conf /etc/nftables.conf.original
sudo nano /etc/nftables.conf
```

Cole o conteúdo do repositório. O arquivo é comentado e faz o seguinte:

| Parte | O que faz | Por quê |
|---|---|---|
| `chain input` (política `drop`) | Só aceita DNS e DHCP vindos das redes protegidas, e administração (portas 22, 80 e 3000) só pela `eth0` | As crianças não conseguem acessar o painel nem o SSH do Pi |
| `chain forward` (política `drop`) | Bloqueia as redes protegidas → rede dos adultos e a porta 853; permite as redes protegidas → Internet | Isola as redes e dificulta o DNS criptografado (DoT) |
| `chain prerouting` (tabela `nat`) | Redireciona para o Pi qualquer DNS na porta 53 enviado a outro servidor | Quem configurar 8.8.8.8 à mão continua passando pelo filtro |
| `chain postrouting` (`masquerade`) | Tradução de endereços (NAT) na saída pela `eth0` | Os dispositivos protegidos navegam usando o endereço do Pi |
| `table ip6 filter` | Recusa novas conexões IPv6 ao próprio Pi, exceto ICMPv6 | Protege os serviços do Pi também por IPv6; o encaminhamento IPv6 fica desligado (`net.ipv6.conf.all.forwarding = 0`, padrão do sistema) |

Valide e ative:

```bash
sudo nft -c -f /etc/nftables.conf   # só verifica a sintaxe
sudo systemctl enable --now nftables
sudo nft list ruleset
```

> **Atenção:** se você estiver conectado por SSH, confirme que o acesso vem pela `eth0`. As regras só aceitam administração por essa interface.

---

## 7. Filtragem DNS (AdGuard Home)

1. Instale pelo script oficial ([repositório](https://github.com/AdguardTeam/AdGuardHome)):

   ```bash
   curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
   ```

   Ele fica instalado em `/opt/AdGuardHome`.

2. A partir de um computador da rede dos adultos, abra `http://<IP do Pi na eth0>:3000` e siga o assistente:
   - interface web: todas as interfaces, porta **80**;
   - servidor DNS: todas as interfaces, porta **53**;
   - crie o usuário e a senha do administrador.

3. No painel (`http://<IP do Pi na eth0>`), ajuste as opções de acordo com `adguardhome/AdGuardHome-trechos.yaml`:

   | Onde no painel | Valor | Por quê |
   |---|---|---|
   | Configurações → DNS → *Upstream* | `https://family.cloudflare-dns.com/dns-query` e `https://family.adguard-dns.com/dns-query`, modo **paralelo** | Servidores com filtro familiar, que bloqueiam conteúdo adulto |
   | Configurações → DNS → *Fallback* | `1.1.1.3` e `94.140.14.15` | Reserva, também com filtro familiar |
   | Configurações → DNS → *Bootstrap* | `9.9.9.10` e `149.112.112.10` | Resolvem os nomes dos servidores de *upstream* |
   | Configurações → DNS | Desativar IPv6 (AAAA) e habilitar DNSSEC | O Pi não encaminha IPv6, então os clientes não devem receber endereços IPv6 que não conseguiriam usar |
   | Filtros → Listas de bloqueio | **AdGuard DNS filter** ativa | Bloqueia domínios de anúncios e rastreadores |
   | Filtros → Regras personalizadas | Ex.: `\|\|dominio-a-bloquear.com^` | Bloqueia um domínio e todos os seus subdomínios |

4. Para bloquear um aparelho específico: **Clientes → Bloquear** no registro de consultas, ou cadastre o cliente em Configurações → Clientes.

**Por quê:** o AdGuard Home recebe todas as consultas DNS das redes protegidas, aplica as listas e regras locais, registra cada consulta (o registro é mantido por 90 dias) e encaminha o restante aos servidores com filtro familiar.

> Depois da configuração inicial, a porta 3000 deixa de ser necessária. Você pode retirar o `3000` da regra `iifname "eth0" tcp dport { 22, 3000, 80 } accept` no `nftables.conf`.

---

## 8. Reiniciar e testar

```bash
sudo reboot
```

Depois da reinicialização, confira:

| Teste | Como | Resultado esperado |
|---|---|---|
| Serviços ativos | `systemctl is-active guardianpi-ip hostapd dnsmasq nftables AdGuardHome` | `active` em todos |
| Rede Wi-Fi | Procure `Rede_GuardianPi` no celular | Conecta e recebe IP 192.168.10.x |
| Rede cabeada | Computador ligado à `eth1`: `ipconfig` (Windows) | IP 192.168.11.x, *gateway* e DNS 192.168.11.1 |
| Filtragem | `nslookup <domínio adulto conhecido>` em um cliente protegido | Resposta `0.0.0.0` ou endereço de bloqueio |
| Redirecionamento | `nslookup google.com 8.8.8.8` em um cliente protegido | A consulta aparece no registro do AdGuard Home |
| Isolamento | `ping` de um cliente protegido para um aparelho da rede dos adultos | Sem resposta |

---

## Onde cada arquivo fica (resumo)

| Repositório | Raspberry Pi | Função |
|---|---|---|
| `etc/NetworkManager/conf.d/99-unmanaged-devices.conf` | `/etc/NetworkManager/conf.d/` | NetworkManager não mexe em `wlan0` e `eth1` |
| `etc/systemd/system/guardianpi-ip.service` | `/etc/systemd/system/` | IPs fixos a cada inicialização |
| `etc/hostapd/hostapd.conf` | `/etc/hostapd/` | Wi-Fi protegido |
| `etc/dnsmasq.conf` | `/etc/` | DHCP das redes protegidas |
| `etc/sysctl.d/98-rpi.conf` | `/etc/sysctl.d/` | Encaminhamento de pacotes |
| `etc/nftables.conf` | `/etc/` | Firewall, NAT e redirecionamento do DNS |
| `adguardhome/AdGuardHome-trechos.yaml` | referência para o painel | Filtragem DNS |

## Limitações

O GuardianPi não alcança DNS sobre HTTPS, VPNs, dados móveis nem dispositivos ligados à rede dos adultos, e bloqueia apenas domínios inteiros. Veja a seção "Limitações conhecidas" do [README](README.md) e os Capítulos 4 e 5 do TCC.
