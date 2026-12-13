# 3 — Análise do serviço FTP

## 1. Identificação do serviço

Durante o reconhecimento com Nmap, foi identificado um serviço FTP na porta `21/tcp`, executando o **vsFTPd 2.3.4**.

## 2. Teste de conexão e autenticação manual

Foi realizada uma conexão manual com o servidor FTP utilizando o comando:

```bash
ftp 192.168.56.101 21
```

Foram utilizadas as credenciais disponibilizadas no ambiente de laboratório:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

**Resultado:** autenticação realizada com sucesso (`230 Login successful`).

O servidor também informou sua identificação:

```text
220 (vsFTPd 2.3.4)
```

## 3. Verificação de acesso

Após a autenticação, foram executados os comandos `ls` e `pwd`.

**Resultado do comando `ls`:**

```text
drwxr-xr-x    6 1000     1000         4096 Apr 28  2010 vulnerable
```

**Resultado do comando `pwd`:**

```text
Remote directory: /home/msfadmin
```

Foi possível listar o conteúdo do diretório remoto e confirmar que o usuário estava acessando `/home/msfadmin`.

## 4. Teste automatizado com Medusa

Para verificar a possibilidade de identificar credenciais válidas por meio de tentativas automatizadas, foi utilizado o Medusa com o módulo FTP.

Foram preparados dois arquivos:

- `users.txt`: lista de usuários para o teste.
- `senhas.txt`: lista de senhas para o teste.

**Comando utilizado:**

```bash
medusa -h 192.168.56.101 -U ~/medusa-lab/users.txt -P ~/medusa-lab/senhas.txt -M ftp -t 6
```

### Parâmetros utilizados

| Parâmetro | Descrição |
|---|---|
| `-h` | Endereço IP do alvo |
| `-U` | Arquivo contendo os usuários |
| `-P` | Arquivo contendo as senhas |
| `-M ftp` | Módulo de autenticação FTP |
| `-t 6` | Quantidade de tarefas simultâneas |

### Resultado

Durante a execução, o Medusa identificou uma combinação válida de credenciais:

```text
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

O resultado confirmou a identificação da mesma combinação de usuário e senha utilizada anteriormente na autenticação manual.

## 5. Análise dos resultados

O teste demonstrou que o Medusa conseguiu identificar credenciais válidas no serviço FTP utilizando as listas fornecidas.

A utilização da mesma combinação de credenciais na autenticação manual e no teste automatizado permitiu confirmar o resultado por dois métodos diferentes.

## 6. Evidências

- `03-ftp-conexao.png`: demonstra a conexão FTP, autenticação manual e verificação do diretório remoto.
- `04-medusa-ftp.png`: apresenta a execução do Medusa e a identificação das credenciais válidas.

## 7. Conclusão

A análise identificou um serviço FTP acessível na porta 21, executando vsFTPd 2.3.4.

Foi possível realizar autenticação manual, consultar o diretório remoto e, posteriormente, identificar automaticamente uma combinação válida de credenciais utilizando o Medusa.

O teste evidencia o risco associado à utilização de credenciais fracas ou previsíveis em serviços de rede.
