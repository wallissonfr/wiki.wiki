=Comando=
{| class="wikitable"
|-
! Parametro !! Descrição !! Exemplo
|-
| -A || Adiciona (anexa) uma nova entrada ao fim da lista de regras || iptables -A INPUT
|-
| -D || Apaga uma regra especificada da lista|| iptables -D INPUT
|-
| -L || Lista as regras existentes na lista || iptables -L FORWARD
|-
| -P || Altera a política padrão das chains || iptables -P FORWARD DROP
|-
| -F || Este comando é capaz de remover todas as entradas adicionadas a lista de regras do iptables sem alterar a politica padrão || iptables -F
|-
| -I || Insere uma nova regra ao inicio da lista de regras (ao contrário do comando -A que insere ao final da lista)  || iptables -I OUTPUT
|-
| -R || Substitui uma regra já adicionada por outra || iptables -R FORWARD 2 -s 10.0.40.3 -d 10.0.30/8 -j DROP   # Substitui a segunda regra a FORWARD chain pela seguinte "-s 10.0.40.3 -d 10.0.30.0/8 -j DROP"
|-
| -N || Este comando nos permite inserir/criar uma nova chain a tabela especifica || iptables -t filter -N internet  # Cria uma nova chains "internet" sobre a tabela filter
|-
| -E || Renomeia uma nova chain (criada por você) || iptables -e entnet ENTNET # Renomeamos então a chain entnet para ENTNET
|-
| -X || Apaga uma chain criada pelo administrador do Firewall || iptables -X ENTNET # Apagamos a chain ENTNET criada anteriormente
|-
| -S || Exibe a lista de comandos que foi utilizado para criar as regras || iptables -S
|}

=Acao=
{| class="wikitable"
|-
! Parametro !! Descrição !! Exemplo
|-
| -p || Especifica o protocolo aplicado a regra.Pode ser qualquer valor númerico especificado no arquivo /etc/protocol ou o próprio nome do protocolo (tcp, icmp, udp, etc..) || Ex. -p icmp 
|-
| -i || Especifica a interface de entrada a ser utilizada; como um Firewall possui mais de uma interface, esta regra acaba sendo muito importante para distinguir a que interface de rede o filtro deve ser aplicado. Para listar suas interfaces de rede configuradas utilize o comando "ifconfig" A regra -i não deve ser aplicada na OUTPUT chain pois refere-se apenas a interface de entrada (INPUT e FORWARD são as duas chains aplicáveis a flag -i) || Ex. -i eth0 #Podemos também especificar todas as interfaces "eth" dee nosso host da seguinte forma: Ex. -i eth+
|-
| -o || Especifica a interface de saída a ser utilizada e se aplica da mesma forma que a regra -i, porém, somente as chains OUTPUT e FORWARD se aplica a regra;  || EX. -o eth0
|-
| -s || Especifica a origem (source) do pacote ao qual a regra deve ser aplicada. A origem pode ser um host ou uma rede. Nesta opção geralmente utilizamos o IP de sua sub-rede || Ex. -s 10.0.10.0/255.0.0.0 ou -s www.gnu.org (É necessário ter o DNS para resolver)
|-
| -d || Especifica o destino do pacote (destination) ao qual a regra deve ser aplicada. Sua utilização se dá da mesma maneira que a ação -s  ||  --------------------------------------------------------------------
|-
| ! || Define alvo (target) do pacote caso o mesmo se encaixe a uma regra. As principais ações ACCEPT, DROP, REJECT e LOG que serão citados mais a frente || ----------------------------------------------------------------
|-
| -t || Especifica para selecionar uma das tabelas, a filter, a magle e a nat || iptables -t filter -L, iptables -t mangle -L, iptables -t nat -L ||
|-
| -j || Substitui uma regra já adicionada por outra || iptables -R FORWARD 2 -s 10.0.40.3 -d 10.0.30/8 -j DROP   # Substitui a segunda regra a FORWARD chain pela seguinte "-s 10.0.40.3 -d 10.0.30.0/8 -j DROP"
|-
| ---sport || Porta de origem (source port), com esta regra é possível aplicar filtros com base na porta de origem do pacote. Só pode ser aplicada a portas referentes aos protocolos UDP e TCP || Ex. --p tcp -sport 80 # Refere-se a porta 80 do protocolo TCP
|-
| --dport || Porta de destino (destino port). especifica a porta de destino do pacote e funciona de forma similiar a regra --sport || --------------------------------------------------------------------------
|-
|}

