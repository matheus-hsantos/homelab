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

![Escritório](escritorio.png)
![Rack](rack.png)
![Resultado](resultado.png)
