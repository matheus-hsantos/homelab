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
