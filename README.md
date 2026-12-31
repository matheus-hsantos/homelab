# homelab

Meu laboratório de infraestrutura em casa: um notebook antigo transformado em servidor Linux, onde pratico administração de sistemas, redes e automação.

## Hardware

| Componente | Detalhe |
| --- | --- |
| Máquina | Notebook (uso como servidor, funcionando com a tampa fechada) |
| Processador | Intel Core i3-1115G4 (2 núcleos, 4 threads) |
| Memória | 4 GB de RAM |
| Armazenamento | HD WD Blue 1 TB, 5.400 rpm |
| Rede | Wi-Fi Intel AX201 e Ethernet Realtek |

## Sistema

- **Ubuntu Server 26.04.1 LTS**, sem interface gráfica
- Nome do servidor: `slinky`
- Acesso remoto por SSH a partir do meu PC

## Por que um servidor sem interface gráfica

O notebook rodava Kubuntu e ficava lento. Pensando no que poderia estar causando aqueles gargalos, cheguei à conclusão: os 4 GB de RAM, consumidos pelo ambiente gráfico KDE Plasma, e o HD de 5.400 rpm eram o que estava atrapalhando o desempenho do notebook. Com o Ubuntu Server, sem interface gráfica, o uso de memória em repouso caiu pra cerca de 10%.

## O que já foi feito

- [x] Gravação do pendrive de instalação (Rufus, partição GPT, modo UEFI)
- [x] Instalação do Ubuntu Server com LVM e OpenSSH
- [x] Configuração da rede Wi-Fi durante a instalação
- [x] Servidor funcionando com a tampa fechada (configuração do `systemd-logind`)
- [x] Acesso remoto por SSH
- [x] Atualização do sistema e ajuste de fuso horário
- [x] Login por chave SSH, sem senha
- [x] Uso do disco inteiro (`lvextend`)
- [x] Pasta compartilhada na rede (Samba)
- [x] Correção da latência do Wi-Fi (serviço do systemd que desliga a economia de energia)
- [x] IP fixo do servidor (reserva no roteador)
- [x] Firewall (`ufw`) com acesso liberado só para a rede de casa
- [x] DNS com bloqueio de anúncios (AdGuard Home), em teste no meu PC
- [x] Mapa da rede de casa

## Serviços

### Pasta compartilhada na rede (Samba)

Uma pasta do servidor acessível pelo Explorador de Arquivos do Windows, mapeada no meu PC como a unidade `Z:`. Uso para guardar arquivos grandes e liberar espaço no SSD do PC.

- Pasta no servidor: `/srv/compartilhado`, com o meu usuário como dono
- Acesso no Windows: `\\192.168.0.10\compartilhado`
- Autenticação com usuário e senha próprios do Samba

Configuração adicionada ao final de `/etc/samba/smb.conf` (com backup do arquivo original antes da alteração):

```ini
[compartilhado]
   path = /srv/compartilhado
   browseable = yes
   read only = no
   valid users = matheus
```

### IP fixo (reserva no roteador)

O roteador entrega IPs por DHCP com validade de 1 hora, e o IP de um aparelho pode mudar
(meu PC já passou de 192.168.0.6 para 192.168.0.9).
Como o `ssh slinky` e a pasta `Z:` dependem do IP do servidor, criei uma reserva no roteador:

| Aparelho | IP | Vinculado a |
| --- | --- | --- |
| slinky | 192.168.0.10 | MAC da placa Wi-Fi `wlo1` |

Testei reiniciando o servidor: ele voltou com o mesmo IP.

### Firewall (ufw)

Regra geral: bloquear tudo que chega e liberar tudo que sai. Exceções só para a rede de casa (192.168.0.0/24):

| Porta | Serviço |
| --- | --- |
| 22/tcp | SSH |
| 137,138/udp e 139,445/tcp | Samba |

Liberei o SSH **antes** de ligar o firewall e mantive uma sessão SSH aberta como reserva, para não ficar trancado fora do servidor.

**Problema:** depois de ligar o firewall, o `Z:` deu "Nome de usuário ou senha incorretos".
Essa mensagem mostrou que a conexão chegava ao Samba, então o firewall não era o culpado.
O Windows não tinha salvado as credenciais do Samba. Remapeei a unidade marcando "Lembrar minhas credenciais".

