# Livro-Caixa: controle financeiro pessoal

Aplicativo web de uma página só (HTML + JavaScript, sem dependências) para controlar as finanças pessoais.

## Funcionalidades

- **Contas bancárias**: cadastro com saldo inicial, saldo atual e previsto, e extrato mensal com saldo após cada lançamento.
- **Cartões de crédito**: limite, dia de fechamento e de vencimento. Cada compra entra automaticamente na fatura certa, e você pode trocar a fatura manualmente. Também aceita compras parceladas (uma parcela por fatura), estornos e pagamento total ou parcial da fatura, à vista ou agendado.
- **Categorias** de despesa e de receita, com uma lista padrão para começar.
- **Lançamentos pendentes** (contas a pagar e a receber): não alteram o saldo até serem efetivados. Na efetivação dá para ajustar a data, o valor (juros ou desconto) e a conta.
- **Planejamento**: limite de gasto por categoria em cada mês, com previsto versus realizado, status (dentro, atenção ou estourou), ritmo do mês, valor disponível por dia, gastos fora do planejamento, média dos últimos 3 meses e cópia do planejamento do mês anterior.
- **Saldo dia a dia**: projeção do saldo para os próximos 30 dias a 12 meses (todas as contas ou uma só), somando o saldo efetivado de hoje, os pendentes a pagar e a receber e as faturas em aberto no vencimento. Mostra em que dia o saldo fica negativo, o menor saldo e quando volta ao positivo, com gráfico e uma lista mês a mês que se abre em semanas (domingo a sábado) e depois em dias, mostrando a variação e o saldo final de cada período (com botão para efetivar cada item). O botão "Projetar receita mensal" lança o salário como "a receber" nos próximos 12 meses. O Painel avisa quando o saldo vai ficar negativo nos próximos 90 dias.
  - Cartão **Gasto médio por dia** do mês atual, sem separar por categoria. Os gastos são as despesas das contas (pagas e a pagar) mais as compras no cartão pela data da compra, menos estornos; transferências e pagamentos de fatura ficam de fora. O cartão separa as **contas fixas** do **gasto do dia a dia**. No lançamento (despesa ou compra no cartão) há a caixinha **Conta fixa**, que vale acima de qualquer regra automática. Ao repetir uma despesa por N meses, o app pergunta se é uma conta fixa (aluguel, internet, escola) ou algo com fim (um acordo, um curso), que entra no gasto do dia a dia. Sem marcação, contas fixas são:
    - despesas com "Repetir todo mês";
    - parcelas do cartão;
    - despesas que aparecem uma vez por mês com a mesma descrição e categoria, no mês anterior ou já lançadas para o próximo.

    A opção "Incluir contas fixas na média" decide se elas entram no cálculo; a escolha fica salva no aparelho. O cartão mostra:
    - a média por dia: gastos ÷ dias do mês;
    - o total das contas fixas;
    - o ritmo até hoje;
    - quanto ainda dá para gastar por dia até o fim do mês sem o saldo previsto ficar negativo.
- **Simulador "e se"**: teste uma compra ou receita (à vista ou parcelada, na conta ou no cartão) e veja como o saldo ficaria, comparado com o cenário sem ela. Depois, um toque transforma a simulação em lançamentos de verdade. As simulações ficam só no aparelho.
- **Metas**: valor e prazo de cada objetivo, quanto guardar por mês e se isso cabe na sobra média dos últimos meses. A meta pode acompanhar o saldo de uma conta (ex.: poupança) ou um valor guardado informado à mão.
- **Balanço mensal**: receitas e despesas do mês por categoria, em duas colunas, com o saldo do mês no topo, setas para trocar de mês e opção de incluir ou não os pendentes.
- **Repetição mensal** de despesas e receitas (contas fixas).
- **Lançamentos detalhados ou por fatura**: na tela de Lançamentos, a opção "Por fatura" junta as compras e estornos do cartão em uma linha por fatura (no mês de vencimento), que pode ser expandida para ver os itens.
- **Painel** com saldo, valores a pagar e a receber, saldo previsto, vencimentos dos próximos 30 dias e despesas do mês por categoria.
- **Relatórios**: fluxo de caixa anual com gráfico de receitas, despesas e resultado por mês, evolução do saldo em contas (com previsão), tabela exportável para Excel e relatório de receitas ou despesas por categoria no ano ou no mês.
- **Importar dados** (menu que reúne o extrato bancário e a planilha de lançamentos; o botão "Importar do Excel" da tela de Lançamentos leva direto à planilha). **Extrato do banco** (OFX, CSV, TXT, XLS e XLSX), genérico para qualquer banco. Já testado com arquivos no formato de Itaú, Banco do Brasil, Bradesco, Sicredi, Inter e Nubank (conta e fatura). Ele faz o seguinte:
  - Reconhece sozinho as colunas (data, descrição, valor ou crédito/débito, tipo D/C), o banco, a codificação do arquivo e as linhas de saldo e total. Se algo sair errado, dá para ajustar as colunas à mão ou inverter os sinais.
  - Mostra uma tela de revisão antes de gravar. Em cada linha você escolhe a ação e a categoria, com filtros Todos, Novos, Conciliados e Fora.
  - Concilia com o que já está lançado:
    - substitui o previsto (pendente) pelo valor real que saiu da conta. Contas provisionadas pela média raramente batem centavo a centavo, então a diferença é aceita quando a descrição, a categoria ou um vínculo já aprendido confirmam ("ENEL DISTRIBUICAO" paga "Conta de luz"). A linha mostra o previsto, o real e a diferença;
    - reprovisiona pela média (opcional, ligado por padrão): os próximos previstos da mesma conta passam a valer a média dos últimos 3 valores reais;
    - reconhece pagamentos de fatura e transferências entre as suas contas;
    - marca o que já foi importado, pelo ID do OFX ou por valor, data e descrição parecida.
  - Na fatura do cartão, separa compras e estornos, ignora a linha de pagamento (que entra pelo extrato da conta) e reconhece "Parcela 3/10", criando as parcelas futuras nas faturas seguintes.
  - Aprende categorias: o que você escolhe vira regra para as próximas importações. O histórico de lançamentos também serve de sugestão, e as regras aparecem e podem ser apagadas em Categorias.
  - Lembra em qual conta ou cartão foi lançado cada banco. Desfazer a importação devolve à situação de pendente os lançamentos que tinham sido baixados.
