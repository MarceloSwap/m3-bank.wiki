# 2. Estratégia de Teste

**M3 Bank**  
**Estratégia de Teste**  
**Versão:** 1.0  
**Data:** 27 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Mentoria:** Turma 2 – Júlio de Lima

---

## Introdução

A Estratégia de Teste define **como** os testes serão realizados no M3 Bank.  
Ela serve como guia técnico e metodológico para todas as atividades de teste, desde o planejamento até a automação.

**Objetivo principal:** Garantir cobertura eficiente, detecção precoce de defeitos e maximizar o valor entregue com os recursos disponíveis.

---

## 2.1 Abordagem Geral de Teste

- **Abordagem Híbrida**: Combinada entre **baseada em requisitos** (tradicional) e **exploratória** (SBTM).
- **Testes orientados a risco**: Módulo de **Transferências (RN03)** tem prioridade máxima por ser o core business.
- **Testes preventivos**: Início precoce na análise de requisitos e regras de negócio.
- **Testes reativos**: Sessões exploratórias para descobrir comportamentos inesperados.

**Níveis de Teste:**
1. Testes de Unidade (desenvolvidos pelo time de dev - fora do escopo deste portfólio)
2. **Testes de Integração / API** (foco principal)
3. **Testes E2E** (interface completa)
4. Testes Exploratórios

---

## 2.2 Tipos de Testes

| Tipo de Teste              | Objetivo                                      | Ferramenta Principal     | Prioridade | Cobertura Alvo |
|----------------------------|-----------------------------------------------|--------------------------|------------|----------------|
| Funcional                  | Validar regras de negócio                     | Cypress + Manual         | Alta       | 90%+           |
| Não Funcional (básico)     | Segurança, limites, validações                | Manual + Supertest       | Alta       | 80%            |
| Testes de API              | Validar endpoints do backend                  | Supertest                | Alta       | 85%            |
| E2E (End-to-End)           | Fluxos completos do usuário                   | Cypress                  | Alta       | 70%            |
| Exploratórios              | Descobrir riscos e comportamentos ocultos     | SBTM (Session-Based)     | Alta       | Contínuo       |
| Regressão                  | Garantir que correções não quebram funcionalidades | Cypress (automatizado) | Média      | 60%+           |
| Validação de Dados / Limites | Testar fronteiras e valores extremos        | Manual + Automatizado    | Alta       | 90%            |

---

## 2.3 Stack Técnica

### Ferramentas Utilizadas

| Camada              | Ferramenta              | Propósito                              |
|---------------------|-------------------------|----------------------------------------|
| Automação E2E       | **Cypress**             | Testes de interface e fluxos completos |
| Testes de API       | **Supertest**           | Requisições HTTP e validações          |
| Framework de Teste  | **Mocha**               | Estrutura dos testes                   |
| Asserções           | **Chai**                | Validações claras e legíveis           |
| Relatórios          | Cypress Dashboard / Mochawesome | Relatórios visuais                     |
| Gestão de Testes    | GitHub Wiki + Markdown  | Documentação e rastreabilidade         |
| Exploração          | Session-Based Testing   | Testes exploratórios                   |
| Proxy / Segurança   | Burp Suite (opcional)   | Testes de segurança                    |

**Ambiente de Execução:**
- Local (Docker)
- Navegadores: Chrome e Firefox
- Node.js + npm/yarn

---

## 2.4 Critérios de Risco e Priorização

**Riscos Principais Identificados:**
- Complexidade do módulo de Transferências (limites, token, horário noturno, rollback)
- Segurança da autenticação (JWT, brute force, token expiration)
- Atomicidade das transações financeiras

**Matriz de Priorização:**

| Risco / Funcionalidade       | Impacto no Negócio | Probabilidade de Defeito | Prioridade de Teste |
|------------------------------|--------------------|---------------------------|---------------------|
| Transferências acima de R$ 5k + Token | Alto              | Alta                      | **Crítica**         |
| Limite Noturno               | Alto               | Média                     | Alta                |
| Login e bloqueio de tentativas | Alto             | Média                     | Alta                |
| Depósitos                    | Médio              | Baixa                     | Média               |
| Cadastro de Contas           | Médio              | Média                     | Média               |

---

## 2.5 Cobertura de Testes

- **Cobertura por Requisitos**: Rastreabilidade entre RNs × Casos de Teste × Scripts Automatizados
- **Cobertura de Código**: Alvo futuro (com Istanbul ou similar)
- **Cobertura de Cenários**: Happy Path + Alternativos + Exceção + Limites + Segurança

**Meta de Cobertura:**
- RNs de Alta prioridade → 95%
- RNs de Média prioridade → 80%

---

## 2.6 Métricas de Sucesso da Estratégia

- Taxa de detecção de defeitos precoce
- Percentual de casos automatizados vs manuais
- Tempo médio de execução de regressão
- Número de defeitos encontrados em produção (alvo = 0)
- Retorno sobre o esforço de teste (ROI)

---

## 2.7 Restrições e Premissas

**Premissas:**
- O ambiente local está estável
- Defeitos intencionais foram injetados para fins didáticos
- Acesso completo ao código fonte e banco de dados de teste

**Restrições:**
- Sem ambiente de staging real
- Sem integração com sistemas bancários externos
- Tempo limitado do projeto de portfólio

---

**Referências:**
- [1. Regras de Negócio e Requisitos](../1-Regras-de-Negocio)
- [3. Plano de Teste](../3-Plano-de-Teste)
- [4. Casos de Teste](../4-Casos-de-Teste)

---

**Última atualização:** 27 de abril de 2026  
**Elaborado por:** Marcelo Ferreira