==Link para Referencia==
 https://www.theforeman.org/manuals/3.0/quickstart_guide.html
==Configuração /etc/hosts==
Dentro do arquivo '''/etc/hosts'''
 10.10.10.5 foreman.wfs.com.br foreman
 127.0.0.1 localhost

==Instalação Ubuntu==
===Repositorio===
 sudo apt-get -y install ca-certificates
 cd /tmp && wget https://apt.puppet.com/puppet6-release-focal.deb
 sudo dpkg -i /tmp/puppet6-release-focal.deb
===adicionando o repositorio===
 echo "deb http://deb.theforeman.org/ focal 3.0" | sudo tee /etc/apt/sources.list.d/foreman.list
 echo "deb http://deb.theforeman.org/ plugins 3.0" | sudo tee -a /etc/apt/sources.list.d/foreman.list
 sudo apt-get -y install ca-certificates
 wget -q https://deb.theforeman.org/pubkey.gpg -O- | sudo apt-key add -
===Fazendo o Download e instalacao===
 sudo apt-get update && sudo apt-get -y install foreman-installer
===Testando o ping ===
 ping $(hostname -f) 
Resposta:
  PING foreman.wfs.com.br (10.10.10.5) 56(84) bytes of data.
 64 bytes from foreman.wfs.com.br (10.10.10.5): icmp_seq=1 ttl=64 time=0.031 ms
 64 bytes from foreman.wfs.com.br (10.10.10.5): icmp_seq=2 ttl=64 time=0.075 ms
===Instale o foreman===
Para instalar utilize o comando:
 sudo foreman-installer
Quando estiver instalado vai apresentar uma tela como essa:
  * Foreman is running at https://theforeman.example.com
      Initial credentials are admin / 3ekw5xtyXCoXxS29
  * Foreman Proxy is running at https://theforeman.example.com:8443
   The full log is at /var/log/foreman-installer/foreman-installer.log
===Instalando Plugins===
Para instalar o plugin execute o comando 
 foreman-installer --enable-foreman-plugin-setup
