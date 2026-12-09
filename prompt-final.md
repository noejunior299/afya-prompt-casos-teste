# Prompt final — gerar casos de teste de uma feature

Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: consultar extrato filtrado por período no chat do agente financeiro
Produto: assistente financeiro com servidor MCP somente-leitura (projeto Bradesco Agentes de IA), que responde perguntas sobre contas e transações a partir de uma base local, sem lançar nem alterar dados
Quem executa essa ação: cliente já identificado na conversa, usando o chat web, geralmente para conferir gastos recentes

O caminho principal, passo a passo:
1. O cliente pede, em linguagem natural, o extrato de uma conta em um período (ex.: "quais foram meus gastos na conta corrente esta semana?").
2. O agente identifica a conta e o período, chama a ferramenta de listagem de transações do servidor MCP e recebe as transações do período.
3. O agente separa entradas/saídas e pendentes, soma os valores e responde no chat com a lista resumida e os totais.
4. O cliente vê cada transação com data, descrição e valor, e o total de saídas do período.

Regras de negócio que valem para essa funcionalidade:
- O período consultado pode ter no máximo 90 dias; período maior é recusado com mensagem explicando o limite.
- Transação pendente não entra no total de saídas confirmadas; aparece em seção separada, identificada como pendente.
- A consulta é somente-leitura: nenhum comando do chat pode criar, editar ou apagar transação.
- Conta inexistente na base retorna erro identificando a conta pedida, sem listar transações de outra conta.
- Valores monetários são exibidos com duas casas decimais; transações com valor zero são listadas e sinalizadas como exceção.

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: cliente pede o mesmo extrato só com saídas (ou só com entradas).
- Erro e validação: uma tentativa que viola cada regra listada acima.
- Borda: período de exatamente 90 dias, período de 91 dias, período de 1 dia, conta sem nenhuma transação no período, transação pendente no período.

Quero receber 10 casos, em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago. Diga o que aparece na tela.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja ambíguo para você.