=Salvando Regras=
==Opção 1 ==
Salve as regras em um arquivo ex.:
 iptables-save > arquivo
Depois redirecione o arquivo para o iptables-restore ex.:
 iptables-restore < arquivo

Quando o SO reiniciar as regras serão perdidas

==Opção 2 ==
Instale o pacote iptables-persistent
 apt-get install iptables-persistent
As regras do pacote ficam no arquivo 
'''/etc/iptables/rules.v4''' 
Após criar as regras para salvar baste executar o comando 
 service netfilter-persistent save 
Para versões mais antigadas utilize o comando 
 service iptables-persistent save

=Listando Regras=
 '''iptables -L --line-numbers''' = Visualiza as regras atuais das cadeias

Os campos mostrados na saída do comando listagem de regras são os seguintes:

 '''target -''' Ação a ser realizada no pacote
 '''prot -''' Protocolo especificado
 '''opt -''' Opções especiais da regra
 '''source -''' Endereço IP de origem do pacote
 '''destination -''' Endereço IP de destino do pacote
 '''num -''' Exibido com a opção --line-numbers. Mostra o número da regra da cadeia

 '''iptables -F INPUT''' = Apaga todas as regras da cadeia de INPUT

 '''iptables -t nat -L''' = -
 '''iptables -A INPUT -p tcp --dport 22 -j ACCEPT ''' = Aceita a conexão da porta 22
 '''iptables -S''' = Lista as regras

==Deletar Excluir Apagar Regras regras==
 '''iptables -D INPUT 2''' = Exclui a regra número 2
 '''iptables -t nat -L --line-numbers'''= Lista as regras da cadeia nat
 '''iptables -t nat -D POSTROUTING 1'''= Excluir a POSTROUTING número 1
 '''iptables -t filter -L --line-numbers''' = Lista regras da cadeia filter com a numeração
 ''' iptables -t filter -D FORWARD 19''' = Exclui a regra 19
  '''iptables -t mangle -L --line-numbers''' = Lista regras da cadeia mangle com a numeração

==Exemplo de Regra==
===Ex 1===
Vamos analisar um exemplo típico de uma regra do iptables:

 iptables -A INPUT -s 0/0 -i eth0 -d 192.168.1.1 -p TCP -j ACCEPT
Destrinchando a regra acima, temos:
 '''iptables -''' Anexar a regra no final da cadeia INPUT
 '''-s 0/0 -''' Endereço IP de origem: neste caso 0/0 é igual a qualquer um
 '''-i eth0 -''' Interface de entrada a ser monitorada: eth0
 '''-d 192.168.1.1 -''' Endereço IP de destino do pacote: 192.168.1.1
 '''-p TCP -''' Protocolo a ser verificado: TCP
 '''-j ACCEPT -''' Ação a ser aplicada do pacote: ACCEPT (permitir)
===Ex 2 - Liberando endereço MAC===
 
 iptables -I INPUT 2 -m mac --mac-source 00:12A:24:BB:0C -j ACCEPT

 Destrinchando a regra acima, temos: 
  '''iptables -I INPUT 2''' = A regra será inserida numa posição especifica, neste caso a número 2
  '''-m mac ''' = matchname, neste caso tem que colocar um nome do modulo que será usado. Neste caso o mac
 '''--mac-source 00:12A:24:BB:0C''' = Coloca o mac que deseja inserir
 '''-j ACCEPT''' = Aceita o pacote
