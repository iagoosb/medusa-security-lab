# Medusa Security Lab

Laboratório prático de estudos em cibersegurança, desenvolvido como parte do desafio do curso **Santander - Cibersegurança do Zero à Prática**, oferecido pela [DIO](https://www.dio.me/).

O projeto tem como foco o reconhecimento de serviços, a auditoria de autenticação e a simulação controlada de ataques utilizando Kali Linux e Medusa, em um ambiente virtual isolado.

## Objetivo

Compreender o funcionamento de ataques de força bruta e Password Spraying, identificar possíveis fragilidades em mecanismos de autenticação e analisar medidas de prevenção e mitigação.

## Ambiente utilizado

- **Kali Linux:** sistema utilizado para executar as ferramentas de auditoria.
- **Metasploitable 2:** máquina virtual vulnerável utilizada como alvo dos testes.
- **DVWA:** aplicação web vulnerável utilizada para simulações de autenticação.
- **VirtualBox:** ferramenta de virtualização utilizada para configurar o laboratório.
- **Medusa:** ferramenta utilizada para automatizar tentativas de autenticação.
- **Nmap:** ferramenta utilizada para reconhecimento de portas e serviços.
- **enum4linux:** ferramenta utilizada para enumeração de informações do serviço SMB.

## Cenários estudados

1. **FTP:** reconhecimento do serviço e simulação de tentativas de autenticação utilizando wordlists. Credenciais válidas foram identificadas e verificadas manualmente.
2. **DVWA (HTTP):** análise do formulário de autenticação, inspeção de requisições HTTP e testes de validação manual. A automação com o módulo `web-form` do Medusa apresentou limitações de compatibilidade com o comportamento de redirecionamento da aplicação.
3. **SMB:** enumeração de usuários e compartilhamentos, seguida de Password Spraying. Uma credencial válida foi identificada com o Medusa e posteriormente validada com `smbclient`.

## Estrutura do projeto

```text
medusa-security-lab/
├── README.md
├── docs/       Documentação dos experimentos
└── images/     Capturas de tela e evidências
```

## Aprendizados

- Reconhecimento de portas e serviços com Nmap.
- Identificação de serviços potencialmente vulneráveis.
- Criação e utilização de wordlists.
- Automação e análise de tentativas de autenticação com Medusa.
- Inspeção de requisições HTTP e comportamento de formulários web.
- Enumeração de usuários e compartilhamentos SMB.
- Execução e validação de testes de Password Spraying.
- Identificação de fragilidades e proposição de medidas de mitigação.

## Documentação

Os experimentos, comandos executados, resultados e evidências estão organizados na pasta `docs/`.

## Aviso

Este projeto possui finalidade exclusivamente educacional. Todos os testes foram realizados em ambiente virtual controlado, utilizando máquinas e aplicações vulneráveis destinadas a estudos de segurança.

Nenhuma técnica apresentada deve ser utilizada contra sistemas sem autorização.