# Hostname e /etc/hosts

Aqui devemos cofigurar o Hostname de cada VM através do comando:
sudo hostnamectl set-hostname seuhostname aqui

Será usado como exemplo o Computador 4 e sua VM 1.

Após a configuração do Hostname podemos conferir se foi aplicado usando o comando hostname

<img width="768" height="48" alt="image" src="https://github.com/user-attachments/assets/259998e4-a162-45ac-8a33-18f3e6deef89" />

Após essa configuração, devemos configurar nosso /etc/hosts

Primeiro abriremos o arquivo com sudo nano /etc/hosts

Iremos encontrar o arquivo deste modo, é assim que ele se parece a primeira vez que abrimos

<img width="803" height="605" alt="image" src="https://github.com/user-attachments/assets/85cc5bbe-1e44-4c5e-8f4b-a8dda2d6a418" />

Devemos então editar o arquivo para que ele contenha os FQDN das VMs do grupo

<img width="800" height="603" alt="image" src="https://github.com/user-attachments/assets/29383f1b-c5bd-4ac7-beb4-c7f072855589" />

Com ele aberto devemos apagar as linhas que não contém o FQDN e adicionar um comentário sobre as informações do grupo

<img width="802" height="599" alt="image" src="https://github.com/user-attachments/assets/ce5b6a09-63cb-4c3d-b419-aa67b8a877c7" />

Com isso alterado, salvamos o arquivo com Ctrl + O e saimos do nano com Ctrl + X

Podemos conferir as alterações com o comando getent hosts, que deve mostrar a mesma listagem presente em /etc/hosts

<img width="528" height="148" alt="image" src="https://github.com/user-attachments/assets/5d2d3daf-b724-4128-97e1-d5bd1a5b845f" />



[⬅️ Voltar para configuração do netplan e Ip estático](04-rede-netplan.md)
