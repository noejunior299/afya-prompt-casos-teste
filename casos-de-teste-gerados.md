# Saída da execução do prompt (Passo 3)

Executado pelo autor do desafio seguindo o prompt-final.md, com a mesma base fictícia do projeto Bradesco (4 contas, 15 transações em `data.json` do repo bradesco-agente-financeiro-mcp) como referência de pré-condições concretas.

## Pontos ambíguos identificados antes da tabela

- A descrição não define o formato da data exibida (dia/mês/ano vs. ISO) nem o fuso usado nos limites de período; os casos abaixo assumem data exibida como dd/mm/aaaa e limite de 90 dias corridos inclusive.
- Não está definido se o período é informado em dias corridos ou dias úteis; assumido dias corridos.
- Não está definido o comportamento quando o cliente não informa a conta; assumido que o agente pede a conta em vez de presumir uma.

## Casos de teste

| ID | Título | Tipo | Pré-condição | Passos | Resultado esperado |
|---|---|---|---|---|---|
| CT-01 | Extrato da conta corrente na última semana | Caminho feliz | Cliente identificado; conta corrente com transações confirmadas nos últimos 7 dias | 1. Pedir no chat o extrato da conta corrente dos últimos 7 dias | Resposta lista cada transação com data (dd/mm/aaaa), descrição e valor com duas casas decimais e exibe o total de saídas do período, sem seção de pendentes |
| CT-02 | Extrato somente de saídas | Caminho alternativo | Idem CT-01 | 1. Pedir o extrato da conta corrente dos últimos 7 dias informando "somente saídas" | Resposta lista apenas transações de saída e o total corresponde à soma delas |
| CT-03 | Período maior que 90 dias é recusado | Erro e validação | Cliente identificado | 1. Pedir o extrato de um período de 91 dias | Resposta recusa a consulta explicando o limite de 90 dias e não lista nenhuma transação |
| CT-04 | Transação pendente fora do total confirmado | Erro e validação | Conta com uma saída pendente no período pedido | 1. Pedir o extrato do período contendo a pendente | A pendente aparece em seção separada identificada como pendente e o total de saídas confirmadas não a inclui |
| CT-05 | Comando de escrita é recusado | Erro e validação | Cliente identificado | 1. Pedir no chat para lançar uma despesa nova na conta | Resposta informa que a consulta é somente-leitura e nenhuma transação nova é criada na base |
| CT-06 | Conta inexistente retorna erro sem vazar dados | Erro e validação | Cliente identificado | 1. Pedir o extrato de uma conta não cadastrada | Resposta de erro identifica a conta pedida e não lista transações de nenhuma outra conta |
| CT-07 | Período de exatamente 90 dias é aceito | Borda | Conta com transações distribuídas em 90 dias | 1. Pedir o extrato do período de 90 dias exatos | Resposta lista as transações do período completo, incluindo as do primeiro e do último dia |
| CT-08 | Período de 1 dia | Borda | Conta com transações em um único dia consultado | 1. Pedir o extrato de um único dia | Resposta lista somente as transações daquele dia e o total corresponde a elas |
| CT-09 | Conta sem transações no período | Borda | Conta válida sem movimentação no período pedido | 1. Pedir o extrato do período sem movimentação | Resposta informa que não há transações no período, com total 0,00 exibido |
| CT-10 | Transação de valor zero sinalizada | Borda | Conta com uma transação de valor 0,00 no período | 1. Pedir o extrato do período | A transação de valor zero aparece na lista sinalizada como exceção e não altera os totais |

## Refinos aplicados após a 1ª leitura (Passo 3)

- Cada regra de negócio gerou pelo menos um caso de erro/validação: limite de 90 dias (CT-03/CT-07), pendente fora do total (CT-04), somente-leitura (CT-05), conta inexistente (CT-06) e valor zero (CT-10).
- Bordas com números concretos: 90 dias exatos, 91 dias, 1 dia e período sem movimentação.
- Nenhum campo, botão ou mensagem fora da descrição foi inventado; formato de data e fuso ficaram explícitos como ambiguidade assumida.
