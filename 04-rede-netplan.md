# Configuração de Rede em Modo Ponte e IP Estático — Grupo 4
 
## 1. Padronização e planejamento
 
Por padrão, o VirtualBox cria as máquinas virtuais com o adaptador de rede em modo **NAT**. Nesse modo, a VM fica isolada atrás de um roteador virtual interno, com o IP privado `10.0.2.15`, e não pode ser acessada diretamente pelas outras máquinas do laboratório. Para que as VMs do Grupo 4 participem da rede física do IFAL, trocamos o adaptador para o modo **Placa em Ponte (Bridged Adapter)** e configuramos um **endereço IP estático** com o **Netplan**, o gerenciador de rede do Ubuntu Server.
 

 
## 2. Adaptador de rede em modo ponte no VirtualBox
 
Antes de mexer na configuração do Ubuntu, alteramos a placa de rede virtual no próprio VirtualBox. No modo ponte, a interface `enp0s3` da VM é ligada diretamente à placa de rede física do computador hospedeiro. Assim, a VM passa a se comportar como mais um computador conectado ao switch do laboratório.
 
**Configuração aplicada** (*Settings → Network → Adapter 1*):
 
* **Enable Network Adapter:** marcado
* **Attached to:** `Bridged Adapter` (Placa em Ponte)
* **Name:** `Realtek PCIe GbE Family Controller` (placa física do PC4 ligada ao cabo de rede)
* **Virtual Cable Connected:** marcado
 
**Evidência (`g4-pc4-vm1` — adaptador 1 em modo Bridged Adapter):**
 
![Adaptador de rede em modo ponte na g4-pc4-vm1](imagens/g4-pc4-vm1_virtualbox-bridge.png)
 
 
---
 
## 3. Preparação do Netplan
 
O Netplan lê a configuração de rede a partir de arquivos YAML na pasta `/etc/netplan/`. Listando essa pasta, identificamos que o instalador do Ubuntu Server havia criado o arquivo **`50-cloud-init.yaml`**.
 
Esse arquivo é gerado pelo **cloud-init**, que pode reescrevê-lo durante a inicialização do sistema e desfazer a configuração estática. Por isso, seguindo a instrução do próprio comentário no topo do arquivo, desativamos a configuração de rede do cloud-init. Para isso, criamos o arquivo `99-disable-network-config.cfg` com o comando `tee`, que grava a saída do `echo` em um arquivo protegido usando `sudo`. Depois, conferimos o conteúdo com `cat`.
 
**Comandos executados:**
 
```bash
ls /etc/netplan/
echo "network: {config: disabled}" | sudo tee /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
cat /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg
```
 
**Evidência (`g4-pc4-vm1` — arquivo de configuração do Netplan):**
 
![Listagem da pasta /etc/netplan na g4-pc4-vm1](imagens/g4-pc4-vm1_ls-netplan.png)
 
**Evidência (`g4-pc4-vm1` — desativação da rede do cloud-init):**
 
![Desativação da configuração de rede do cloud-init na g4-pc4-vm1](imagens/g4-pc4-vm1_cloud-init-disable.png)
 
---
 
## 4. Configuração do IP
 
Abrimos o arquivo `50-cloud-init.yaml` no editor `nano`, com privilégios de administrador.
 
**Comando executado:**
 
```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```
 Então devemos alterar o IP referente a cada máquina 
 VM	PC	Hostname	Interface / modo	IP / máscara	FQDN
VM1	PC1	g4-pc1-vm1	enp0s3 · Bridge	192.168.26.65/28	g4-pc1-vm1.grupo4.bsi-26-2.maceio.lab
VM2	PC1	g4-pc1-vm2	enp0s3 · Bridge	192.168.26.66/28	g4-pc1-vm2.grupo4.bsi-26-2.maceio.lab
VM3	PC2	g4-pc2-vm1	enp0s3 · Bridge	192.168.26.67/28	g4-pc2-vm1.grupo4.bsi-26-2.maceio.lab
VM4	PC2	g4-pc2-vm2	enp0s3 · Bridge	192.168.26.68/28	g4-pc2-vm2.grupo4.bsi-26-2.maceio.lab
VM5	PC3	g4-pc3-vm1	enp0s3 · Bridge	192.168.26.69/28	g4-pc3-vm1.grupo4.bsi-26-2.maceio.lab
VM6	PC3	g4-pc3-vm2	enp0s3 · Bridge	192.168.26.70/28	g4-pc3-vm2.grupo4.bsi-26-2.maceio.lab
VM7	PC4	g4-pc4-vm1	enp0s3 · Bridge	192.168.26.71/28	g4-pc4-vm1.grupo4.bsi-26-2.maceio.lab
VM8	PC4	g4-pc4-vm2	enp0s3 · Bridge	192.168.26.72/28	g4-pc4-vm2.grupo4.bsi-26-2.maceio.lab
 
