# Livro-Caixa: contexto para continuar o desenvolvimento em outra IA

Cole este texto junto com o arquivo `livro-caixa-standalone.html` quando for pedir mudanças a outra IA (Gemini, ChatGPT etc.).

## O que é

O Livro-Caixa é um app web de controle financeiro pessoal, em português do Brasil, feito em **um único arquivo HTML** (HTML, CSS e JavaScript puro, sem framework e sem etapa de build).

- Funciona abrindo o arquivo no navegador.
- Os dados ficam no `localStorage`, na chave `livro-caixa-v1`. O backup em JSON fica em Ajustes.
- A biblioteca externa SheetJS 0.18.5 (cdnjs) é usada só para ler e gerar Excel. As fontes vêm do Google Fonts.
- As chamadas a `window.claude.use(...)` só funcionam quando o app roda dentro do Claude. Fora dele, o código usa sozinho o `localStorage` e o download normal do navegador. Pode deixar ou remover essas chamadas.

## Funcionalidades

- **Painel**: saldo, valores a pagar e a receber, vencimentos e despesas por categoria.
- **Contas e Cartões**:
  - faturas calculadas pelo dia de fechamento e de vencimento;
  - pagamento de fatura.
- **Lançamentos**: despesa, receita, transferência e cartão (compra parcelada ou estorno), com filtros por mês.
  - Repetir todo mês, com a pergunta "é conta fixa ou só N meses?".
  - Caixinha "Conta fixa".
- **A pagar e receber**: agenda de pendentes, com filtros.
- **Saldo dia a dia**: projeção do saldo, com:
  - gráfico e alerta do dia em que o saldo fica negativo;
  - lista mês → semana → dia;
  - simulador "e se";
  - cartão "Gasto médio por dia", com as contas fixas separadas do dia a dia, ritmo até hoje e quanto dá para gastar por dia.
- **Planejamento**: limite por categoria.
- **Metas**.
- **Balanço mensal** e **Relatórios**, com exportação para Excel.
- **Importar dados**:
  - Extrato bancário (OFX, CSV, TXT, XLS e XLSX, de qualquer banco), com tela de revisão. Reconhece pendentes, troca o previsto pelo valor real e refaz a média dos próximos meses. Também identifica pagamento de fatura, transferência, duplicados e parcelas. As categorias aprendidas viram regras.
  - Planilha modelo de lançamentos do Excel.
- **Categorias** (com as regras aprendidas) e **Ajustes** (backup e limpar dados).

## Modelo de dados (objeto salvo no localStorage)

`{accounts, cards, categories, transactions, budgets, goals, rules}`. Cada item tem `id`.

- **Valores** são inteiros em **centavos**. **Datas** são ISO `AAAA-MM-DD`. A **fatura** é identificada pelo mês de vencimento, `AAAA-MM`.
- **transactions.kind**:
  - `despesa`, `receita`, `transferencia` (usa `accountId` → `toAccountId`);
  - `cartao_despesa` e `cartao_estorno` (usam `cardId` e `invoice`);
  - `pagamento_fatura` (usa `accountId`, `cardId` e `invoice`).
- **transactions.status**: `efetivada` (altera o saldo) ou `pendente` (previsto).
- **Outros campos de transactions**:
  - `groupId`: repetições e parcelas;
  - `fixed`: `true` ou `false` quando a conta fixa foi marcada à mão;
  - `importId`, `fitid`, `reconImport` e `reconPrev`: importação e desfazer.
- **cards**: `closingDay`, `dueDay`, `payAccountId`.
- **rules**: `{key, type, categoryId, link?, linkName?}`. `key` é o texto da descrição do banco; `link` liga essa descrição a um previsto.

## Organização do código

Tudo fica dentro do `<script>` principal:

- **Estado e rotas**:
  - `S` guarda o estado da tela;
  - `ROUTES` e `VIEWS` ligam cada rota (`location.hash`) a uma função `vNome()`, que devolve o HTML;
  - `render()` redesenha a tela.
- **Dados**:
  - `L(col)` lista uma coleção;
  - `get(col, id)` busca um item;
  - `Store.put`, `Store.remove`, `Store.putMany` e `Store.removeMany` gravam.
- **Ações**: cliques usam `data-act="..."`, tratados num `switch (act)` central. Os formulários abrem em modal com `openModal({...})`.
- **Funções úteis**:
  - `money(c)` formata valores;
  - `fdate` e `fdateShort` formatam datas;
  - `invoiceFor(card, date)` calcula a fatura de uma compra;
  - `projection()` calcula o saldo dia a dia;
  - `dailySpend()` e `gdFixer()` calculam o gasto médio e as contas fixas;
  - as funções `bk*` cuidam da importação de extratos.
- **Visual**:
  - tokens de cor em `:root`, com tema escuro em `prefers-color-scheme`;
  - menu lateral no computador e barra inferior no celular (até 760px);
  - nenhuma tela pode ter rolagem horizontal a 390px de largura.

## Regras ao alterar

1. Manter tudo em um arquivo só e o texto da interface em português do Brasil.
2. Nunca guardar valores em reais com vírgula: guardar sempre em centavos inteiros.
3. Não contar a mesma saída duas vezes: o pagamento de fatura e as transferências não são gastos.
4. Testar no celular (390px) e no computador.
