==Configure a placa==
No arquivo nano /etc/network/interface configure a placa que receberá o dhcp conforme o ranger configurado

 auto eth1
 iface eth1 inet static
 address 172.16.1.1
 netmask 24
 network 172.16.1.0

==Portas DHCP==
Porta 67 - DHCPv4

Porta 547 - DHCPv6

==Dependencias==
 apt install isc-dhcp-server radvd


==Configuração==
Após a instalação vá no arquivo nano /etc/default/isc-dhcp-server e configure a interface de rede, caso não for utilizar alguma marque com o # na frente para comentar
 INTERFACESv4="enp0s8"
 INTERFACESv6="enp0s8"
Caso seja configurado com mais interface então utilize da seguinte forma
 INTERFACESv4="enp0s8 enp0s9 enp0s10"
 INTERFACESv6="enp0s8 enp0s9 enp0s10"
Depois de configurar salve e saia do arquivo
===IPv4===
Abra o arquivo nano /etc/dhcp/dhcpd.conf e copie e cole as configurações abaixo:

 ##############################################
 #### Arquivo de configuração do dhcpdv4 ######
 #############################################
 #############################################################
 ##### Esta é a linha que habilita a atualização dinâmica ####
 ############################################################
 ddns-update-style none;
 ########################################################
 #### Controla o tempo de renovação do IP, 600=10Min ####
 ########################################################
 default-lease-time 600;
 #####################################################################
 #### Tempo que a máquina pode usar um determinado IP 7200=2horas ####
 #####################################################################
 max-lease-time 7200;
 ###################################################################################
 ##### Indica que o servidor DHCP será autoritário em todo o seguimento da rede #### 
 ##################################################################################
 authoritative;
 #################################
 ##### Rede a qual se aplica #####
 #################################
       subnet 172.16.1.0 netmask 255.255.255.0 {
       range 172.16.1.10 172.16.1.99;
 #########################
 ##### Gateway padrao ####
 ########################
       option routers 172.16.1.1;
 ###############################
 #### Configuracoes de DNS ####
 #############################
       option domain-name-servers 172.16.1.2, 172.16.1.3;
 ###############################
 ##### Endereço Broadcast #####
 #############################
       option broadcast-address 172.16.1.255;
 ####################################
 ##### Nome do Domínio #############
 ##################################
       option domain-name "empresax.br";

 ###############################################
 ##### Definicao de Horario 18000 = Brasil ####
 ##############################################
       option time-offset -18000;
 }


 ##################################
 #### Define os ips estaticos #####
 ################################# 
 #host ws-linux {
 #hardware ethernet 08:00:27:bc:43:a4;
 #fixed-address 172.16.1.100;
 #}

===IPv6===
====Arquivo radvd.conf====
Crie um arquivo dentro de do diretório /etc/ com o comando nano radvd.conf copie o arquivo abaixo dentro dele
 interface enp0s8 {
 AdvSendAdvert on;
 AdvManagedFlag on;
 ################################################################################     
 #### habilita o recebimentode outras configurações vindas do servidor DHCPv6 ###
 ###############################################################################
 AdvOtherConfigFlag on;
 MinRtrAdvInterval 3;
 MaxRtrAdvInterval 10;
 ###########################
 ##### Endereço de Rede ####
 ###########################	
 prefix 2001:db8:acad:cafe::/64
 {
 AdvOnLink on;
 #######################################################  
 #### não permite que os clientes se autoconfigurem ####
 ######################################################
 AdvAutonomous off;
 AdvRouterAddr on;
 };
 };

Posteriormente salve

