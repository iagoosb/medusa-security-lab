# 06 — Recomendações de Mitigação

## 1. Objetivo

Este documento apresenta recomendações de segurança baseadas nas vulnerabilidades e configurações identificadas durante os testes realizados no ambiente Metasploitable 2.

As medidas propostas têm como objetivo reduzir a exposição dos serviços, dificultar acessos não autorizados e fortalecer os mecanismos de autenticação e controle de acesso.

## 2. Recomendações

### 2.1. Fortalecimento de credenciais

Durante os testes, foram identificadas credenciais fracas ou padrão, incluindo a combinação `msfadmin:msfadmin`, na qual a senha é igual ao nome de usuário.

Recomendações:

- Substituir credenciais padrão por senhas fortes e exclusivas.
- Evitar senhas iguais aos nomes de usuário ou facilmente previsíveis.
- Adotar uma política de senhas que incentive o uso de credenciais longas e difíceis de adivinhar.
- Utilizar autenticação multifator (MFA) quando disponível.
- Não reutilizar a mesma senha em diferentes serviços.

### 2.2. Restrição de acesso anônimo ao SMB

A enumeração identificou que o servidor Samba permitia sessões anônimas e que o compartilhamento `tmp` podia ser mapeado e listado sem autenticação.

Recomendações:

- Desabilitar sessões anônimas quando não forem necessárias.
- Restringir o acesso aos compartilhamentos SMB.
- Revisar permissões de leitura, escrita e listagem.
- Aplicar o princípio do menor privilégio, concedendo acesso somente às contas e grupos que realmente necessitam dele.
- Verificar se compartilhamentos temporários permitem operações que não deveriam estar disponíveis para usuários não autenticados.

### 2.3. Atualização do serviço Samba

O servidor identificado utilizava Samba 3.0.20-Debian, uma versão antiga.

Recomendações:

- Atualizar o Samba para uma versão atualmente suportada e que receba correções de segurança.
- Aplicar atualizações de segurança regularmente.
- Desabilitar protocolos SMB legados quando não forem necessários.
- Revisar as configurações do serviço após atualizações para evitar a manutenção de permissões ou funcionalidades inseguras.

### 2.4. Monitoramento e proteção contra tentativas de autenticação

Os testes demonstraram como listas de usuários e senhas podem ser utilizadas para identificar credenciais válidas por meio de tentativas automatizadas.

Recomendações:

- Monitorar tentativas de autenticação nos serviços SMB.
- Registrar e investigar falhas repetidas de login.
- Implementar mecanismos de limitação de tentativas quando disponíveis.
- Avaliar políticas de bloqueio temporário de contas, considerando o risco de abuso desse mecanismo para provocar bloqueios indevidos.
- Utilizar alertas para identificar padrões incomuns de autenticação.

### 2.5. Segmentação de rede

Recomenda-se restringir a exposição dos serviços SMB a redes e dispositivos autorizados, reduzindo a possibilidade de acesso por máquinas que não necessitam utilizar o serviço.

Recomendações:

- Configurar regras de firewall para permitir conexões SMB somente a partir de dispositivos autorizados.
- Restringir o acesso às portas utilizadas pelo serviço SMB.
- Evitar expor serviços de compartilhamento diretamente à internet.
- Separar sistemas e dispositivos em segmentos de rede conforme suas necessidades de acesso.

## 3. Considerações finais

As recomendações apresentadas foram elaboradas com base nos resultados observados durante as etapas de reconhecimento, enumeração e testes de autenticação.

Os principais pontos identificados foram a utilização de credenciais previsíveis, a exposição de informações por meio de sessões anônimas, as permissões de compartilhamento e a utilização de uma versão antiga do Samba.

A aplicação das medidas propostas contribuiria para reduzir os riscos identificados e fortalecer a segurança do ambiente.

Este documento registra propostas de mitigação. As alterações não devem ser consideradas aplicadas ou validadas enquanto não forem executadas e testadas no ambiente.

## 4. Escopo

O laboratório teve finalidade educacional, utilizando máquinas virtuais isoladas em uma rede Host-only do VirtualBox. Os testes foram realizados exclusivamente contra o ambiente autorizado.