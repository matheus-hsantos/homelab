# Comandos que aprendi

Minha cola pessoal de comandos Linux, com explicações escritas por mim conforme fui aprendendo.

## Navegação

| Comando | O que faz |
| --- | --- |
| `pwd` | Mostra em que diretório estou |
| `cd estudos` | Muda pro diretório estudos |
| `cd /etc` | Muda pro diretório etc |
| `cd ~` | Muda pro diretório pessoal |
| `ls -l` | Lista os arquivos detalhadamente de algum diretório |
| `ls -la` | Lista todos os arquivos detalhadamente de algum diretório, inclusive os ocultos |
| `tree ~` | Mostra todos os arquivos dentro do diretório ~ em formato de árvore |

**Caminho absoluto x relativo:** Caminho absoluto começa com '/' e é o endereço completo, a partir da raiz. O relativo não tem '/' e depende de onde estou 

## Arquivos e pastas

| Comando | O que faz |
| --- | --- |
| `mkdir estudos` | Cria o diretório estudos |
| `sudo mkdir -p /etc/systemd/logind.conf.d` | Dá autorização de administrador pra criar o logind.conf.d dentro dos diretórios /etc/systemd/ com a segurança do -p que cria o que não existir |
| `nano notas.txt` | Cria o arquivo, e se ele já existe, abre o editor pra alterar o conteúdo |
| `cat notas.txt` | Mostra o conteúdo de notas.txt |

**Atalhos do nano:**

| Atalho | O que faz |
| --- | --- |
| `Ctrl + O` | Salva a alteração, se combinado com Enter |
| `Ctrl + X` | Sai do nano |

## Permissões

| Comando | O que faz |
| --- | --- |
| `chmod o-r notas.txt` | Bloqueia a leitura do arquivo notas.txt dos usuários others |
| `chmod +x ola.sh` | Permite todos os usuários executarem o arquivo ola.sh |
| `./ola.sh` | Executa o arquivo ola.sh |

**Como ler `-rw-rw-r--`:** o '-' significa que é um arquivo. O dono do arquivo e o grupo podem ler e modificar. Já outros usuários podem apenas lê-lo

## Sistema e monitoramento

| Comando | O que faz |
| --- | --- |
| `df -h` | Mostra, em Gb ou Mb, o espaço usado e livre de cada disco |
| `free -h` | Mostra o uso de RAM e do swap em Gb |
| `htop` | Monitor de processos em tempo real |
| `uptime` | Mostra há quanto tempo o servidor está ligado, os usuários conectados e a carga média |
| `hostname` | Nome do servidor |
| `date +%H:%M` | Exibe as horas e os minutos no formato escolhido |
| `df -hT /` | Mesma ideia do df -h acima mas adiciona o -T que inclui o tipo do sistema de arquivos, e o "/" que que limita o resultado à raiz |
| `sudo vgs` | Mostra os grupos de volumes (como se fossem terrenos) do LVM |
| `sudo lvs` | Mostra os volumes lógicos (como se fossem as casas construídas nesses terrenos) |
| `sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv` | Aumenta um volume lógico. Nesse caso o -l +100%FREE usa todo o espaço livre, o -r aumenta o sistema de arquivos que está dentro, e o caminho no final diz qual volume aumentar |

**PV, VG e LV (LVM):**

- **PV** (*Physical Volume*, volume físico): é o disco ou a partição dele. É o terreno.
- **VG** (*Volume Group*, grupo de volumes): é a junção de um ou mais PVs em um grupo. É o espaço disponível pra construção.
- **LV** (*Logical Volume*, volume lógico): a parte do VG que o sistema usa. É a casa construída.

## Instalação e atualização

| Comando | O que faz |
| --- | --- |
| `sudo` | Executa o comando com permissão de administrador, podendo fazer qualquer mudança |
| `sudo apt update` | Verifica a lista de programas e versões disponíveis pra baixar |
| `sudo apt upgrade -y` | Instala as atualizações pendentes. O -y responde 'sim' pra confirmação |
| `sudo apt install tree` | Instala o aplicativo tree |
| `comando1 && comando2` | Permite executar dois comandos, um seguido do outro se o primeiro funcionar |

## Configuração do servidor