====Arquivo dhcpd6.conf ====
Abra o arquivo nano /etc/dhcp/dhcpd6.conf apague tudo e cole o arquivo abaixo

 ############################################
 #### Arquivo de configuração do dhcpdv6 ####
 ############################################
 ############################################################
 #### Esta é a linha que habilita a atualização dinâmica ####
 ############################################################
 ddns-update-style none;
 ########################################################
 #### Controla o tempo de renovação do IP, 600=10Min ####
 ########################################################
 default-lease-time 600;
 ##########################################################
 ##### Tempo que a máquina pode usar um determinado IP ####
 ##########################################################
 max-lease-time 7200;
 ###################################################################################
 ##### Indica que o servidor DHCP será autoritário em todo o seguimento da rede ####
 ##################################################################################
 authoritative;
 ##########################################
 ##### Para registrar mensagens de log ####
 #########################################
 log-facility local7;
 ###################################
 ##### Rede a qual se aplica ######
 #################################
 subnet6 2001:db8:acad:cafe::/64 {
 ########################################
 ###### Intervalo que sera entregue #####
 #######################################
 range6 2001:db8:acad:cafe::100 2001:db8:acad:cafe::199;
 #################################
 #####Configuracoes de DNS ######
 ###############################
 option dhcp6.name-servers 2001:db8:acad:cafe::2, 2001:db8:acad:cafe::3;
 option dhcp6.domain-search "empresax.com.br";
 }
 #host  ws-linux {
 #       host-identifier option dhcp6.client-id 16:13:00:01:00:01:c1:86:08:00:13:16;
 #       fixed-address6 2001:db8:acad:cafe::faca;
 #       }

==Iniciando o Servico==
Para iniciar os servicos digite os comandos abaixo:
 systemctl start isc-dhcp-server
 systemctl start radvd
==Verificando o log==
Para verificar a concessão do ip digite o comandos:
 cat /var/lib/dhcp/dhcpd.leases  Para ipv4
 cat /var/lib/dhcp/dhcpd6.leases  Para ipv6
==VLANs==
Para configurar as Vlans primeiro é necessário ter configurado as placas virtuais

Link para configuração:  [https://wikiwfs.pmh.com.br/index.php/Vlan Configurando Vlans]

==Configurando as placas de rede==
 Vá no arquivo nano /etc/default/isc-dhcp-server e configure a interface de rede, no exemplo abaixo será configurado as VLANs 10, 20 e 30 com range de ips: 172.16.10.1,  172.16.20.1,  172.16.30.1 respectivamente
 
 INTERFACESv4="eth1.10 eth1.20 eth1.30"
 INTERFACESv6=""

==Configurando o /etc/dhcpd.conf==
Abra o arquivo nano /etc/dhcp/dhcpd.conf e copie e cole as configurações abaixo: 

 #### Arquivo de configuração do dhcpdv4 ######
 #############################################
 #############################################################
 ##### Esta é a linha que habilita a atualização dinâmica ####
 ############################################################
 ddns-update-style none;
 ######################################################## 
 #### Controla o tempo de renovação do IP, 600=10Min ####
 ########################################################
 default-lease-time 600;
 #####################################################################
 #### Tempo que a máquina pode usar um determinado IP 7200=2horas ####
 #####################################################################
 max-lease-time 7200;
 ###################################################################################
 ##### Indica que o servidor DHCP será autoritário em todo o seguimento da rede #### 
 ##################################################################################
 authoritative;
 ###############################
 #### Configuracoes de DNS ####
 ############################# 
 option domain-name-servers 8.8.8.8;
 ############################################
 ### Definicao de Horario 18000 = Brasil ####
 ########################################### 
 option time-offset -18000;

 #################################
 ###### Placa Principal ###########
 #################################
 #subnet 172.16.1.0 netmask 255.255.255.0 {} 

 ###############
 ###VLAN 10 ###
 ##############
 subnet 172.16.10.0 netmask 255.255.255.0 {
       range 172.16.10.10 172.16.10.99;
 #Gateway padrao
       option routers 172.16.10.1;
 #Endereço Broadcast
       option broadcast-address 172.16.10.255;
 # Nome do Domínio
      option domain-name "empresax.br";
 }
 ###############
 ###VLAN 20 ###
 ##############
 subnet 172.16.20.0 netmask 255.255.255.0 {
       range 172.16.20.10 172.16.20.99;
 #Gateway padrao     
       option routers 172.16.20.1;
 #Endereço Broadcast      
       option broadcast-address 172.16.20.255;
 # Nome do Domínio
       option domain-name "empresax.br";
 }

 ###############
 ###VLAN 30 ###
 ##############
 subnet 172.16.30.0 netmask 255.255.255.0 {
       range 172.16.30.10 172.16.30.99;
 #Gateway padrao     
       option routers 172.16.30.1;
 #Endereço Broadcast      
       option broadcast-address 172.16.30.255;
 # Nome do Domínio
       option domain-name "empresax.br";
 }

 ##################################
 #### Define os ips estaticos #####
 ################################# 
 #host ws-linux {
 #hardware ethernet 08:00:27:bc:43:a4;
 #fixed-address 172.16.1.100;
 #}
