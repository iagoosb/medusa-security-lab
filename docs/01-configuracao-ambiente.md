# 01 — Configuração do Ambiente

## 1. Visão geral

O laboratório foi desenvolvido utilizando máquinas virtuais no VirtualBox, com o objetivo de estudar e simular cenários de auditoria de segurança em um ambiente controlado.

A infraestrutura é composta por duas máquinas virtuais conectadas por uma rede Host-only, permitindo a comunicação entre o sistema utilizado para os testes e a máquina vulnerável.

## 2. Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| VirtualBox | Virtualização dos sistemas |
| Kali Linux | Máquina utilizada para os testes de segurança |
| Metasploitable 2 | Ambiente vulnerável para experimentação |
| DVWA | Aplicação web vulnerável para testes de autenticação |
| Host-only | Comunicação privada entre as máquinas virtuais |

## 3. Configuração das máquinas virtuais

### 3.1. Máquina atacante — Kali Linux

Sistema utilizado para executar ferramentas de reconhecimento, enumeração e auditoria de autenticação.

- **Sistema:** Kali Linux
- **Endereço IP:** `192.168.56.102`
- **Virtualizador:** VirtualBox
- **Interface de rede:** Host-only

### 3.2. Máquina alvo — Metasploitable 2

Sistema utilizado como alvo dos testes, disponibilizando serviços e aplicações vulneráveis para fins educacionais.

- **Sistema:** Metasploitable 2
- **Endereço IP:** `192.168.56.101`
- **Virtualizador:** VirtualBox
- **Interface de rede:** Host-only
- **Aplicação web:** DVWA

## 4. Configuração de rede

As duas máquinas virtuais foram configuradas utilizando o modo de rede Host-only do VirtualBox.

Essa configuração permite a comunicação entre as máquinas dentro de uma rede privada, sem expor diretamente os serviços vulneráveis à rede pública.

A conectividade entre as máquinas foi verificada com sucesso utilizando o comando `ping`.

| Máquina | Endereço IP |
|---|---|
| Kali Linux | `192.168.56.102` |
| Metasploitable 2 | `192.168.56.101` |

## 5. Aplicação web vulnerável

O DVWA (Damn Vulnerable Web Application) está instalado na máquina Metasploitable 2.

A aplicação foi utilizada para estudar o funcionamento de formulários de autenticação, inspecionar requisições HTTP e avaliar a compatibilidade do módulo `web-form` do Medusa com o comportamento de autenticação da aplicação.

## 6. Experimentos realizados

O laboratório foi utilizado para desenvolver os seguintes experimentos:

- Reconhecimento de portas e serviços utilizando Nmap.
- Simulação de tentativas de autenticação contra o serviço FTP.
- Inspeção e testes de autenticação no DVWA.
- Enumeração de usuários e compartilhamentos SMB.
- Simulação de Password Spraying utilizando Medusa.
- Validação manual de credenciais identificadas.
- Análise dos resultados e estudo de medidas de mitigação.

## 7. Considerações de segurança

Todos os experimentos foram realizados em máquinas virtuais destinadas a estudos de segurança da informação.

Os testes possuem finalidade exclusivamente educacional e são restritos ao ambiente controlado do laboratório.

Nenhuma técnica apresentada deve ser utilizada contra sistemas sem autorização.