| Comando | O que faz |
| --- | --- |
| `passwd` | Permite mudar a senha do usuário |
| `timedatectl` | Mostra a data, hora e fuso |
| `sudo timedatectl set-timezone America/Sao_Paulo` | Muda o fuso pra São Paulo  |
| `sudo systemctl restart systemd-logind` | Reinicia o serviço que cuida dos logins, usado por mim pra carregar uma configuração nova |
| `sudo reboot` | Reinicia o servidor |

## Rede e acesso remoto

| Comando | O que faz |
| --- | --- |
| `ip a` | Lista todas as placas de rede e qual endereço ip cada uma recebeu |
| `ssh matheus@192.168.0.10` | Conecta ao servidor Slinky |
| `exit` | Sai do servidor Slinky |

## Scripts

| Elemento | O que faz |
| --- | --- |
| `#!/bin/bash` | Diz que o programa que deve interpretar o que for escrito é o bash |
| `echo "texto"` | Escreve o conteúdo |
| `$(comando)` | Executa o comando e coloca o resultado no lugar |

## Atalhos e ajuda

| Atalho ou comando | O que faz |
| --- | --- |
| `Tab` | Completa automaticamente nomes de comandos, diretórios e arquivos |
| Seta pra cima | Mostra os comandos anteriores |
| `Ctrl + C` | Interrompe o programa que está rodando |
| `comando --help` | Mostra um resumo do que é o comando |
| `man comando` | Mostra o manual do comando |

## SSH e segurança

| Comando | O que faz |
| --- | --- |
| `ssh-keygen -t ed25519 -C "matheus-pc"` | Cria uma chave pública e uma privada, sendo o -t ed25519 o tipo da chave, e o -C um comentário pra identificar |
| `ssh-keygen -y -f ~/.ssh/id_ed25519` | Lê a chave privada e mostra a pública equivalente à ela. O -f mostra qual arquivo de chave usar |
| `ssh -o PubkeyAuthentication=no matheus@192.168.0.10` | Serviu de teste pra tentar conectar, proibindo o uso da chave |
| `ssh slinky` | Conecta no servidor usando um atalho no arquivo config que guarda o IP e o usuário |
| `sudo sshd -t` | É o programa do servidor SSH. O -t vê se dá algum erro |
| `sudo systemctl restart ssh` | Reinicia o SSH pra carregar a configuração nova |
| `sudo grep -rn "texto" pasta/` | Procura um texto dentro de arquivos. O -r procura em todas as pastas e subpastas, e o -n mostra o número da linha onde encontrou |
| `icacls arquivo /inheritance:r` | O chmod do windows |

## Símbolos do terminal

| Símbolo | O que faz |
| --- | --- |
| `\|` (pipe) | Pega o resultado de um comando e entrega pro próximo |
| `>>` | Grava o resultado no final de um arquivo |
| `>` | Grava o resultado num arquivo, apagando o que tinha antes |

**Permissões em número (`chmod 700` e `chmod 600`):** Cada permissão vale um número: r = 4, w = 2, x = 1. Você soma as que quer dar. São três dígitos: o primeiro é o dono, o segundo é o grupo e o terceiro são os outros

chmod 700 = 7, 0, 0. O dono tem tudo (4+2+1 = rwx), e grupo e outros não têm nada. Usado na pasta .ssh
chmod 600 = 6, 0, 0. O dono pode ler e escrever (4+2 = rw), e o resto não tem nada. Usado no arquivo authorized_keys

## Samba e serviços

| Comando | O que faz |
| --- | --- |
| `sudo apt install samba` | Instala o Samba, aplicação que compartilha pastas linux com windows |
| `sudo chown matheus:matheus /srv/compartilhado` | chown significa change owner e esse comando é usado pra trocar o o dono do arquivo. Nesse caso o usuário dono (o primeiro matheus), e o grupo (o segundo matheus) |
| `ls -ld /srv/compartilhado` | o -d mostra as informações da própria pasta, em vez do que tem dentro dela |
| `sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.bak` | Copia o arquivo /etc/samba/smb.conf e salva o backup, nesse caso, como /etc/samba/smb.conf.bak |
| `sudo smbpasswd -a matheus` | Cria uma senha do Samba pro meu usuário matheus |
| `testparm` | Confere se tem algum erro |
| `sudo systemctl restart smbd` | Reinicia o Samba pra ler alguma configuração nova |
| `systemctl status smbd` | Mostra se o serviço está funcionando |

**Silêncio no terminal:** Na maioria dos casos quer dizer que funcionou, só quando dá erro