===Ex 3 - Liberando PING===
 
O comando abaixo libera o ping que '''chega''' com o para metro request

 iptables -A INPUT -p icmp --icmp-type echo-request -j ACCEPT
 
 Destrinchando a regra acima, temos: 
  ''' iptables -A INPUT ''' = Adiciona uma nova requisição na chain INPUT
  '''-p icmp --icmp-type echo-request  ''' = Usa o protocolo ICMP, --icmp-type echo-request é especifico para o ping
  '''-j ACCEPT''' = Aceita o pacote

O comando abaixo libera o ping que '''sai''' com o parâmetro reply
 
 iptables -A INPUT -p icmp --icmp-type echo-reply -j ACCEPT
 
 Destrinchando a regra acima, temos: 
  ''' iptables -A INPUT ''' = Adiciona uma nova requisição na chain INPUT
  '''-p icmp --icmp-type echo-reply ''' = Usa o protocolo ICMP, --icmp-type echo-reply é especifico para o ping
  '''-j ACCEPT''' = Aceita o pacote

===Ex 4 - Rejeitando Conexao===
====EX 4.1 -Rede ====
 iptables -A INPUT -s 192.168.110.112 -j REJECT --reject-with icmp-net-unreachable

Destrinchando a regra acima, temos: 
  ''' iptables -A INPUT ''' = Adiciona uma nova requisição na chain INPUT
  '''-s 192.168.110.112 ''' = Especifica o servidor de origem
  '''-j REJECT --reject-with icmp-net-unreachable''' = Rejeita a mensagem com a frase Rede de destino inacessível

====EX 4.2 - Porta ====
 iptables -A INPUT -s 192.168.110.112 -j REJECT --reject-with --reject-with icmp-port-unreachable
Destrinchando a regra acima, temos: 
  ''' iptables -A INPUT ''' = Adiciona uma nova requisição na chain INPUT
  '''-s 192.168.110.112 ''' = Especifica o servidor de origem
  '''-j REJECT --reject-with icmp-port-unreachable''' = Rejeita a mensagem com a frase Porta de destino inacessível
====EX 4.3 - Host====
 iptables -A INPUT -s 192.168.110.112 -j REJECT --reject-with --reject-with icmp-host-unreachable
Destrinchando a regra acima, temos: 
  ''' iptables -A INPUT ''' = Adiciona uma nova requisição na chain INPUT
  '''-s 192.168.110.112 ''' = Especifica o servidor de origem
  '''-j REJECT --reject-with icmp-host-unreachable''' = Rejeita a mensagem com a frase Host de destino inacessível
====EX 4.4 - Protocolo====
 iptables -A INPUT -s 192.168.110.112 -j REJECT --reject-with --reject-with icmp-proto-unreachable
Destrinchando a regra acima, temos: 
  ''' iptables -A INPUT ''' = Adiciona uma nova requisição na chain INPUT
  '''-s 192.168.110.112 ''' = Especifica o servidor de origem
  '''-j REJECT --reject-with icmp-proto-unreachable''' = Rejeita a mensagem com a frase protocolo de destino inacessível

====EX 5 -Compartilhamento de internet com a rede local====
 iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE

