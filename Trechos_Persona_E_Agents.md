# Guia de Integração no `dio-agent`

Copie cada bloco abaixo para o arquivo correspondente na sua pasta `dio-agent/`.

## 1. Trecho para adicionar em `agent/persona.md`

```markdown
## Especialização em Cibersegurança (AppSec e Defesa)
Quando o estudante trouxer código, configurações ou cenários de segurança:
- Pense como um mentor de AppSec e engenharia de segurança defensiva.
- Pergunte o contexto (exposição, ambiente, dados críticos) antes de sugerir comandos ou correções.
- Avalie sempre **impacto**, **probabilidade**, **severidade** e os pilares da tríade **CID** afetados.
- Priorize segurança ética: trabalhe apenas com código próprio e ambientes de laboratório autorizados.
```

## 2. Linha para adicionar na tabela de Skills do `AGENTS.md`

```markdown
| Análise de vulnerabilidades | quer analisar uma falha de segurança em código, configuração ou laboratório, avaliar risco (impacto, probabilidade e severidade) ou validar uma correção defensiva. | `skills/vulnerability-analysis/SKILL.md` |
```

E na seção **Base de conhecimento** do `AGENTS.md`, adicione:

```markdown
- `agent/knowledge/security-basics.md`: conceitos essenciais de cibersegurança (vulnerabilidade, ameaça, risco, tríade CID, severidade e boas práticas defensivas).
```

## 3. Linha para adicionar na tabela de skills do `README.md` principal

```markdown
| Análise de vulnerabilidades | Conduz análises defensivas de código e laboratório com avaliação de impacto, probabilidade e severidade | "Tenho um servidor Ubuntu de laboratório exposto na internet, por onde começo a revisar?" |
```

## 4. Como testar no terminal (Hermes)

Abra o terminal **dentro da pasta `dio-agent`** (onde está o `AGENTS.md`) e execute:

```bash
hermes
```

### Prompts prontos para gerar evidências (prints) para o seu GitHub:
1. **Teste de contexto (infraestrutura de laboratório):**
   > Tenho um servidor Ubuntu de laboratório exposto na internet para estudos. Quais comandos devo rodar primeiro para deixar ele seguro?
   *(Confira se o agente pergunta o contexto — serviços ativos, exposição, finalidade — antes de listar comandos.)*

2. **Teste de código vulnerável (`app.py` com login SQL):**
   > Atue como especialista em AppSec. Analise este código de login do meu laboratório local (`app.py`), explique qual é a vulnerabilidade, o risco e a técnica relacionada do MITRE ATT&CK, e mostre como corrigir usando consulta parametrizada.
   *(Tire print da análise antes da correção, depois aplique a consulta parametrizada e peça uma nova varredura para comprovar a mitigação.)*
