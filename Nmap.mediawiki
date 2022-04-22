==Dependecia==
 apt-get install nmap

==Comandos Nmap==
===Host Discovery===
 -p : Determina qual porta será executada a varredura;
 nmap -p 80 192.168.0.1
 nmap -p 80,443 192.168.0.0/24
 nmap -p 21,22,8080 192.168.0.1

 -g : Determina a porta de origem (saída);
 nmap -g 53 192.168.0.1
 nmap -g 22 192.168.0.0/24

 -sL (List Scan): Executa uma varredura apenas para detectar as máquinas que estão “vivas” na rede, retornando uma lista com os endereços IP e o nome do Host (Se conseguir resolver).,
 nmap –sL 192.168.0.0/24

 -sn (Ping Scan): Executa uma varredura apenas para detectar as máquinas que estão “vivas” na rede, ele executa um ping, mas desativa a varredura de portas;
 nmap –sn 192.168.0.0/24

 -Pn (Sem Ping Scan): Executa uma varredura tratando todos os hosts como on-line, não executa o ping scan e faz a varredura de portas;
 nmap –Pn 192.168.0.0/24

 -PS/PA/PU' (Ping Scan): Executa uma varredura utilizando TCP SYN/ACK ou UDP;
 nmap –PS 192.168.0.0/24
 nmap –PA 192.168.0.0/24
 nmap –PU 192.168.0.0/24

 -n ou -R (Never do DNS resolution): Executa uma varredura mas não realiza a consulta de DNS;
 nmap –n 192.168.0.0/24
 
 --dns-servers (Change the DNS Server): Altera o servidor DNS que está sendo utilizado para resolver os nomes de domínio; 
 nmap --dns-server 8.8.8.8 www.globo.com
 
 --traceroute (Trace Route): Determina a quantidade de saltos até o alvo.
 nmap --traceroute 192.168.0.1

===Target Specification===
 -iL : Específica uma lista com os hosts;
 nmap -iL Hosts.txt

 --exclude : Exclui host ou um range da execução do namp;
 nmap -iL Hosts.txt --exclude 192.168.0.4

 --excludefile : Excluir uma lista com hosts da execução do nmap;
 nmap -iL Hosts.txt --excludefile Exclude.txt

===Scan Techniques===
 -sS (TCP SYN Scan): Realiza o envio de um pacote SYN, como uma conexão real e aguarda resposta. Caso um pacote SYN-ACK seja recebido, a porta está aberta. 
 Essa técnica é usada paratentar burlar um sistema de Detecção de Port Scanning (IDS); 
 nmap -sS 192.168.0.1
 nmap -sS 192.168.0.0/24

 -sn (TCP Null): Verifica o status da máquina, com a opção -sn ele verifica apenas se a máquina está viva, sem efetuar scan;
 nmap -sn 192.168.0.1

 -sU (UDP): Executa o scan em portas UDP; 
 nmap -sU 192.168.0.1

 -sO (Protocolo): Esta análise permite detectar quais são os protocolos (TCP, ICMP, IGMP etc) que o alvo suporta; 
 nmap -sO 192.168.0.1

 -sP (Ping scan): Para verificar se um determinado host está “vivo” na rede, o NMAP utiliza o ICMP “echorequest”. 
  Alguns dispositivos utilizam filtros que bloqueiam os pacotes ICMP, e entãoenviam o pacote de RST (Reset) e o NMAP entende isso como um host ativo;
 nmap -sP 192.168.0.1
 nmap -sP 192.168.0.0/24

===Port Specification and Scan Order===
 --exclude-ports: Exclui determinadas portas do Scan;
 nmap 192.168.0.1 --exclude-ports 80,443

 --exclude-ports : Exclui as portas de 1 a 80 do Scan;
 nmap 192.168.0.1 --exclude-ports 1-80

 -F (Fast Mode): Realiza a verificação rápida apenas nas portas comuns de serviços;
  nmap -F 192.168.0.1
 
 -r : Executa o scan nas portas consecutivamente, não utilizando busca randonica;
 nmap -r 192.168.0.1

