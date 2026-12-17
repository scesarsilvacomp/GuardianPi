# GuardianPi

Arquivos de configuração do **GuardianPi**, protótipo de *gateway* com filtragem DNS em Raspberry Pi para as redes domésticas de crianças e adolescentes.

Este repositório acompanha o Trabalho de Conclusão de Curso *GuardianPi: implementação e avaliação funcional de protótipo de gateway com filtragem DNS em Raspberry Pi para redes domésticas de crianças e adolescentes*, de Silvio César da Silva (Curso de Ciência da Computação, Centro Universitário de Formiga – UNIFOR/MG, 2026). Os arquivos são os mesmos dos Apêndices A a G do trabalho.

> **Aviso:** trata-se de um protótipo acadêmico, testado em uma única residência e com poucos dispositivos. Leia as limitações abaixo e o Capítulo 4 do trabalho antes de usar.

## Como funciona

O Raspberry Pi fica ligado ao roteador principal da casa e cria duas redes protegidas, separadas da rede dos adultos:

| Interface | Função | Rede |
|---|---|---|
| `eth0` (Ethernet integrada) | Conexão com o roteador principal (rede dos adultos) | 192.168.1.0/24 (DHCP do roteador) |
| `wlan0` (Wi-Fi integrado) | Rede sem fio protegida | 192.168.10.0/24 (Pi em 192.168.10.1) |
| `eth1` (adaptador USB-Ethernet) | Rede cabeada protegida | 192.168.11.0/24 (Pi em 192.168.11.1) |

As consultas DNS das redes protegidas são atendidas pelo AdGuard Home, que aplica listas de bloqueio e regras locais e encaminha as demais consultas a servidores com filtro familiar (Cloudflare for Families e AdGuard DNS Family). O nftables isola as redes protegidas da rede dos adultos, redireciona para o AdGuard Home o DNS dirigido a servidores externos e bloqueia a porta 853 (DNS sobre TLS).

## Arquivos

| Arquivo no repositório | Destino no Raspberry Pi | Função |
|---|---|---|
| `etc/systemd/system/guardianpi-ip.service` | `/etc/systemd/system/` | Aplica os IPs fixos da `wlan0` e da `eth1` antes do Dnsmasq e do hostapd |
| `etc/hostapd/hostapd.conf` | `/etc/hostapd/` | Ponto de acesso Wi-Fi (WPA2, 2,4 GHz, canal 7) |
| `etc/dnsmasq.conf` | `/etc/` | DHCP das duas redes protegidas (o DNS do Dnsmasq fica desligado) |
| `etc/NetworkManager/conf.d/99-unmanaged-devices.conf` | `/etc/NetworkManager/conf.d/` | Retira `wlan0` e `eth1` do controle do NetworkManager |
| `etc/sysctl.d/98-rpi.conf` | `/etc/sysctl.d/` | Habilita o encaminhamento de pacotes IPv4 |
| `etc/nftables.conf` | `/etc/` | Firewall, NAT e redirecionamento do DNS |
| `adguardhome/AdGuardHome-trechos.yaml` | (referência) | Trechos da configuração do AdGuard Home; **não é um arquivo completo** |

## Ambiente utilizado

- Raspberry Pi 3 Model B, com adaptador USB-Ethernet
- Raspberry Pi OS (Debian 13 "trixie")
- hostapd 2.10, Dnsmasq 2.91, AdGuard Home v0.107.80, nftables 1.1.3

## Instalação (resumo)

O guia completo, com o motivo de cada arquivo e os testes de verificação, está em [PASSO_A_PASSO.md](PASSO_A_PASSO.md). Os passos abaixo resumem o que está descrito no Capítulo 4 do trabalho. Eles não foram testados como um roteiro único em um equipamento novo, então podem ser necessários ajustes.

1. Instale os pacotes:
   ```bash
   sudo apt update
   sudo apt install hostapd dnsmasq nftables
   ```
2. Copie cada arquivo da pasta `etc/` para o destino indicado na tabela acima.
3. Em `/etc/hostapd/hostapd.conf`, troque `TROQUE_ESTA_SENHA` por uma senha forte.
4. Aplique os parâmetros do kernel:
   ```bash
   sudo sysctl --system
   ```
5. Habilite os serviços. Se o hostapd estiver mascarado, desmascare-o antes:
   ```bash
   sudo systemctl daemon-reload
   sudo systemctl unmask hostapd
   sudo systemctl enable guardianpi-ip.service hostapd dnsmasq nftables
   ```
6. Instale o AdGuard Home pelo script oficial ([repositório](https://github.com/AdguardTeam/AdGuardHome)):
   ```bash
   curl -s -S -L https://raw.githubusercontent.com/AdguardTeam/AdGuardHome/master/scripts/install.sh | sh -s -- -v
   ```
   Conclua a configuração inicial pelo navegador, a partir da rede principal, em `http://<IP do Pi na eth0>:3000`. Depois, ajuste as opções conforme `adguardhome/AdGuardHome-trechos.yaml`.
7. Reinicie o Raspberry Pi e confira se a rede `Rede_GuardianPi` aparece e se os dispositivos recebem endereço.

## Limitações conhecidas

- A filtragem atua sobre **nomes de domínio**. Não bloqueia páginas ou conteúdos dentro de um site permitido.
- Não alcança **DNS sobre HTTPS**, **VPNs** nem **dados móveis**.
- Não protege dispositivos que se conectam à **rede dos adultos**.
- O **IPv6** não é encaminhado pelo Pi, e o AdGuard Home não responde a consultas AAAA. Assim, as redes protegidas ficam sem IPv6 externo, mas não há uma segmentação IPv6 equivalente à do IPv4.
- Não há **controle por horário** nesta versão.
- A regra que libera a porta 3000 na `eth0` só é necessária na configuração inicial do AdGuard Home. Convém removê-la depois.
- O AdGuard Home guarda o registro de consultas por 90 dias. Esse registro pode conter dados pessoais das crianças (LGPD), então limite quem tem acesso ao painel.

Os detalhes e os resultados dos testes estão nos Capítulos 4 e 5 do trabalho.

## Licença

Distribuído sob a licença MIT. Veja o arquivo [LICENSE](LICENSE).
