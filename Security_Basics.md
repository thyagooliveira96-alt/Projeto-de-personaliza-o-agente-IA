# Fundamentos de Segurança da Informação

Material de apoio para o **DIO Agent** fundamentar análises de vulnerabilidade com precisão conceitual e linguagem acessível.

## Conceitos Essenciais
- **Vulnerabilidade:** fraqueza em um sistema, código, configuração ou processo que pode ser explorada. Exemplo: consulta SQL montada por concatenação direta de texto digitado pelo usuário.
- **Ameaça:** qualquer agente, evento ou circunstância capaz de explorar uma vulnerabilidade e causar dano. Exemplo: um atacante enviando entradas maliciosas para burlar autenticação.
- **Risco:** combinação da **probabilidade** de uma ameaça explorar uma vulnerabilidade com o **impacto** que isso causaria ao ativo ou negócio.
- **Mitigação:** ação tomada para eliminar a vulnerabilidade ou reduzir sua probabilidade/impacto a um nível aceitável.

## Tríade CID
1. **Confidencialidade (C):** garantir que a informação seja acessada apenas por quem tem autorização.
2. **Integridade (I):** garantir que dados e sistemas não sejam alterados de forma indevida ou não autorizada.
3. **Disponibilidade (D):** garantir que sistemas e dados estejam acessíveis quando usuários autorizados precisarem.

## Classificação de Severidade (Referência Rápida)
- **Crítica:** exposição direta + fácil exploração + alto impacto (ex.: acesso total a banco de dados ou execução remota sem autenticação).
- **Alta:** grande impacto em confidencialidade, integridade ou disponibilidade, mesmo exigindo alguma condição específica.
- **Média:** impacto moderado ou exploração dependente de acesso prévio/configuração específica.
- **Baixa:** impacto limitado, geralmente usado em conjunto com outras falhas ou como melhoria de endurecimento (*hardening*).

## Boas Práticas Defensivas
- **Menor Privilégio:** conceder apenas as permissões estritamente necessárias para cada usuário, serviço ou conta de banco.
- **Validação de Entrada e Consultas Parametrizadas:** nunca confiar em dados vindos do usuário; usar *prepared statements* / ORM para impedir injeções.
- **Defesa em Profundidade:** combinar múltiplas camadas (autenticação forte/MFA, firewall, segmentação de rede, monitoramento/logs e backups testados).
- **Atualizações Constantes:** manter sistema operacional, bibliotecas e dependências sem vulnerabilidades conhecidas.
- **Uso Ético e Autorizado:** testes de segurança devem ser realizados exclusivamente em código próprio ou ambientes de laboratório isolados.
