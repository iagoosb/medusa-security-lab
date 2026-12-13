# 04 — Teste de autenticação no DVWA

## 1. Objetivo

Realizar testes de autenticação na aplicação Damn Vulnerable Web Application (DVWA), utilizando o Medusa para avaliar a possibilidade de identificar credenciais válidas por meio de um formulário de login HTTP.

O teste foi realizado em um ambiente virtual isolado, utilizando o Kali Linux como máquina de testes e o Metasploitable 2 como alvo.

## 2. Identificação do formulário

A aplicação DVWA estava disponível no endereço:

```text
http://192.168.56.101/dvwa/
```

Inicialmente, foi acessada a página de login e utilizada a ferramenta de desenvolvedor do navegador (F12), na aba Network, para inspecionar a requisição enviada durante uma tentativa de autenticação.

Foi identificado que o formulário utiliza o método HTTP POST e envia os seguintes campos:

| Campo | Descrição |
|---|---|
| username | Nome de usuário |
| password | Senha |
| Login | Botão de envio do formulário |

Exemplo dos dados enviados:

```text
username=1234&password=1234&Login=Login
```

A análise permitiu identificar o endereço e os parâmetros necessários para reproduzir a requisição.

## 3. Teste com o Medusa

Foi utilizada a versão 2.3 do Medusa, com o módulo `web-form`, para tentar automatizar as tentativas de autenticação no formulário do DVWA.

Com base nos parâmetros identificados, foi executado o seguinte comando:

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M web-form \
-m FORM:/dvwa/login.php \
-m FORM-DATA:"POST?username=&password=&Login=Login" \
-m DENY-SIGNAL:"Login failed" -t 10
```

Durante a execução, o Medusa apresentou erros relacionados ao código HTTP 302:

```text
ERROR: ... error code 302
```

O erro impediu que o teste automatizado fosse concluído corretamente. Portanto, os resultados dessa execução não foram considerados evidência de credenciais válidas.

## 4. Validação manual das credenciais

Para verificar o comportamento do formulário independentemente do Medusa, foram realizados testes manuais com o usuário `admin`.

As credenciais `admin:password` foram confirmadas por meio do acesso à aplicação.

Em seguida, foi utilizada a ferramenta `curl` para inspecionar as respostas HTTP e comparar o comportamento do servidor diante de credenciais válidas e inválidas.

### 4.1. Tentativa com credenciais válidas

```bash
curl -i -b cookies.txt -c cookies.txt \
-d "username=admin&password=password&Login=Login" \
http://192.168.56.101/dvwa/login.php
```

Resposta relevante:

```text
HTTP/1.1 302 Found
Location: index.php
```

O servidor redirecionou a requisição para `index.php`, comportamento observado após uma autenticação bem-sucedida.

### 4.2. Tentativa com credenciais inválidas

```bash
curl -i -b cookies.txt -c cookies.txt \
-d "username=admin&password=pass123&Login=Login" \
http://192.168.56.101/dvwa/login.php
```

Resposta relevante:

```text
HTTP/1.1 302 Found
Location: login.php
```

Nesse caso, o servidor redirecionou a requisição de volta para `login.php`, indicando que a autenticação não foi aceita.

### 4.3. Comparação das respostas

| Situação | Código HTTP | Cabeçalho Location |
|---|---|---|
| Credenciais válidas | 302 Found | index.php |
| Credenciais inválidas | 302 Found | login.php |

A comparação demonstrou que o DVWA utiliza destinos diferentes de redirecionamento para indicar o resultado da autenticação. Portanto, o código HTTP 302, isoladamente, não permite determinar se as credenciais são válidas.

## 5. Análise dos resultados

Os testes permitiram identificar o funcionamento do formulário de autenticação, compreender a estrutura da requisição POST e confirmar manualmente credenciais válidas.

Entretanto, o Medusa 2.3, utilizando o módulo `web-form`, apresentou erros ao lidar com as respostas HTTP 302 retornadas pela aplicação. Dessa forma, não foi possível concluir o teste automatizado com essa configuração.

É importante destacar que as mensagens de sucesso exibidas nas tentativas anteriores com parâmetros incorretos não foram consideradas resultados confiáveis.

## 6. Evidências

- `05-dvwa-request.png` — Apresenta a inspeção da requisição POST enviada pelo formulário de login do DVWA.

## 7. Conclusão

O teste permitiu compreender melhor o funcionamento de formulários de autenticação HTTP, a utilização de requisições POST e a interpretação das respostas e dos redirecionamentos do servidor.

Embora o teste automatizado com o Medusa não tenha sido concluído, a investigação permitiu identificar uma dificuldade de compatibilidade entre o módulo utilizado e o comportamento de autenticação do DVWA nessa configuração.

A validação manual com `curl` confirmou a diferença entre as respostas para credenciais válidas e inválidas, permitindo documentar o comportamento da aplicação com base em evidências observáveis.