**Comandos executados:**
 
```bash
sudo cat /etc/netplan/50-cloud-init.yaml
sudo netplan apply
```
 
> **Comportamento durante a execução:** o `netplan apply` exibiu o aviso `WARNING:root:Cannot call Open vSwitch: ovsdb-server.service is not running.`. Esse aviso pode ser ignorado: o Netplan tenta consultar o Open vSwitch (um switch virtual que esta rede não usa) mesmo quando ele não está instalado. A configuração foi aplicada normalmente.
 
**Evidência (`g4-pc4-vm1` — conferência e aplicação da configuração):**
 
![Conferência do arquivo e netplan apply na g4-pc4-vm1](imagens/g4-pc4-vm1_netplan-apply.png)
 
---
 
## 6. Verificação do endereço e das rotas
 
Para confirmar que a configuração foi aplicada, consultamos a interface com o `ip addr show` e a tabela de rotas com o `ip route`.
 
**Comandos executados:**
 
```bash
ip addr show enp0s3
ip route
```
 
> **Comportamento durante a execução:** a interface `enp0s3` aparece com estado `UP` e endereço `inet 172.20.23.1/22`, e a rota padrão aparece como `default via 172.20.20.1 dev enp0s3 proto static`. O MAC mostrado em `link/ether` (`08:00:27:f3:51:80`) é o mesmo configurado no VirtualBox, o que confirma que a interface configurada é a placa em ponte.
 
**Evidência (`g4-pc4-vm1` — endereço IP e rotas aplicados):**
 
![Endereço IP e rotas da g4-pc4-vm1](imagens/g4-pc4-vm1_ip-addr-route.png)
 
---
 
## 7. Testes de conectividade
 
Com a VM configurada, fizemos testes nos dois sentidos entre o host (Windows) e a VM, e testes de saída para a internet com o `traceroute`. O `traceroute` mostra cada roteador (*salto*) pelo caminho até o destino.
 
### 7.1 Ping do host para a VM
 
O mesmo `ping` da Seção 3 foi repetido no PowerShell do PC4. Agora a VM ocupa o endereço e deve responder.
 
**Comando executado:**
 
```powershell
ping 172.20.23.1
```
 
**Evidência (PC4 — ping do host para a `g4-pc4-vm1`):**
 
<!-- PENDENTE (laboratório): print do PowerShell com `ping 172.20.23.1` respondendo, 0% de perda. -->
![Ping do PC4 para a g4-pc4-vm1](imagens/g4-pc4_ping-host-vm.png)
 
### 7.2 Ping da VM para o host
 
Primeiro, consultamos o IP do PC4 com o `ipconfig` (campo *IPv4 Address* do adaptador Ethernet). Depois, fizemos o `ping` a partir da VM. A opção `-c 4` limita o teste a 4 pacotes, igual ao comportamento padrão do Windows.
 
**Comandos executados:**
 
```powershell
ipconfig
```
 
```bash
ping -c 4 <IP_do_PC4>
```
 
> **Observação:** o firewall do Windows bloqueia o ping de entrada por padrão. Se a VM não receber respostas, a regra de ICMP precisa ser liberada no host.
 
**Evidência (PC4 — endereço IP do host):**
 
<!-- PENDENTE (laboratório): print do ipconfig destacando o IPv4 do adaptador Ethernet, na faixa 172.20.20.x a 172.20.23.x. -->
![ipconfig do PC4](imagens/g4-pc4_ipconfig.png)
 
**Evidência (`g4-pc4-vm1` — ping da VM para o host):**
 
<!-- PENDENTE (laboratório): print da VM com `ping -c 4 <IP_do_PC4>`, 0% packet loss. -->
![Ping da g4-pc4-vm1 para o PC4](imagens/g4-pc4-vm1_ping-vm-host.png)
 
 
---
 
[Voltar para criação dos usuários](03-usuarios.md)
