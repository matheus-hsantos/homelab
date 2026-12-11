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

## Estudos de rede

- [Cabeamento estruturado no Packet Tracer](estudos-redes/01-cabeamento-estruturado/)

### IP fixo (reserva no roteador)

O roteador entrega IPs por DHCP com validade de 1 hora, e o IP de um aparelho pode mudar
(meu PC já passou de 192.168.0.6 para 192.168.0.9).
Como o `ssh slinky` e a pasta `Z:` dependem do IP do servidor, criei uma reserva no roteador:

| Aparelho | IP | MAC (placa `wlo1`) |
| --- | --- | --- |
| slinky | 192.168.0.10 | 14:85:7F:81:21:21 |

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

## Próximos passos

- Segurança: firewall (`ufw`)
- Redes: reservar o IP do servidor no roteador e montar um bloqueador de anúncios pra rede de casa
- Automação: Docker, monitoramento e backups agendados
- Hardware: trocar o HD por um SSD e avaliar a expansão de memória
