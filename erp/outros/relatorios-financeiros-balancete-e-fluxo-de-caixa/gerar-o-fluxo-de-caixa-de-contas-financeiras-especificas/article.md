# Gerar o fluxo de caixa de contas financeiras específicas

## Pré-requisitos
- Contas financeiras já cadastradas na empresa. O filtro lista as contas existentes.

## Importante
- Para gerar no modo **Do mês**, o relatório considera o período do dia atual até o último dia do mês.
- Para gerar no modo **Até o mês**, o período começa na data de hoje.
- Para gerar, as datas não podem ser anteriores à data atual.
- Para gerar, é preciso haver registros e o volume não pode ultrapassar o máximo aceito.

## Instruções
1. Clique em **Finanças** e depois em **Relatórios**.
2. Abra **Fluxo de Caixa** no grupo **Geral** da lista de relatórios.
3. Escolha **Do mês**, **Até o mês** ou **Intervalo** em **Períodos**. Os campos de data não são obrigatórios.
 - **Do mês**: preencha **Mês** no formato MM/AAAA.
 - **Até o mês**: preencha **Até** no formato MM/AAAA.
 - **Intervalo**: preencha **De** e **Até** no formato DD/MM/AAAA.
4. Clique em **Contas financeiras** e marque uma ou mais contas, ou marque **Selecionar todas**. Sem conta específica marcada, **Contas financeiras** mostra **Todas**. Com uma conta, mostra o nome dela. Com várias, mostra os nomes separados por vírgula. A marcação filtra só o saldo inicial. Receitas e despesas previstas consideram todas as contas.

   ![Filtro Contas financeiras com contas marcadas](screenshots/1.png)

5. Ajuste **Visualização**, **Tipo do gráfico** e **Contas atrasadas**. Esses campos não são obrigatórios.
 - **Visualização**: **Automática**, **Por dia**, **Por semana** ou **Por mês**.
 - **Tipo do gráfico**: **Não exibir**, **Linhas** ou **Barras**.
 - **Contas atrasadas**: **Considerar no saldo inicial** ou **Não considerar**.
6. Clique em **Gerar**. O relatório é exibido na tela.

   ![Fluxo de Caixa gerado, com tabela e gráfico](screenshots/3.png)

7. Clique em **Exibir filtros** para rever a seleção, ou clique em **Download**, **Compartilhar** ou **Imprimir**. **Exibir filtros** mantém as mesmas contas marcadas e o relatório na página.

## Resultado
A tabela traz **Categoria**, a coluna do mês e **Total**, com as seções **Receitas**, **Despesas** e **Resultado**. Em **Resultado** aparecem **Saldo inicial**, **Total das receitas**, **Total das despesas** e **Saldo acumulado**. O gráfico usa a legenda **Receitas**, **Despesas** e **Saldo**.

## Informações adicionais
- Os valores de comissões liberadas e comissões bloqueadas são considerados no primeiro intervalo do período.
