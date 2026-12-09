# Cabeamento estruturado no Packet Tracer

Atividade 1.1.4 do curso *Exploring Networking with Cisco Packet Tracer* (Cisco Networking Academy).
Resultado: **100%**.

## Objetivo

Montar o cabeamento de um escritório: instalar um patch panel no rack, tomadas de parede
no escritório e ligar os computadores até o switch.

## Caminho de cada computador

PC → jack da tomada → punchdown da tomada → cabo dentro da parede → punchdown do patch panel → jack do patch panel → patch cord → switch

## O que aprendi

- **Punchdown x jack:** o punchdown é a parte de trás, onde fica o cabo fixo que passa pela parede.
  O jack é a frente, onde se encaixa um cabo comum. A porta 13 de trás só se conecta com a porta 13 da frente.
- **Por que usar patch panel:** para trocar um computador de porta no switch, basta mover o cabo curto
  no rack, sem mexer no cabo da parede.
- **Equipamentos não se ligam no punchdown:** o Packet Tracer mostrou o erro
  *"Networking devices cannot be connected to a punchdown port"*.

## Problema que encontrei

Todos os cabos estavam corretos, mas a atividade ficou em 86%. O Office-Admin estava com IP **estático**
e sem configuração. Ao mudar para **DHCP**, ele recebeu IP, máscara e gateway automaticamente,
e a página `office.srv` abriu.

Quando "a rede não funciona", conferir duas coisas: **tem link?** (cabo) e **tem IP?** (configuração).

## Prints

![Escritório](<img width="1672" height="1122" alt="Screenshot 2026-12-08 231614" src="https://github.com/user-attachments/assets/f061c818-dcd4-475e-994a-ff1fb5e446df" />)
![Rack](<img width="836" height="755" alt="Screenshot 2026-12-08 231636" src="https://github.com/user-attachments/assets/d36713a5-2b9a-4de9-a5ba-a472f3e01648" />)
![Resultado](<img width="494" height="255" alt="Screenshot 2026-12-08 231557" src="https://github.com/user-attachments/assets/23517c22-de78-4060-af32-fd86f5bb50e6" />)
