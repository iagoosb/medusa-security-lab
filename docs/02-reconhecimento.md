# 02 — Reconhecimento

## 1. Objetivo

Esta etapa tem como objetivo identificar os serviços e as portas disponíveis na máquina Metasploitable 2, utilizando a ferramenta Nmap.

O reconhecimento permite compreender quais serviços estão ativos no ambiente e identificar possíveis pontos de interesse para os testes posteriores.

## 2. Ferramenta utilizada

**Nmap 7.99 (Network Mapper)**

Ferramenta de código aberto utilizada para descoberta de dispositivos, identificação de portas abertas e reconhecimento de serviços em uma rede.

## 3. Verificação de conectividade

Foi realizado um teste de conectividade entre a máquina atacante (Kali Linux) e a máquina alvo (Metasploitable 2), utilizando o comando `ping`.

**Comando utilizado:**

```bash
ping -c 4 192.168.56.101
```

**Resultado:**

O teste foi concluído com sucesso. Os quatro pacotes enviados receberam resposta da máquina de destino, sem nenhuma perda de pacotes.

**Estatísticas do teste:**

| Métrica | Resultado |
|---|---|
| Pacotes enviados | 4 |
| Pacotes recebidos | 4 |
| Pacotes perdidos | 0 |
| Perda de pacotes | 0% |
| Latência mínima | 0,700 ms |
| Latência média | 0,746 ms |
| Latência máxima | 0,791 ms |

O resultado confirma a comunicação entre o Kali Linux (`192.168.56.102`) e o Metasploitable 2 (`192.168.56.101`) dentro da rede Host-only.

## 4. Identificação de portas e serviços

Após confirmar a conectividade, foi realizada uma varredura utilizando o Nmap com a opção `-sV`, responsável por tentar identificar os serviços e suas versões nas portas encontradas.

**Comando utilizado:**

```bash
nmap -sV 192.168.56.101
```

### 4.1. Resultado da varredura

Durante a execução, foram identificadas 23 portas TCP abertas e 977 portas fechadas entre as 1.000 portas verificadas.

| Porta | Estado | Serviço | Versão identificada |
|---|---|---|---|
| 21 | Aberta | FTP | vsftpd 2.3.4 |
| 22 | Aberta | SSH | OpenSSH 4.7p1 |
| 23 | Aberta | Telnet | Linux telnetd |
| 25 | Aberta | SMTP | Postfix smtpd |
| 53 | Aberta | DNS | ISC BIND 9.4.2 |
| 80 | Aberta | HTTP | Apache 2.2.8 |
| 111 | Aberta | RPC | rpcbind 2 |
| 139 | Aberta | SMB | Samba 3.X–4.X |
| 445 | Aberta | SMB | Samba 3.X–4.X |
| 512 | Aberta | rexec | netkit rexecd |
| 513 | Aberta | login | — |
| 514 | Aberta | shell | Netkit rshd |
| 1099 | Aberta | Java RMI | GNU Classpath |
| 1524 | Aberta | Bindshell | — |
| 2049 | Aberta | NFS | 2–4 |
| 2121 | Aberta | FTP | ProFTPD 1.3.1 |
| 3306 | Aberta | MySQL | 5.0.51a |
| 5432 | Aberta | PostgreSQL | 8.3.x |
| 5900 | Aberta | VNC | Protocolo 3.3 |
| 6000 | Aberta | X11 | — |
| 6667 | Aberta | IRC | UnrealIRCd |
| 8009 | Aberta | AJP13 | Apache JServ 1.3 |
| 8180 | Aberta | HTTP | Apache Tomcat |

*As versões apresentadas correspondem às informações identificadas pelo Nmap durante a varredura. Algumas identificações são genéricas ou estimadas.*

### 4.2. Serviços relevantes para os experimentos

A varredura identificou os serviços necessários para os cenários propostos no desafio:

- **FTP:** portas 21 e 2121, disponibilizando os serviços vsftpd e ProFTPD.
- **HTTP:** porta 80, disponibilizando o servidor Apache, utilizado para acessar a aplicação DVWA.
- **SMB:** portas 139 e 445, disponibilizando o serviço Samba, utilizado nos testes de enumeração e autenticação.

Além desses serviços, foram identificadas outras portas abertas, que poderão servir como referência para estudos futuros.

## 5. Análise dos resultados

O reconhecimento demonstrou que a máquina Metasploitable 2 disponibiliza diversos serviços de rede, incluindo FTP, HTTP e SMB.

A identificação desses serviços permitiu direcionar os experimentos posteriores de auditoria de autenticação.

A presença de diferentes serviços também demonstra a importância de realizar um reconhecimento inicial antes de iniciar testes específicos de segurança.

## 6. Evidências

- `01-ping-conectividade.png`: demonstra a comunicação entre as máquinas virtuais.
- `02-nmap-reconhecimento.png`: apresenta o resultado da identificação de portas e serviços.

## 7. Conclusão

O reconhecimento constitui uma etapa importante de uma auditoria de segurança, pois permite identificar os serviços disponíveis antes da realização de testes específicos.

Os resultados desta etapa serviram como referência para os experimentos posteriores do laboratório.