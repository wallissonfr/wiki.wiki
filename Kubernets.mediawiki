==Instalacao==
===Kuberctl===
Vá no diretorio de downloads e baixe o arquivo

 curl -LO "https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl"

Depois dê as permissões 
 chmod +x kubectl
Mova a ferramenta
 mv kubectl /usr/local/bin/
faça o teste se está funcionando
 kubectl version --client

===Minikube===
Para instalar 
 dpkg -i minikube_latest_amd64.deb
Configurar o docker como driver padrão (container runtime) para o Kubernetes 
 minikube config set driver docker
Inicializar um cluster
 minikube start
Se não funcionar utilize o comando:
 minikube start --force --driver=docker
==Comandos==
 minikube delete = Deleta o cluster
 minikube start --force = Cria um novo cluster
 minikube status = Verifica o status do minikube
 kubectl run nginx --image nginx = Cria um novo pod com o nome de nginx e com a imagem do nginx
 kubectl get pods = Exibe as informações do pod
 kubectl get pods -o wide = Exibe as informações do pod com mais detalhes
 kubectl describe pod nginx = Exibe as informações do pode por nome, neste caso nginx
 kubectl delete pod nginx-4 = Deleta o pod de nome nginx-4

==Kubernets com YAML==
===Criando um novo Cluster===
Para criar um novo cluster crie um arquivo pod.yaml onde ngix-2 é o nome do cluster
 apiVersion: v1
 kind: Pod
 metadata:
   name: nginx-2
   labels:
     app: nginx-2
     tier: frontend
 spec:
   containers:
     - name: nginx-2
       image: nginx

Depois execute o seguinte comando dentro do arquivo criado
 kubectl create -f pod.yaml ou kubectl apply -f pod.yaml
Para verificar se está executando baste digitar o seguinte comando
 kubectl get pods
==Replication Controller e ReplicaSets==
===Comandos===
 kubectl get replicaset = Verifica se tem algum replicaset
 kubectl delete replicaset nome-rs = apaga o replicaset com o nome nome-rs
 kubectl get replicationcontroller = Verifica se tem algum replication controller
 kubectl delete replicationcontroller nome-rs = apaga o replicacontroller com o nome nome-rs'
===Exemplo ReplicaSet===
 apiVersion : apps/v1
 kind: ReplicaSet
 metadata:
   name: frontend-rs
   labels:
     app: frontend
 spec:
   template:
     metadata:
       name: nginx-pod
       labels:
         env: production
     spec:
       containers:
         - name: nginx-container
           image: nginx
   selector:
     matchLabels:
       env: production
   replicas: 2
 
Neste exemplo acimai vai replicar 2 pods
Para executar o código acima digite o seguinte comando
 kubectl create -f replicasets/rc1.yaml	
Para escalar e aumentar o número de pods digite o seguinte comando:
 kubectl scale replicaset frontend-rs --replicas=4
No comando acima irá replicar 4 pods

==Deployment==
===Exemplo===
 apiVersion: apps/v1
 kind: Deployment
 metadata:
   name: frontend-dp
   labels:
     app: frontend-app
     type: frontend
 spec:
   template:
     metadata:
       name: frontend-pod
       labels:
         app: frontend-app
         type: frontend
     spec:
       containers:
         - name: frontend-containers
           image: nginx
   selector:
     matchLabels:
       type: frontend
   replicas: 3

Para criar o deployment do exemplo acima digite o seguinte comando
 kubectl create -f dp.yaml 
onde db.yaml é o nome o arquivo cria
Para exibir o arquivo com detalhes digite o seguinte comando
  kubectl describe deployment frontend-dp
O comando abaixo irá exibir tudo, o deployment, replicationset e os pods
 kubectl get all

==Atualizando ou Desfazendo Deployments==
===Exemplo===
 apiVersion: apps/v1
 kind: Deployment
 metadata:
   name: frontend-dp
   labels:
     app: frontend-app
     type: frontend
 spec:
   template:
     metadata:
       name: frontend-pod
       labels:
         app: frontend-app
         type: frontend
     spec:
       containers:
         - name: frontend-container
           image: nginx
   selector:
     matchLabels:
       type: frontend
   replicas: 6