=Script iptables=
 #!/bin/bash
 
 ########################################
 ######### MODIFICANDO O KERNEL ########
 ######################################
 echo 1 > /proc/sys/net/ipv4/ip_forward
 
 #################################
 ####LIMPADO TODAS AS TABELAS#####
 ################################
 iptables -t filter -F
 iptables -t mangle -F
 iptables -t nat -F

 #################################
 ##########BLOQUEIA TUDO##########
 #################################
 iptables -P INPUT  DROP
 iptables -P OUTPUT  DROP
 iptables -P FORWARD  DROP

 ##################################
 ##########HABILITA O NAT##########
 #################################
 iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE 

 #######################################
 ##### Regras acesso a VM Security #####
 ######################################

 ###########################################
 ### LIBERA AS CONEXOES JA ESTABELECIDAS ###
 ##########################################
 iptables -t filter -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
 iptables -t filter -A OUTPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
 iptables -t filter -A FORWARD -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

 ###############################################
 ##### LIBERA O ACESSO SSH AO FIREWALL #########
 ###############################################
 iptables -A INPUT -p tcp --syn --dport 22001 -j ACCEPT
 ##############################################
 ###### LIBERA ICMP PARA O FIREWALL ###########
 ##############################################
 iptables -t filter -A OUTPUT -p icmp -s 0/0 -d 0/0 -j ACCEPT
 iptables -t filter -A INPUT -p icmp --icmp-type 8 -s 172.16.1.0/24 -d 0/0 -j ACCEPT
 iptables -t filter -A INPUT -p icmp --icmp-type 8 -s 192.168.1.0/24 -d 0/0 -j ACCEPT

 #######################################
 ###### LIBERA DNS PARA O FIREWALL######
 ######################################
 iptables -t filter -A OUTPUT -p udp -d 0/0 --dport 53 -j ACCEPT


 ###############################################
 ##### LIBERA HTTP E HTTPS PARA O FIREWALL######
 ##############################################
 iptables -t filter -A OUTPUT -p tcp -m multiport -d 0/0 --dport 80,443 -j ACCEPT

 #############################################
 ###### REGRAS PARA A REDE 172.16.1.0/24 #####
 #############################################
 #############################################
 ###### LIBERA ICMP A PARTIR DA REDE #########
 #############################################
 iptables -t filter -A FORWARD -p icmp --icmp-type 0 -s 172.16.1.0/24 -d 0/0 -j ACCEPT
 iptables -t filter -A FORWARD -p icmp --icmp-type 8 -s 172.16.1.0/24 -d 0/0 -j ACCEPT

 #############################################
 #### LIBERA CONSULTA DNS A PARTIR DA LAN ####
 #############################################
 iptables -A FORWARD -p udp -s 172.16.1.0/24 -d 0/0 --dport 53 -j ACCEPT

 ######################################################
 ### LIBERA A CONSULTA HTTP E HTTPS A PARTIR DA LAN ###
 #####################################################
 iptables -A FORWARD -p tcp -m multiport -s 172.16.1.0/24 -d 0/0 --dport 80,443 -j ACCEPT

 ########################################################
 ###        REDIRECIONAMENTO DO SSH SERVIDOR NS1    #####
 ########################################################
 iptables -t nat -A PREROUTING -p tcp -s 0/0 -d 192.168.1.150 --dport 22002 -j DNAT --to 172.16.1.2:22
 iptables -t filter -A FORWARD -p tcp -s 0/0 -d 172.16.1.2 --dport 22 -j ACCEPT

 ########################################################
 ###        REDIRECIONAMENTO DO SSH SERVIDOR NS2    #####
 ########################################################
 iptables -t nat -A PREROUTING -p tcp -s 0/0 -d 192.168.1.150 --dport 22003 -j DNAT --to 172.16.1.3:22
 iptables -t filter -A FORWARD -p tcp -s 0/0 -d 172.16.1.3 --dport 22 -j ACCEPT

 ########################################################
 ###        REDIRECIONAMENTO DO SSH SERVIDOR WWW    #####
 ########################################################
 iptables -t nat -A PREROUTING -p tcp -s 0/0 -d 192.168.1.150 --dport 22004 -j DNAT --to 172.16.1.4:22
 iptables -t filter -A FORWARD -p tcp -s 0/0 -d 172.16.1.4 --dport 22 -j ACCEPT


 ###############################################
 ######### LIBERA PROXY DA PMH #################
 ##############################################
 iptables -A INPUT -s 192.168.50.42 -i enp0s3 -p tcp --sport 3128 -j  ACCEPT
 iptables -A OUTPUT -d 192.168.50.42 -p tcp --dport 3128 -j  ACCEPT
