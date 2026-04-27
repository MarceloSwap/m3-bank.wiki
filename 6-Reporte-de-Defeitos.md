# 6. Reporte de Defeitos

**M3 Bank**  
**Registro de Defeitos / Bugs**  
**Versão:** 1.0  
**Data de Criação do Template:** 27 de abril de 2026  
**Testador:** Marcelo Ferreira  
**Baseado em:** ISO/IEC/IEEE 29119-3 + Ferramentas de Gestão de Defeitos

---

## Introdução

Esta página serve como **central de registro de defeitos** encontrados durante a execução dos testes (manuais, exploratórios e automatizados).

Cada defeito deve ser documentado utilizando o **template padrão** abaixo.  
Você pode:
- Copiar o template e criar uma **subpágina** para cada defeito (recomendado), ou
- Manter todos os defeitos nesta página em seções separadas.

**Status atual:** Em andamento (defeitos serão adicionados conforme execução)

---

## Template de Defeito (padrão ISO 29119-3)

Copie este bloco inteiro sempre que encontrar um novo defeito:

```markdown
### Defeito #[ID] - [Título breve do defeito]

**Identificador:** DEF-[ID]  
**Título:** [Descrição breve e clara do problema]

**Testador:** Marcelo Ferreira  
**Data e Hora:** [DD/MM/AAAA - HH:MM]

**Resultado Esperado:**  
[Descreva como o sistema deveria se comportar conforme a RN ou Caso de Teste]

**Resultado Atual:**  
[Descreva o que está acontecendo de errado]

**Prioridade:** [Alta / Média / Baixa]  
**Severidade:** [Crítica / Alta / Média / Baixa]

**Evidências:**  
- [Descreva ou insira prints, vídeos, logs ou links]
- Print 1: [upload da imagem]
- Log da API: [se aplicável]

**Informações sobre o Software:**
- Versão: [ex: v0.8.2]
- Ambiente: Local / Docker
- Navegador: Chrome / Firefox
- Outros: [qualquer informação relevante]

**Rastreabilidade:**
- Caso de Teste: [CT-RN03-02, etc.]
- Regra de Negócio: [RN03.05]

**Status:** [Aberto / Em Análise / Em Correção / Corrigido / Fechado / Reaberto]

**Passos para Reprodução:**
1. ...
2. ...
3. ...