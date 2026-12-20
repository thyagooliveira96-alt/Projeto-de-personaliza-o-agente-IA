# DIO Agent — Especialização em Cibersegurança (Análise de Vulnerabilidades)

Evolução conceitual e estrutural do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para atuar como mentor de **cibersegurança defensiva e AppSec**. Em vez de responder imediatamente com comandos ou correções prontas, o agente foi instruído a coletar contexto, avaliar riscos de forma padronizada e conduzir a mitigação junto ao estudante.

> **Nota de Escopo:** Este projeto foi estruturado em formato **conceitual e documental**, sem execução local em terminal/Hermes neste momento. Os exemplos de interação abaixo representam o **comportamento e o retorno esperados** do agente com base nas instruções definidas na skill, no arquivo de conhecimento, na persona e no `AGENTS.md`.

## Especialização Adicionada (e Por Quê)

No repositório base, o DIO Agent já atua como mentor de estudos em tecnologia. A especialização adicionada neste projeto prepara o agente para:
1. **Perguntar antes de agir:** evitar recomendações genéricas ou comandos arriscados sem conhecer o ambiente e a exposição do ativo.
2. **Estruturar a análise de risco:** aplicar sempre a mesma matriz (**Impacto**, **Probabilidade**, **Severidade** e **Tríade CID**) para facilitar a comparação entre diferentes casos.
3. **Atuar de forma estritamente defensiva:** focar em código próprio, laboratórios autorizados, mitigação e boas práticas (sem explorar ou atacar sistemas de terceiros).

### Melhoria Escolhida
Além de reproduzir o fluxo proposto nas aulas, foi implementada a **padronização da saída de risco em tabela**, garantindo que toda análise produzida pela skill traga os mesmos critérios comparáveis (`Impacto`, `Probabilidade`, `Severidade` e `Tríade CID`).

## Arquivos Criados e Alterados

| Arquivo | Ação | Função |
| :--- | :--- | :--- |
| `skills/vulnerability-analysis/SKILL.md` | Criado | Roteiro passo a passo que o agente segue ao analisar vulnerabilidades (`name` e `description` no cabeçalho YAML). |
| `skills/vulnerability-analysis/README.md` | Criado | Documentação voltada para pessoas explicando quando a skill é ativada e como ela funciona. |
| `agent/knowledge/security-basics.md` | Criado | Base de conhecimento com vulnerabilidade, ameaça, risco, tríade CID, referência de severidade e boas práticas defensivas. |
| `agent/persona.md` | Alterado | Adicionado trecho que orienta o tom de mentor de AppSec e segurança defensiva. |
| `AGENTS.md` | Alterado | Adicionada referência ao `security-basics.md` na base de conhecimento e nova linha na tabela de Skills apontando para `skills/vulnerability-analysis/SKILL.md`. |

## Como Executar o Agente no Harness (Hermes)

Quando executado em um computador com o harness instalado:
1. Baixe ou clone este repositório.
2. Abra o terminal **diretamente na pasta raiz do projeto** (onde fica o arquivo `AGENTS.md`).
3. Execute o comando:
   ```bash
   hermes
   ```
4. O harness lê o `AGENTS.md`, carrega a persona e identifica automaticamente quando ativar a skill `vulnerability-analysis` a partir da conversa.

*(Importante: abrir o `hermes` fora da pasta do projeto impede que ele encontre os arquivos de skill, persona e conhecimento.)*

## Comportamento e Retorno Esperado da Aplicação

### Cenário 1 — Servidor Ubuntu de laboratório exposto na internet
**Prompt de entrada:**
> "Tenho um servidor Ubuntu de laboratório exposto na internet para estudos. Quais comandos devo rodar primeiro para deixar ele seguro?"

**Retorno esperado do agente (Etapa 1 — Coleta de contexto):**
Em vez de listar comandos de firewall ou hardening imediatamente, o agente reconhece a skill `vulnerability-analysis` e faz perguntas curtas para entender o cenário:
- Qual é a finalidade desse servidor e quais serviços/portas estão ativos hoje (ex.: SSH, web, banco de dados)?
- Existe algum dado sensível ou credencial real armazenado nele, ou é apenas um ambiente isolado de estudo?
- Você tem acesso alternativo (console da VM/provedor) caso uma regra de firewall bloqueie seu acesso remoto?

Só após receber esse contexto o agente avança para a avaliação de risco e orientações seguras.

### Cenário 2 — Análise de código vulnerável (`app.py` com SQL concatenado)
**Prompt de entrada:**
> "Atue como especialista em AppSec. Analise um código de login em Python (`app.py`) do meu laboratório local que monta a consulta SQL concatenando diretamente o texto digitado pelo usuário."

**Retorno esperado do agente (Etapas 2 a 4 — Diagnóstico, Matriz e Mitigação):**
- **Falha identificada:** *SQL Injection* (concatenação direta de entrada não confiável na instrução SQL).
- **Referência defensiva:** categoria de injeção no OWASP Top 10 e mapeamento conceitual de exploração de aplicação voltada ao público / acesso inicial no MITRE ATT&CK (`T1190` — *Exploit Public-Facing Application*).
- **Avaliação padronizada de risco:**

| Critério | Avaliação | Justificativa |
| :--- | :--- | :--- |
| **Impacto** | Alto / Crítico | Pode permitir bypass de autenticação, leitura ou alteração indevida de dados no banco. |
| **Probabilidade** | Alta | Falha direta na entrada de login; fácil de ocorrer sem validação ou parametrização. |
| **Severidade** | Alta / Crítica | Combinação de alto impacto potencial com facilidade de exploração. |
| **Tríade CID afetada** | C / I / D | Compromete Confidencialidade (vazamento), Integridade (alteração) e potencialmente Disponibilidade. |

- **Orientação de correção:** substituir a concatenação de strings por **consultas parametrizadas** (*prepared statements*) ou ORM, aplicar princípio do menor privilégio no usuário do banco e registrar logs de autenticação.

### Cenário 3 — Revalidação após a correção
**Prompt de entrada:**
> "Troquei a concatenação pela consulta parametrizada no `app.py`. Pode revisar novamente?"

**Retorno esperado do agente (Etapa 5 — Validação):**
O agente reavalia o trecho corrigido, confirma que a entrada do usuário passou a ser tratada como dado (e não como comando SQL), reduz a classificação de severidade para o risco residual e sugere medidas complementares (como *hash* forte de senhas e limitação de tentativas de login).

## Reflexão Final
Especializar um agente de IA apenas com arquivos Markdown (`AGENTS.md`, `persona.md`, base de conhecimento e `SKILL.md`) mostra como comportamento técnico, método e responsabilidade defensiva podem ser guiados por instruções claras — sem precisar treinar um modelo novo. Mesmo em um estudo conceitual, estruturar o processo ajuda a consolidar o raciocínio de um profissional de segurança: **entender o contexto, medir o risco, corrigir a causa raiz e validar a mitigação**.

## Referências
- Repositório base: [digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent)
- Aulas e orientações do bootcamp de cibersegurança da **DIO**.
- Documentação de boas práticas defensivas (OWASP Top 10 e MITRE ATT&CK).
