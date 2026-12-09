# 🌐 Estudo de Telnet: Configuração e Acesso Remoto

Este repositório documenta um laboratório prático de redes focado na configuração do protocolo **Telnet** para acesso remoto, definição de senhas de segurança e estabelecimento de conectividade básica entre um **Switch** e um **Roteador**.

---

## 📋 Objetivos do Laboratório

* Configurar endereçamento IP básico em interfaces de rede.
* Estabelecer a comunicação direta entre um Switch e um Roteador.
* Habilitar e configurar linhas virtuais (`VTY`) para acesso remoto via Telnet.
* Implementar camadas básicas de autenticação por senha (`enable secret` e senha de linha).
* Testar e validar o acesso remoto entre os dispositivos.

---

## 🛠️ Topologia e Equipamentos

Para reproduzir este cenário (ex: no **Cisco Packet Tracer**), utilize os seguintes dispositivos:

* **1x Roteador** (ex: Cisco 1941 ou 2911)
* **1x Switch** (ex: Cisco 2960)
* **1x Cabo Direto (Copper Straight-Through)** conectando a interface `FastEthernet 0/1` do Switch à `GigabitEthernet 0/0` do Roteador.

### Tabela de Endereçamento IP

| Dispositivo | Interface | Endereço IP | Máscara de Sub-rede | Gateway Padrão |
| :--- | :--- | :--- | :--- | :--- |
| **Roteador** | `GigabitEthernet 0/0` | `192.168.1.1` | `255.255.255.0` | N/A |
| **Switch** | `VLAN 1` | `192.168.1.2` | `255.255.255.0` | `192.168.1.1` |

---

## ⚙️ Passo a Passo da Configuração

### 1. Configuração do Roteador (Servidor Telnet)

Acesse a CLI do roteador e aplique os comandos abaixo para configurar o IP da interface, a senha privilegiada e o acesso via Telnet:

```cisco
Router> enable
Router# configure terminal
Router(config)# hostname R1

! Configurando a interface de rede
R1(config)# interface gigabitEthernet 0/0
R1(config-if)# ip address 192.168.1.1 255.255.255.0
R1(config-if)# no shutdown
R1(config-if)# exit

! Definindo senha para o modo privilegiado (obrigatório para acesso remoto)
R1(config)# enable secret cisco123

! Configurando o acesso Telnet nas linhas VTY (0 a 4)
R1(config)# line vty 0 4
R1(config-line)# password telnet123
R1(config-line)# login
R1(config-line)# transport input telnet
R1(config-line)# exit

! Salvando as configurações
R1# write memory
```

### 2. Configuração do Switch (Cliente de Teste)

Configure um endereço IP de gerenciamento na `VLAN 1` do Switch para que ele consiga se comunicar na mesma rede do Roteador:

```cisco
Switch> enable
Switch# configure terminal
Switch(config)# hostname SW1

! Configurando o IP de gerenciamento do Switch
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit

! Definindo o Gateway Padrão (opcional para mesma rede, boa prática)
SW1(config)# ip default-gateway 192.168.1.1

! Salvando as configurações
SW1# write memory
```

---

## 🧪 Testes e Validação

1. **Teste de Conectividade (Ping):**
   No terminal do Switch (`SW1`), teste a comunicação com o Roteador (`R1`):
   ```cisco
   SW1# ping 192.168.1.1
   ```
   *(O resultado esperado é uma taxa de sucesso de 80% a 100%).*

2. **Acesso Remoto via Telnet:**
   Ainda no Switch (`SW1`), inicie a sessão Telnet para o IP do Roteador:
   ```cisco
   SW1# telnet 192.168.1.1
   ```
   * Digite a senha da linha VTY (`telnet123`) quando solicitado.
   * Digite `enable` e insira a senha privilegiada (`cisco123`) para obter controle total do roteador.

---

## ⚠️ Nota de Segurança

> **Atenção:** O protocolo **Telnet** trafega dados e senhas em **texto claro** (sem criptografia), sendo vulnerável a interceptações na rede. Este laboratório tem fins estritamente educacionais. Em ambientes de produção reais, utilize sempre o protocolo **SSH (Secure Shell)**.