Para executar o arquivo
 kubectl create -f deployments/frontend.yaml --save-config
Atualizar uma mudança no código acima
 kubectl apply -f deployments/frontend.yaml
Para deletar
 kubectl delete deployment frontend-dp
Para verificar o rollout
 kubectl rollout status deployments/frontend-dp
Verifica as revisões
 kubectl rollout history deployments/frontend-dp
cria o deployment e salva o comando que o criou
 kubectl create -f deployments/frontend.yaml --save-config --record
Para verifica digite o comando 
 kubectl rollout history deployments/frontend-dp
Muda a versão da aplicacação dentro do container, neste caso o nginx vai para  a versão 1.18
 kubectl set image deployment frontend-dp frontend-container=nginx:1.18 --record
Desfaz a ultima atualização
  kubectl rollout undo deployment/frontend-dp
Volta para a revisão x, neste caso será a 1
 kubectl rollout undo deployments/frontend-dp --to-revision=1
Verifica os deployments 
 kubectl get deployments frontend-dp
Escala a aplicação com mais 10 pods
 kubectl scale deployments/frontend-dp --replicas=10
=== Redes com Kubernets ===
Para saber o ip do pod
  kubectl get pods
Pegue a informação do pod no qual queira conectar
  kubectl describe pod webapp-5f68bb577b-tdsfn
depois para acessar o pod digite o seguinte comando:
 kubectl exec -it webapp-5f68bb577b-kf8hg -- bash
==Services no Kubernetes==
==Exercicio Pratico==
Crie uma pasta Deployments e dentro dela crie o arquivo frontend-dp.yaml e o webapp.yaml

frontend-dp.yaml

 apiVersion: apps/v1
 kind: Deployment
 metadata:
   name: frontend-dp
   labels:
     app: frontend-app
     type: frontend
 spec:
   template:
     metadata:
       name: frontend-pod
       labels:
         app: frontend-app
         type: frontend
     spec:
       containers:
         - name: nginx-container
           image: nginx
   selector:
     matchLabels:
       type: frontend
   replicas: 6

webapp.yaml

 apiVersion: apps/v1
 kind: Deployment
 metadata:
   name: webapp
 spec:
   template:
     metadata:
       labels:
         app: webapp
     spec:
       containers:
         - name: webapp
           image: nginx
   selector:
     matchLabels:
       app: webapp
   replicas: 2

Depois crie uma pasta com o nome pod

mysql.yaml

 apiVersion: v1
 kind: Pod
 metadata:
   name: mysql-pod
   labels:
     app: mysql-app
 spec:
   containers:
     - name: mysql-container
       image: mysql:5
       env:
        - name: MYSQL_ROOT_PASSWORD
          value: password
        - name: MYSQL_DATABASE
          value: geek
  
Depois crie uma pasta com o nome services

frontend-svc.yaml

 apiVersion: v1
 kind: Service
 metadata: 
   name: frontend-svc
 spec:
   selector:
     type: frontend
   ports:
     - name: http
       port: 80
       nodePort: 30080
   type: NodePort

Depois faça o deploy
 kubectl create -f deployments/frontend-dp.yaml  --save-config --record

e ative o serviço
 kubectl create -f services/frontend-dp.yaml  --save-config --record
Para exibir o ip 
 mikikube ip
Para exibir o ip e a porta digite
 minikube service frontend-svc --url

Faça o nat para acessar a porta 
 iptables -t nat -A PREROUTING -p tcp -s 0/0 -d 10.200.100.119 --dport 80 -j DNAT --to 192.168.49.2:30080
 iptables -t filter -A FORWARD -p tcp -s 0/0 -d 192.168.49.2 --dport 30080 -j ACCEPT

=Instalando KUBEADM e Configurando o Cluster=
==Configurando DNS==
Adicione o arquivo host o dns de cada um nano /etc/hosts 
 172.16.50.10  k8s-master
 172.16.50.11  worker01
 172.16.50.12  worker02

Teste o ping 
 ping -c 3 k8s-master
 ping -c 3 worker01
 ping -c 3 worker02