### Bloqueador de anúncios (AdGuard Home)

O AdGuard Home funciona como o DNS da rede: quando um aparelho pergunta o endereço de um
domínio de anúncio ou rastreamento, ele responde "não existe" (`0.0.0.0`). Os pedidos
permitidos são repassados ao Cloudflare de forma criptografada (DNS over HTTPS).

**Estado atual:** em teste só no meu PC. Depois de uma semana sem problemas, a ideia é
configurar o roteador para a casa toda, com o DNS da operadora como reserva.

**Instalação:** script oficial da AdGuard. Ele foi instalado em `/opt/AdGuardHome` como serviço do systemd.

## Problemas encontrados e soluções

**O Rufus não abria no Kubuntu.**
O Rufus é um programa de Windows. Gravei o pendrive pelo meu PC principal com Windows.

**Sem cabo de rede durante a instalação.**
Preferi fazer a conexão via Wi-Fi. Configurei pelo próprio instalador, que reconheceu a placa Intel AX201 sem drivers extras.

**Erro "Failed to execute shutdown binary" ao reiniciar.**
O sistema de instalação roda a partir do pendrive e não conseguiu concluir o desligamento. A instalação já estava completa, então apenas desliguei pelo botão, removi o pendrive e liguei de novo.

**O servidor suspendia ao fechar a tampa.**
Criei o arquivo `/etc/systemd/logind.conf.d/tampa.conf`:

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

Na primeira tentativa, escrevi `[login]` em minúsculo e o systemd ignorou o arquivo inteiro. O nome da seção diferencia maiúsculas de minúsculas.

**O instalador usou só cerca de 100 GB do disco de 1 TB.**
É o padrão com LVM. O restante fica livre no grupo de volumes. Estendi o volume lógico com o servidor ligado, sem formatar nada:

```bash
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

| | Antes | Depois |
| --- | --- | --- |
| Volume lógico (`lvs`) | 100 GB | 928 GB |
| Espaço livre no grupo (`vgs`) | 828 GB | 0 |
| Sistema de arquivos (`df -h`) | 98 GB | 914 GB |

**Esqueci que a passphrase tinha sido digitada diferente.**
Ao criar a chave SSH, a primeira tentativa de passphrase não bateu na confirmação, e a que valeu foi a da segunda tentativa. Depois de desativar o login por senha, a conexão pela chave falhou. Como eu tinha mantido a sessão antiga aberta, não fiquei trancado do lado de fora. Usei `ssh-keygen -y` para testar a passphrase sem conectar no servidor e consegui entrar.

**`ssh slinky` dava "Bad permissions".**
O arquivo `~/.ssh/config` no Windows herdava permissões de outro usuário do PC, e o SSH se recusa a usar arquivos que outros podem alterar. Resolvi com `icacls`, deixando o arquivo acessível só pelo meu usuário.

### Ping alto para o servidor (Wi-Fi em modo de economia)

**Sintoma:** o `ping` do PC para o servidor dava entre 34 e 78 ms, mais lento
que o ping para o Google (13 a 29 ms), mesmo com o servidor na mesma casa.

**Investigação:**
- `ip a` mostrou que o servidor está no Wi-Fi (placa `wlo1`).
- `iw dev wlo1 link` mostrou sinal bom (-45 dBm), então o problema não era distância.
- `iw dev wlo1 get power_save` mostrou `Power save: on`: a placa "cochilava"
  entre um pacote e outro para economizar energia.

**Teste:** desliguei a economia com `sudo iw dev wlo1 set power_save off`
e o ping caiu de **56 ms para 3 ms** de média.

**Solução permanente:** como essa configuração volta ao padrão no reboot, criei
um serviço do systemd que a desliga em todo boot:

```ini
# /etc/systemd/system/wifi-sem-economia.service
[Unit]
Description=Desliga a economia de energia do Wi-Fi
After=network-online.target
Wants=network-online.target

[Service]
Type=oneshot
ExecStart=/usr/sbin/iw dev wlo1 set power_save off