===OS Detection===
 -O (Enable OS detection) : Executa o scan e tenta descobrir qual o sistema operacional do alvo; 
 nmap -O 192.168.0.1

===Service/Version Detection===
 -sV : Essa opção é utilizada para detectar as versões dos aplicativos instalados. 
 Com essa opção o NMAP executará o arquivo nmap-service-probes que é utilizado para determinar protocolos, 
 nome da aplicação, versão e outros detalhes.
 nmap -sV 192.168.0.1

===Misc===
 -A (Advanced): Modo scan completo, ativa todas as opções de scan. Incluindo detecção de SO, versão dos aplicativos e traceroute;
 nmap -A 192.168.0.1
 
 -VT Traz a versão do NMAP e informações da máquina local.
 nmap -V
 
 --iflist :Verificar IP, interface e gateway local
 nmap --iflist

 -oN : Gera um relatório do resultado do nmap
 nmap -oN report scanme.nmap.com

===Timing and Performance===
 -T (Timing Template (0-5): Você pode definir a velocidade da varredura, quanto maior o número, mais rápido; 
 nmap –T1 192.168.0.1
 nmap –T5 192.168.0.1

===Output===
 -v (Verbose): Executa o scan, mas ativa o modo verbose
 nmap -v 192.168.0.1

 -d (Debug): Executa o debugging do scan
 nmap -d 192.168.0.1

 --open : Retorna somente as portas abertas
 nmap --open 192.168.0.1

 --packet-trace : Mostra todos os pacotes sendo enviados e recebidos
 nmap --packet-trace 192.168.0.1

 > nome do arquivo : Grava a saída do nmap em um arquivo
 nmap 192.168.0.1 > teste.txt
===Firewall/IDS Evasion and Spoofing===
 -f : Habilita a fragmentação de pacotes para tentar impedir a detecção ou bloqueio poralgum sistemas de Firewall ou IPS.
 Também podemos habilitar o --mtu aonde será especificado o tamanho dos pacotes.
 OBS: Tem que ser multiplo de 8. Exemplos:
 nmap padrão: 1074
 nmap -f: 4047
 nmap -f --mtu 8: 4058
 nmap -f --mtu 16: 2093
 nmap -f --mtu 24: 1071
 nmap -f --mtu 32: 1125

 --data-length: O Nmap envia pacotes contendo apenas o cabeçalho. Dessa forma os pacotes TCP têm aproximadamente 60 bytes. 
 Aumentanto o tamanho do pacote pode se enganarsistemas de detecção de Port Scan.
 
 nmap --data-length 100 192.168.0.1

 -S Realiza o Spoof do endereço de origem. Para essa verificação, será necessário especificar a interface e a opção -Pn 
 para cancelar o ping e não aparecer vestígios doip verdadeiro.
 
 nmap -e eth0 -Pn -S 192.168.0.50 192.168.0.1

 Também pode se usar a opção do --source-port aonde você irá enviar os pacote
 satravés de uma determinada porta:
 
 nmap -e eth0 -Pn -S 192.168.0.50 192.168.0.1 --source-port 53

 --spoof-mac :  Altera o MAC de envio do pacote; 
 nmap --spoof-mac 88:88:88:88:88:88 192.168.0.1
 
 Além de especificar o MAC, também podemos utilizar o nome do fabricante:

 nmap –spoof-mac Cisco 192.168.0.1
 nmap –spoof-mac Intel 192.168.0.1
 nmap –spoof-mac Apple 192.168.0.1

 -D : Decoy, permite o envio do scan através de vários endereços IPs, dificultando oprocesso de identificação durante a execução do port scan.
 Também pode ser executado com valores randômicos aonde o NMAP irá gerara sequencia de endereços IP aleatoriamente.
 
 nmap –D 192.168.0.1,192.168.0.2,192.168.0.3 IP_DESTINO
 nmap –D RND:3 IP_DESTINO
 
 --source-port : Determina a porta de origem (saída): 
 nmap --source-port 53 192.168.0.1
 
 nmap --source-port 22 192.168.0.0/24

==NSE (Nmap Scripting Engine)==
 Um dos recursos interessantes do Nmap é o Nmap Script Engine (NSE), que traz ainda mais flexibilidade e eficiência a ele.
 Ele permite a execução de scripts para automatizar tarefas e varreduras de rede
 Os scripts são criados na linguagem de programação Lua e permite que seus usuários compartilhem seus scripts com outros usuários do Nmap.
 Os scripts são agrupados em várias categorias, incluindo autenticação (auth), detecção de hosts (broadcast), 
 ataques de força bruta para adivinhar credenciais de autenticação (brute), descoberta de uma rede   (discovery),
 causando uma negação de serviço (dos), explorando alguma vulnerabilidade (exploit), etc.

 O NMAP armazena seus scripts em:/usr/share/nmap/script
 Também podemos localizar os scripts por sua extensão *.nse
 Os scripts NSE são carregados usando o --script
 Você pode ver uma descrição de um script com a --script-help
 Além disso, você pode passar argumentos para alguns scripts por meio da opção --script-args
 Para atualizar a base de dados dos scripts execute o comando: nmap --script-updatedb

===Consultando o Whois de um site===
 Whois é um mecanismo que registra domínios, IPs e sistemas na Internet e que serve para identificar o proprietário de um site. 
 Alimentado por companhias de hospedagem, ele reúne todas as informações pertencentes a uma página, seja ela atrelada, no Brasil, a um CNPJ ou a um CPF.
 whois-domain.nse
 Verifica o Whois de um determinado site.

 nmap --script whois-domain.nse uol.com.br
 Exemplo: nmap –p80 --script whois-domain.nse padariabrasil.com.br

===Consultando os métodos HTTP===
 Os principais métodos de comunicação HTTP são: GET e POST.A diferença entre os métodos GET e POST é a visibilidade na URL. 
 Uma requisição GET é enviada como string anexada a URL até o servidor, enquanto que a requisição POST é encapsulada junto ao corpo da requisição HTTP e não pode ser vista.

 http-methods
 
 Busca os métodos de autenticação HTTP em uma página WEB (GET, POST...)
 nmap -p80,443 --script http-methods scanme.nmap.org

===Enumeração HTTP===
 A enumeração HTTP serve para buscar diretórios em um determinado site ou aplicação
 http-enum.nse 
 nmap --script http-enum.nse scanme.nmap.org
 Também podemos realizar um scan baseado em um caminho, para isso usamos o:--script-argse o http-enum.basepath.
 
 nmap -p80 --script http-enum --script-args http-enum.basepath=/shared/ scanme.nmap.org

===Detectando registros DNS de uma organização===
nmap --script dns-brute.nse nmap.org

 Encontre subdomínios com este script. A detecção de subdomínios associados a um domínio de organizações pode revelar novos alvos ao realizar uma avaliação de segurança.
 Os hosts descobertos podem ser hosts virtuais em um único servidor da Web ou podem ser hosts distintos em endereços IP espalhados pelo mundo em diferentes datacenters.
 O dns-brute.nse script encontrará registros A válidos , testando uma lista de subdomínios comuns e encontrando os que forem resolvidos com êxito.
===Realizando o Traceroute com Geo Localização===
nmap --traceroute --script traceroute-geolocation.nse globo.com

 Execute um traceroute para o seu endereço IP de destino e tenha dados de geolocalização plotados para cada salto ao longo do caminho. 
 Faz correlacionar os nomes de DNS reversos de roteadores em seu caminho com localizações muito mais fácil.

===Detectando o título de uma página WEB em um servidor===
nmap --script http-title scanme.nmap.org

 Com o NMAP é possível encontrar o título de uma página Web em um servidor. 
 Esse script apenas facilita a obtenção desses títulos em um conjunto de resultados de um intervalo de endereços IP.
 Ter o título da página incluído nos resultados da varredura do Nmap pode fornecer contexto a um host, 
 que pode identificar a finalidade principal do servidor da Web e se esse servidor é um potencial alvo de ataque.

===Detectando Sistemas Operacionais===
 nmap -p 445 --script smb-os-discovery 192.168.1.0/24
 
 Determine o sistema operacional, nome do computador, nome netbios e domínio com o smb-os-discovery.nse script. 
 Um caso de uso de exemplo poderia ser usar esse script para localizar todos os hosts do Windows XP em uma rede grande, 
 para que eles possam ser desconectados e descartados (o Windows XP não é mais suportado pela Microsoft). 
 A principal vantagem de usar o Nmap para algo assim em vez de uma ferramenta nativa da Microsoft é que ele 
 localizará todos os sistemas conectados à rede e não apenas aqueles conectados a um domínio.

===Detectando Compartilhamentos de Redes===
 nmap --script smb-enum-shares –p 445 192.168.0.1

 Com esse script vamos realizar a enumeração de diretórios de redes compartilhados em uma rede local.

===Recuperando informações do servidor DHCP===
 nmap -sU -p 67 --script dhcp-discover 192.168.0.1

 Envia uma solicitação DHCPINFORM para um host na porta UDP 67 para obter todos os parâmetros de configuração local sem alocar um novo endereço.

===Consultar informações do Apache===
 nmap -sV --script http-apache-server-status ALVO
 Consultar informações do ApacheEsse script tenta recuperar a página de status do servidor Apache que têm o mod_status ativado.

===Consultar informações do MySQL===
 nmap --script mysql-info localhost

===Capturando Hashes do MySQL===
 A função Hash é qualquer algoritmo que mapeie dados grandes e de tamanho variável para pequenos dados de tamanho fixo. 
 Muitas vezes usadas em criptografia de senhas. Depois de achar o hashe basta ir no site https://crackstation.net/
  nmap -p 3306 ALVO --script mysql-dump-hashes --script-args = ‘username=root, password=senha' 

===Descobrindo usuários do MySQL=== 
 nmap --script mysql-enum ALVO

==Vulnerabilidades==
NMAP tem vários scripts que podem realizar o scan de vulnerabilidades alguns deles são:
 nmap-vulners e vulscan 
Após a instalação do NMAP, os dois scripts podem ser obtidos com o comando:
Para baixar no linux baixe o git primeiro:
 apt install git
Vá até a pasta onde estão armazenados os scripts;
 cd /usr/share/nmap/scripts
Depois baixe os arquivos para a pasta do git
 git clone https://github.com/vulnersCom/nmap-vulners.git 
 git clone https://github.com/scipag/vulscan.git
===Vulscan===

 O vulscan utiliza bancos de dados pré-configurados que são armazenados localmente.
 Podemos ver esses bancos de dados na raiz do diretório vulscan. 
 Execute o comando ls abaixo para listar os bancos de dados disponíveis.
 
 ls vulscan/*.csv
 vulscan/cve.csv
 vulscan/exploitdb.csv
 vulscan/openvas.csv
 vulscan/osvdb.csv
 vulscan/scipvuldb.csv
 vulscan/securityfocus.csv
 vulscan/securitytracker.csv
 vulscan/xforce.csv

Utilize o comando abaixo para utilizar o vulscan
 nmap --script vulscan -sV 192.168.0.1

Para utilizar o vulscan com argumento
 nmap --script vulscan --script-args vulscandb=cve.csv -sV 192.168.0.

Para ter um resultado mais “limpo” podemos executar o scan baseado em um determinado banco de dados.
 nmap --script nmap-vulners -sV 192.168.0.1

Também será necessário executar o atualizador de vulnerabilidades, com os comandos:
 cd /usr/share/nmap/scripts/vulscan/utilities/updater
 chmod +x updateFiles.sh
 ./updateFiles.sh

O comando vuln, executa “todos” os scripts de vulnerabilidade do NMAP contra o alvo especificado.
 nmap --script vuln 192.169.0.1
