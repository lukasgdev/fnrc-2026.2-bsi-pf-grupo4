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
 Então devemos alterar o IP referente a cada máquina. 
 
 Usando o Computador 4 e a VM 1 dele como exemplo, colocamos o seguinte IP no arquivo:
 192.168.26.71/28
 
 <img width="799" height="601" alt="image" src="https://github.com/user-attachments/assets/2c3da417-7c74-40dd-bf97-17246dad92ae" />
 
 Então salvamos o arquivo com Ctrl + O e fechamos o nano com Ctrl + X

 Após essa alteração as novas configurações devem ser aplicadas, fazemos isso com:
 
 
```bash
sudo netplan apply
ip route #para checar se a cofiguração foi aplicada
```
<img width="608" height="69" alt="image" src="https://github.com/user-attachments/assets/3664bd37-fee1-430e-b2b1-362e3b6bc77a" />

Com isso as VMs estão em Modo Bridged (Placa em Ponte) e com seus IPs estáticos configurados.

---
 
[⬅️ Voltar para criação dos usuários](03-usuarios.md) • [Avançar para configuração de hostname e hosts ➡️](05-hostname-e-hosts.md)
