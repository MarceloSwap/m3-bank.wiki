# 6. Reporte de Defeitos

**M3 Bank** **Registro de Defeitos / Bugs** **Versão:** 1.1  
**Data:** 28 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Mentoria:** Turma 2 – Júlio de Lima  
**Baseado em:** ISO/IEC/IEEE 29119-3 + Ferramentas de Gestão de Defeitos

---

## Introdução

Esta página serve como **central de registro de defeitos** encontrados durante a execução dos testes (manuais, exploratórios e automatizados).

Cada defeito é documentado utilizando o padrão da norma ISO 29119-3 para garantir clareza na reprodução e correção pelos desenvolvedores.

**Status atual:** Em andamento (defeitos adicionados conforme execução)

---

## Defeitos Registrados (Auditoria de API e Swagger)

### Defeito #004 - Vulnerabilidade de Segurança (BOLA/IDOR) na rota GET /accounts

**Identificador:** DEF-004  
**Título:** Exposição indevida de dados de terceiros na listagem de contas

**Testador:** Marcelo Ferreira  
**Data e Hora:** 28/04/2026 - 14:00

**Resultado Esperado:** A rota `GET /accounts` (Lista as contas ativas) deve ser restrita apenas a usuários com perfil de Administrador ou retornar apenas dados públicos anonimizados.

**Resultado Atual:** Qualquer usuário autenticado com um token JWT válido pode listar todas as contas ativas do banco, visualizando nomes de titulares e números de conta de outros clientes.

**Prioridade:** Alta  
**Severidade:** Crítica

**Evidências:** - Endpoint: `GET /api/accounts`
- Log da API: Retorno de Array de objetos contendo dados sensíveis de múltiplos usuários.

**Informações sobre o Software:**
- Ambiente: Local (MySQL)
- Ferramenta: Supertest / Swagger UI

**Rastreabilidade:**
- Regra de Negócio: Segurança / Privacidade de Dados
- Documentação: Swagger.js

**Status:** Aberto

---

### Defeito #005 - Omissão de Status de Erro (400 e 401) no Swagger

**Identificador:** DEF-005  
**Título:** Falta de documentação de erros 4xx nas rotas de criação e transação

**Testador:** Marcelo Ferreira  
**Data e Hora:** 28/04/2026 - 14:15

**Resultado Esperado:** As rotas `POST /auth/register`, `/transfers`, `/deposits` e `/payments/pix/simulate` devem documentar os códigos de erro esperados (400, 401) e o schema de resposta `ErrorResponse`.

**Resultado Atual:** O Swagger documenta apenas o status de sucesso `201 Created`, omitindo cenários de falha. Isso prejudica o desenvolvimento do Front-end e a integração entre sistemas.

**Prioridade:** Média  
**Severidade:** Média

**Rastreabilidade:**
- Documentação: Swagger.js

**Status:** Aberto

---

### Defeito #006 - Campo Fantasma na rota PUT /auth/profile

**Identificador:** DEF-006  
**Título:** Divergência de contrato entre Swagger e implementação no campo confirmNewPassword

**Testador:** Marcelo Ferreira  
**Data e Hora:** 28/04/2026 - 14:30

**Resultado Esperado:** O payload exigido no Swagger deve refletir exatamente o que o backend processa.

**Resultado Atual:** O Swagger indica que o campo `confirmNewPassword` é obrigatório para alteração de senha. No entanto, a análise do código (`authService.js`) mostra que a API ignora este campo e realiza a alteração apenas com `currentPassword` e `newPassword`.

**Prioridade:** Baixa  
**Severidade:** Baixa

**Rastreabilidade:**
- Regra de Negócio: RN07.04
- Código Fonte: authService.js / swagger.js

**Status:** Aberto

---

## Template de Defeito (padrão ISO 29119-3)

*Copie este bloco para novos registros:*

```markdown
### Defeito #[ID] - [Título breve]

**Identificador:** DEF-[ID]  
**Título:** [Descrição clara]

**Resultado Esperado:** [Comportamento conforme RN]

**Resultado Atual:** [Comportamento observado]

**Prioridade:** [Alta / Média / Baixa]  
**Severidade:** [Crítica / Alta / Média / Baixa]

**Rastreabilidade:**
- Caso de Teste: [ID]
- Regra de Negócio: [RN]

**Status:** Aberto