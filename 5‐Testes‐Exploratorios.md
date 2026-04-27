# 5. Testes Exploratórios (Test Charters)

**M3 Bank**  
**Testes Exploratórios - Session Based Test Management (SBTM)**  
**Versão:** 1.0  
**Data:** 27 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Baseado em:** Session-Based Test Management (John Bach, 2001) + ISO 29119-3

---

## Introdução

Nesta seção estão documentadas as **sessões de testes exploratórios** realizadas no M3 Bank utilizando a abordagem **SBTM (Session-Based Test Management)**.

Cada sessão tem duração fixa (geralmente 30 a 60 minutos), é guiada por um **Test Charter** (missão clara) e gera como entregáveis:
- Notas de sessão (Informações e Riscos)
- Defeitos encontrados
- Perguntas / Sugestões de melhoria
- Evidências (prints, vídeos, logs)

**Objetivo geral:** Descobrir problemas que os casos de teste tradicionais podem não capturar, especialmente em fluxos complexos, usabilidade, segurança e comportamentos inesperados.

---

## Estrutura de um Test Charter (Template)

**Data e Hora do Início** | **Nome do Testador** | **Módulo**
---|---|---
[Data] | Marcelo Ferreira | [Módulo]

**Test Charter:**
> Explore **<Alvo>**  
> Com **<Recursos>**  
> Para descobrir **<Informação>**

**Tamanho da Sessão:** 30 minutos (ou 60 minutos)

**Notas:**
- (I) Informação / Observação
- (R) Risco identificado

**Defeitos Encontrados:**
1. [ID do defeito ou descrição breve]
2. ...

**Perguntas / Sugestões:**
1. ...
2. ...

---

## 5.1 Test Charters Criados / Executados

### Test Charter 1 – Exploração do Módulo de Transferências

**Data e Hora do Início:** 28 de abril de 2026 – 14:00  
**Nome do Testador:** Marcelo Ferreira  
**Módulo:** Transferências (RN03)

**Test Charter:**
> Explore **a funcionalidade de Transferências**  
> Com **contas de teste com diferentes saldos, horários diurno/noturno e tokens de autorização**  
> Para descobrir **problemas relacionados a limites, token de segurança, anti-fraude e rollback**

**Tamanho da Sessão:** 45 minutos

**Notas:**
- (I) A tela de transferência carrega rapidamente e apresenta lista de contas ativas corretamente.
- (I) O campo de valor aceita números com vírgula e ponto.
- (R) Ainda não testei o comportamento exato do limite noturno (20h às 05h59).
- (I) Token de autorização só aparece quando o valor ultrapassa R$ 5.000,00.

**Defeitos Encontrados:**
1. Defeito #001 – Token de autorização não é solicitado consistentemente em valores acima de R$ 5.000,00
2. Defeito #002 – Mensagem de erro do limite noturno não está clara

**Perguntas:**
1. Qual é o comportamento esperado se o usuário tentar transferir exatamente R$ 5.000,00?
2. O sistema deve permitir transferência para conta inativa com mensagem específica?

---

### Test Charter 2 – Exploração de Autenticação e Segurança (RN01)

**Data e Hora do Início:** 28 de abril de 2026 – 15:00  
**Nome do Testador:** Marcelo Ferreira  
**Módulo:** Autenticação e Login

**Test Charter:**
> Explore **o fluxo de login e gestão de tokens**  
> Com **diversas combinações de credenciais, tentativas falhas e tempo de expiração**  
> Para descobrir **vulnerabilidades de segurança, mensagens de erro e comportamento do JWT**

**Tamanho da Sessão:** 30 minutos

**Notas:**
- (I) Mensagem de erro para campos vazios está correta conforme RN01.02.
- (R) O sistema não diferencia mensagens entre “usuário inexistente” e “senha incorreta” (bom para segurança).
- (I) Após 3 tentativas, o bloqueio de 5 minutos funciona.

**Defeitos Encontrados:**
1. Nenhum defeito encontrado nesta sessão.

**Perguntas:**
1. Como o sistema trata tokens adulterados (modificação do payload)?
2. Existe mecanismo de refresh token?

---

### Test Charter 3 – Exploração do Módulo de Depósitos (RN04)

**Data e Hora do Início:** 29 de abril de 2026 – 10:00  
**Nome do Testador:** Marcelo Ferreira  
**Módulo:** Depósitos

**Test Charter:**
> Explore **a funcionalidade de Depósitos Bancários**  
> Com **valores próximos aos limites, contas inválidas e descrições variadas**  
> Para descobrir **problemas de validação, atualização de saldo e atomicidade da transação**

**Tamanho da Sessão:** 30 minutos

**Notas:**
- (I) Depósito com valor R$ 1,00 é aceito corretamente.
- (I) Saldo atualiza imediatamente após depósito bem-sucedido.
- (R) Não foi possível simular falha para validar o rollback (RN04.07).

**Defeitos Encontrados:**
1. Defeito #003 – Mensagem de erro para valor acima de R$ 10.000,00 não segue o padrão das demais mensagens.

**Perguntas:**
1. O sistema deve permitir depósito de valor zero ou negativo com mensagem específica?

---

## Próximos Test Charters Planejados

- Exploração do fluxo completo de Cadastro de Contas (RN02)
- Testes exploratórios focados em limite noturno + horário do sistema
- Exploração de usabilidade e experiência do usuário no fluxo de Transferências
- Testes de segurança profunda (SQL Injection, token manipulation)

---

**Dica para você:**
Após executar cada sessão real, volte nesta página e **preencha** os campos com as informações reais (notas, defeitos encontrados, prints, etc.).

Você pode criar uma subpágina para cada sessão (ex: `5.1-Sessao-Transferencias-2804`) se quiser deixar mais organizado.

---

**Pronto!**

Agora copie e cole o conteúdo acima na página **`5-Testes-Exploratorios`**.

Depois que colar, me avise com uma mensagem simples como:

**“Pronto, criei a página 5.”**

Aí eu te envio o próximo artefato que você quiser:

- Versão **expandida** dos Casos de Teste (com todos os passos detalhados de RN03 e RN04)
- Template de **Reporte de Defeitos** (página 6)
- Exemplos de **Defeitos** reais baseados nos Test Charters
- Ou a página de **Estratégia de Teste** (página 2)

Qual você quer fazer em seguida?  
Ou prefere que eu ajuste algo na página 5 antes de continuar?  

Estou aqui para te ajudar passo a passo! 🚀