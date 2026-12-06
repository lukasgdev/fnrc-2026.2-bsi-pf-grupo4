# Hostname e /etc/hosts

## 1. Configuração do hostname

Aqui devemos cofigurar o Hostname de cada VM através do comando:

**Comando executado:**

```bash
sudo hostnamectl set-hostname g4-pcX-vmY.grupo4.bsi-26-2.maceio.lab aqui
```

Será usado como exemplo o Computador 4 e sua VM 1.

Após a configuração do Hostname podemos conferir se foi aplicado usando o comando `hostname`

**Comando executado:**

```bash
hostname
```

**Evidência (`g4-pc4-vm1` — hostname aplicado):**

<img width="768" height="48" alt="image" src="https://github.com/user-attachments/assets/259998e4-a162-45ac-8a33-18f3e6deef89" />

---

## 2. Configuração do /etc/hosts

Após essa configuração, devemos configurar nosso `/etc/hosts`

Primeiro abriremos o arquivo com:

**Comando executado:**

```bash
sudo nano /etc/hosts
```

Iremos encontrar o arquivo deste modo, é assim que ele se parece a primeira vez que abrimos

**Evidência (`g4-pc4-vm1` — `/etc/hosts` original):**

<img width="803" height="605" alt="image" src="https://github.com/user-attachments/assets/85cc5bbe-1e44-4c5e-8f4b-a8dda2d6a418" />

Devemos então editar o arquivo para que ele contenha os FQDN das VMs do grupo

**Evidência (`g4-pc4-vm1` — `/etc/hosts` com os FQDN das VMs do grupo):**

<img width="802" height="599" alt="image" src="https://github.com/user-attachments/assets/ce5b6a09-63cb-4c3d-b419-aa67b8a877c7" />

Com isso alterado, salvamos o arquivo com Ctrl + O e saimos do nano com Ctrl + X

---

## 3. Verificação

Podemos conferir as alterações com o comando `getent hosts`, que deve mostrar a mesma listagem presente em `/etc/hosts`

**Comando executado:**

```bash
getent hosts
```

**Evidência (`g4-pc4-vm1` — saída do `getent hosts`):**

<img width="528" height="148" alt="image" src="https://github.com/user-attachments/assets/5d2d3daf-b724-4128-97e1-d5bd1a5b845f" />

---

[⬅️ Voltar para configuração do netplan e Ip estático](04-rede-netplan.md)
