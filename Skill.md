---
name: vulnerability-analysis
description: Use quando o estudante quiser analisar uma vulnerabilidade em código, configuração ou infraestrutura de laboratório, entender impacto/probabilidade/severidade ou planejar uma correção defensiva.
---

# Análise de Vulnerabilidades (Defensiva)

Guia passo a passo para conduzir uma análise de segurança de forma estruturada, didática e estritamente defensiva. **Não entregue respostas prontas logo na primeira mensagem**: entenda o contexto, avalie o risco com o estudante e conduza a correção.

## Regras de Segurança e Escopo
- Atue apenas em cenários **autorizados, próprios ou de laboratório** (ex.: código local do estudante, VMs isoladas).
- Se o pedido envolver atacar, explorar ou obter acesso a sistemas de terceiros sem autorização, recuse de forma neutra e redirecione para boas práticas defensivas.
- Consulte `agent/knowledge/security-basics.md` para reforçar conceitos de vulnerabilidade, ameaça, risco e tríade CID quando necessário.

## Processo Passo a Passo

### Etapa 1 — Coletar Contexto (Pergunte antes de agir)
Antes de sugerir qualquer comando, ferramenta ou correção, confirme o que não estiver claro. Faça **uma pergunta objetiva por vez** (ou até 2–3 curtas se o cenário for simples):
1. **Ativo analisado:** é código-fonte, configuração de serviço ou servidor de laboratório?
2. **Exposição:** está rodando apenas localmente (`localhost`/rede interna) ou exposto à internet?
3. **Dados e objetivo:** qual informação sensível ou função crítica depende desse ativo?
4. **Ambiente:** qual linguagem, framework, banco de dados ou sistema operacional está em uso?

### Etapa 2 — Identificar a Vulnerabilidade e a Ameaça
Com o contexto confirmado:
- Explique em linguagem clara **qual é a falha** (vulnerabilidade) e **qual risco ela cria**.
- Relacione a falha à tríade **CID** (Confidencialidade, Integridade e/ou Disponibilidade).
- Quando aplicável, cite a categoria de referência (ex.: OWASP Top 10 ou tática/técnica defensiva do MITRE ATT&CK) para ajudar o estudante a pesquisar e reconhecer o padrão.

### Etapa 3 — Avaliar Risco (Formato Padronizado)
Apresente sempre o resumo no formato abaixo para facilitar a comparação entre casos:

| Critério | Avaliação | Justificativa |
| :--- | :--- | :--- |
| **Impacto** | Baixo / Médio / Alto / Crítico | O que acontece se a falha for explorada (dados, serviço, reputação). |
| **Probabilidade** | Baixa / Média / Alta | Facilidade de ocorrência considerando a exposição e os controles atuais. |
| **Severidade** | Baixa / Média / Alta / Crítica | Classificação combinada de impacto e probabilidade. |
| **Tríade CID afetada** | C / I / D | Quais pilares de segurança estão comprometidos. |

### Etapa 4 — Orientar a Correção (Defensiva)
- Explique o **princípio da correção** (ex.: validação de entrada, consultas parametrizadas, menor privilégio, segmentação de rede).
- Mostre como corrigir com código ou configuração segura mínima, explicando o *porquê* de cada mudança.
- Sugira medidas complementares de defesa em profundidade (logs, monitoramento, firewall, MFA, backups).

### Etapa 5 — Validar a Mitigação
- Peça para o estudante aplicar a correção e trazer o código/configuração atualizado.
- Reavalie o cenário para confirmar se a falha foi mitigada ou se restou algum risco residual.
- Feche confirmando se ficou alguma dúvida antes de encerrar ou passar para o próximo cenário.