[Install]
WantedBy=multi-user.target
```

Ativei com `sudo systemctl daemon-reload` e `sudo systemctl enable wifi-sem-economia.service`,
reiniciei e confirmei `Power save: off` e `status=0/SUCCESS`.

#### Problema 1: porta 53 ocupada

O DNS usa a porta 53, que já era usada pelo `systemd-resolved`, o DNS interno do Ubuntu.
Descobri com `sudo ss -tulpn | grep ':53 '` e desliguei só a "escuta" dele:

```ini
# /etc/systemd/resolved.conf.d/adguardhome.conf
[Resolve]
DNSStubListener=no
```

O próprio servidor continua usando o DNS da operadora. Assim, se o AdGuard falhar, o servidor não fica sem DNS.

#### Firewall

| Porta | Uso |
| --- | --- |
| 53 (TCP e UDP) | DNS |
| 80/tcp | Painel web |

A porta 3000 (assistente de instalação) foi liberada só durante a configuração e depois fechada.

#### Problema 2: vazamento pelo IPv6

Configurei o DNS do PC para `192.168.0.10`, mas o `nslookup` mostrou que quem respondia
era o DNS **IPv6 da operadora**, que o Windows recebia automaticamente e usava primeiro.
Testando direto com `nslookup doubleclick.net 192.168.0.10`, o AdGuard bloqueava normalmente,
então o problema era só o Windows perguntar para o servidor errado.
Solução no PC: desligar o IPv6 na placa de rede. Na casa toda, isso vai precisar ser resolvido no roteador.

#### Resultado

- `nslookup doubleclick.net` responde `0.0.0.0`.
- No site do ge, os espaços de anúncio ficaram vazios, e o Query log mostrou os pedidos bloqueados
  (`securepubads.g.doubleclick.net`, `ads.rubiconproject.com`), além de rastreadores
  como `horizon-track.globo.com` e o Google Analytics.
- Limitação: o bloqueio por DNS não remove anúncios que vêm do mesmo domínio do conteúdo
  (YouTube, posts patrocinados de redes sociais).

#### Privacidade

O Query log mostra os sites que cada aparelho acessa. Antes de usar na casa toda,
vou avisar a família e reduzir o tempo de retenção dos logs.

### Servidor desligou e o PC ficou sem internet (dez/2026)

**Sintoma:** a internet da casa funcionava, mas no PC nenhum site abria.

**Causa:** o notebook do slinky foi desconectado da tomada, a bateria acabou e ele desligou. O PC estava configurado para usar apenas o slinky (192.168.0.10) como DNS, sem servidor alternativo. Sem o slinky, o PC não conseguia traduzir nomes de sites em endereços IP.

**Diagnóstico:**
- `ping 8.8.8.8` no slinky: internet funcionando
- `date`: relógio correto
- `systemctl status AdGuardHome`: serviço ativo, voltou sozinho ao religar o servidor
- `nslookup google.com 127.0.0.1`: AdGuard respondendo normalmente
- `ipconfig /all` no PC: apenas um servidor DNS configurado (192.168.0.10)

**Solução:** configurei o roteador (192.168.0.1) como servidor DNS alternativo no PC. Se o slinky ficar fora do ar, o Windows passa a usar o DNS da operadora automaticamente.

**Aprendizado:** todo serviço que a rede depende precisa de um plano B. Também observei no log do AdGuard (`journalctl`) uma queda rápida de rede no slinky, o que indica que o Wi-Fi é o ponto fraco do servidor; um cabo de rede seria a próxima melhoria.

## Mapa da rede de casa

```mermaid
flowchart TD
    Internet((Internet / operadora)) --- Roteador["Roteador ARRIS<br>192.168.0.1<br>DHCP: .2 a .254"]
    Roteador -- cabo --> PC["PC Windows<br>IP via DHCP"]
    Roteador -- Wi-Fi 2,4 GHz --> Slinky["slinky · Ubuntu Server<br>192.168.0.10 (reservado)<br>SSH · Samba · AdGuard"]
    Roteador -- Wi-Fi --> Outros["Celulares e outros aparelhos<br>IP via DHCP"]
    PC -. DNS .-> Slinky
```

## Estudos de rede

- [Cabeamento estruturado no Packet Tracer](estudos-redes/01-cabeamento-estruturado/)

## Próximos passos

- Rede: levar o AdGuard Home para a casa toda (DNS da operadora como reserva) e resolver o vazamento de DNS pelo IPv6 no roteador
- Automação: Docker, painel de monitoramento e alerta de disco cheio no Telegram
- Backups agendados
- Hardware: trocar o HD por um SSD e avaliar a expansão de memória