- **Fatura ou extrato em PDF**: para bancos que só oferecem PDF.
  - O app lê o texto do arquivo e monta as linhas com data, descrição e valor.
  - Deduz o ano pela data da fatura e separa a coluna de saldo do extrato.
  - O resultado passa pela mesma revisão dos outros extratos (parcelas, estornos, pagamento da fatura, conciliação e colunas ajustáveis).
  - PDF com senha é aberto com a senha informada na hora, que não é guardada. PDF escaneado (imagem) é avisado.
  - O pdf.js (cdnjs) só é carregado quando um PDF é escolhido.
- **Captura rápida** (Painel e Lançamentos): um lançamento por linha, digitado ou falado, como "120 posto shell no cartão nubank", "recebi 1500 freela ontem", "notebook 3600 em 10x no cartão", "aluguel 2100 dia 10 pendente" ou "transferi 500 para poupança".
  - O app reconhece valor, data (hoje, ontem, "dia 10", 10/12), conta ou cartão pelo nome, parcelas, situação, transferência, estorno e categoria (pelas regras aprendidas, pelo histórico e pelo nome).
  - Mostra a prévia antes de lançar e permite colar várias linhas de uma vez.
  - A voz usa o ditado do Claude, ou o reconhecimento de voz do navegador quando estiver disponível.
- **Planilha modelo**: duas importações por planilha (transações em contas e compras no cartão, com cartão e mês de vencimento da fatura). Cada uma tem um modelo .xlsx para baixar, com uma linha de exemplo e uma aba de instruções, além de prévia antes de gravar, aviso de duplicados e opção de desfazer a importação.
- **Imposto de Renda (dossiê de IRPF)**: categorias e lançamentos podem ser marcados como dedução ou como rendimento.
  - **Deduções**: saúde, educação, previdência PGBL e pensão alimentícia judicial.
  - **Rendimentos**: tributável, isento ou de tributação exclusiva.
  - **No lançamento**: dá para seguir a categoria, deixar o lançamento fora ou trocar o tipo, e informar o CPF/CNPJ de quem recebeu e o beneficiário (titular ou dependente).
  - **Dossiê do ano-calendário**: tem totais, prestadores e fontes pagadoras com os seus lançamentos, e deduções aproveitáveis dentro dos limites (educação por pessoa e 12% para PGBL). Pode ser exportado para Excel com as abas Resumo, Prestadores e fontes, e Lançamentos.
  - **Pendências para conferir**:
    - categorias que parecem dedutíveis e ainda não foram marcadas;
    - prestadores sem CPF/CNPJ;
    - farmácia, academia e curso de idiomas marcados por engano;
    - limites ultrapassados;
    - lançamentos marcados que ainda estão pendentes.
  - **De março a maio**, o Painel avisa que o dossiê do ano anterior está pronto para conferir com os informes de rendimentos.
- **Auditoria**: verificações automáticas que rodam sempre que algo muda, com contador no menu e aviso no Painel.
  - **Parcelas do cartão** que faltam numa fatura já fechada ou que aparecem repetidas. Há botão para lançar a parcela que falta ou excluir a repetida.
  - **Assinaturas reajustadas**: cobrança todo mês com valor estável que subiu, com o percentual e quanto custa a mais por ano. Contas que variam, como luz e água, ficam de fora.
  - **Cobranças duplicadas** no mesmo dia, mesma conta ou cartão e mesmo valor, com descrição parecida.
  - **Saldo do banco diferente do calculado**: o saldo vem do OFX (LEDGERBAL), da coluna Saldo do CSV/Excel ou de uma conferência manual. Há botão para lançar um ajuste.
  - Cada ponto pode ser ignorado e depois voltar a ser mostrado.
- **Campos de valor com máscara**: os dígitos entram pelos centavos (digitar 1234 vira 12,34), sem precisar digitar a vírgula. O teclado numérico abre no celular, um valor colado é reconhecido e o saldo inicial da conta aceita sinal de menos.
- **Backup** em JSON (copiar e importar).

## Como usar

- **Publicado no claude.ai**: os dados ficam salvos na conta Claude do usuário, em uma área privada que só ele vê.
- **Localmente**: abra o `index.html` no navegador. Nesse caso, os dados ficam salvos só naquele navegador (localStorage).

## Regra da fatura

A fatura é identificada pelo mês de vencimento. Uma compra feita **no dia do fechamento ou depois dele** vai para a fatura seguinte.