==Desative o Swap==
 swapon -s = Verifica o swap
 swapoff -a = Desativa o swap

Para desativar o swap em definitivo vá em /etc/fstab
 UUID=e29989df-60dd-4615-a85a-3b32ee22bcdf /               ext4    errors=remount-ro 0       1
 # swap was on /dev/sda5 during installation
 #UUID=16ad913c-7625-40dd-a06b-cd91f5f71df8 none            swap    sw              0       0
 /dev/sr0        /media/cdrom0   udf,iso9660 user,noauto     0       0

Reinicie as máquinas
 reboot now
==Instalando Kubeadm==
Instale o pacote:
 apt install -y apt-transport-https curl gnupg
Adicione as chaves
 curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | apt-key add -
Adicione o repositório em nano /etc/apt/sources.list
 deb http://apt.kubernetes.io/ kubernetes-xenial main
Instale os pacotes abaixo:
 apt update && apt install -y kubeadm kubelet kubectl

== Atualize as configuracoes de rede ==
 cat >>/etc/sysctl.d/kubernetes.conf<<EOF
 net.bridge.bridge-nf-call-ip6tables = 1
 net.bridge.bridge-nf-call-iptables = 1
 EOF
 sysctl --system

== Instale o Docker ==

* [https://wikiwfs.pmh.com.br/index.php/Docker#Instalacao Instalcao do Docker]
==Inicialize o Cluste Master ==
Caso ocorra algum problema segue o link de como corrigir  https://stackoverflow.com/questions/67606941/kubeadm-init-failing-while-initializing-a-kubernetes-cluster

Com o seguinte comando
  comando antigo kubeadm init --apiserver-advertise-address=172.16.50.10 --pod-network-cidr=10.244.10.0/16  --ignore-preflight-errors=all
  comando novo kubeadm init --apiserver-advertise-address $(hostname -i) --ignore-preflight-errors=all
 --apiserver-advertise-address = IP do master
Depois digite os seguintes comandos:
 mkdir -p $HOME/.kube
 sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
 sudo chown $(id -u):$(id -g) $HOME/.kube/config
Baixe o Calico network
 kubectl --kubeconfig=/etc/kubernetes/admin.conf create -f https://docs.projectcalico.org/v3.14/manifests/calico.yaml
Para ver o comando que executará o cluster nas outras máquinas
 
 kubeadm token create --print-join-command

Quando reiniciar a máquina e kubernetes estiver com problemas execute  o seguinte comando:
 kubectl cluster-info

==Copiando as chaves para todas as máquinas ==
Crie uma pasta:
 mkdir ~/.kube
Copie o arquivo do servidor master
 scp root@172.16.50.10:/etc/kubernetes/admin.conf ~/.kube/config
Realize os teste
 kubectl cluster-info
 kubectl version --short
 kubectl get nodes

A chave poderá ser copiada tanto para o root quanto para os usuários comuns

Copiando a chave opção 2
Na máquina master rode os comandos
 sudo kubeadm token list
E pegue o token que apresentar The default...
 TOKEN                     TTL         EXPIRES                USAGES                   DESCRIPTION                                                
 EXTRA GROUPS
 nlwsci.prysybrlga4n2o7g   23h         2022-03-03T15:37:03Z   authentication,signing   The default bootstrap token generated by 'kubeadm 
 init'.   system:bootstrappers:kubeadm:default-node-token
 xgpxe1.q8ceo9z3jnwohqkh   23h         2022-03-03T15:38:48Z   authentication,signing   <none>                                                   
 system:bootstrappers:ku

Gere a chave
 openssl x509 -pubkey -in /etc/kubernetes/pki/ca.crt |
 openssl rsa -pubin -outform der 2>/dev/null |
 openssl dgst -sha256 -hex | sed 's/^.* //'

No node copie a chave e o token da mesma foram abaixo. k8s-master6:6443 e o servidor master

 sudo kubeadm join --token nlwsci.prysybrlga4n2o7g  k8s-master:6443 --discovery-token-ca-cert-hash sha256:cfb441fd2c11ffc3c77255e1b8e7e842fb62fd7b7407e708a87c4e3e059609f2
